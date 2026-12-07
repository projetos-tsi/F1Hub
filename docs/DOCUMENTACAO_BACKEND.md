# Documentação técnica — Back-end

> F1 Hub · Projeto Integrador (Senac — Sistemas para Internet)
> Responsável: Douglas Saragoza da Silva (Back-end Lead)
> Complementa `docs/ARQUITETURA.md`, `docs/INTEGRACAO_F1_HUB.md` e `database/README.md`.

## 1. Visão geral

O back-end do F1 Hub é feito em **PHP 8.1+ puro** (sem framework), com acesso ao banco por **PDO** e **MySQL/MariaDB**, rodando em **Apache (XAMPP)**. Ele atende dois tipos de cliente:

| Cliente | Como conversa com o back-end |
|---|---|
| **Loja** (HTML + JavaScript) | Requisições `fetch` em JSON para `backend/api/*.php` |
| **Área administrativa** (`frontend/pages/admin/*.php`) | Páginas PHP renderizadas no servidor, que chamam os serviços diretamente |

As regras de negócio ficam em um único lugar (`backend/services/`), usado pela API e pelo admin. Assim, uma regra nunca existe em duas versões.

## 2. Camadas e fluxo de uma requisição

```text
Navegador
  │
  ├─ Loja ── fetch JSON ──> backend/api/*.php          (entrada HTTP: método, login, CSRF, JSON)
  │                              │
  └─ Admin (PHP) ────────────────┤
                                 ▼
                    backend/services/*.php             (regras de negócio e validação)
                                 ▼
                    backend/models/*.php               (somente SQL, com PDO)
                                 ▼
                    MySQL — banco f1hub (9 tabelas)
```

| Camada | Pasta | Responsabilidade | Não faz |
|---|---|---|---|
| Entrada | `backend/api/` | Confere método HTTP, sessão e token CSRF; converte para JSON; traduz exceções em códigos HTTP | Não tem regra de negócio nem SQL |
| Regras | `backend/services/` | Valida dados, aplica regras, controla transações | Não conhece HTTP nem HTML |
| Dados | `backend/models/` | SQL com *prepared statements* | Não decide regras |
| Núcleo | `backend/core/` | Conexão, sessão, CSRF, respostas, leitura de campos, escapes | — |

A pasta `backend/controllers/` está vazia (só `.gitkeep`). O papel de *controller* é feito pelos arquivos de `backend/api/`.

## 3. Estrutura de pastas

```text
backend/
  bootstrap.php          Início de toda requisição (fuso, erros, autoload)
  .htaccess              Bloqueia o acesso direto às pastas internas
  api/                   Endpoints JSON (única parte pública do backend)
    auth.php  products.php  orders.php  subscriptions.php  health.php
  core/                  Infraestrutura
    Database  Session  Csrf  Response  Input  View  Flash  LoginThrottle
    AuthException  ConflictException  ValidationException
  models/                Category  Order  Plan  Product  Subscription  Team  User
  services/              AdminAccess  AuthService  OrderService  PlanService
                         ProductService  SubscriptionService
  config/                database.example.php / connection.example.php
                         (database.php é criado pelo instalador e fica fora do Git)
```

## 4. Inicialização (`bootstrap.php`)

Todo arquivo de `backend/api/` e do admin começa com `require __DIR__ . '/../bootstrap.php';`. O `bootstrap.php`:

- usa `declare(strict_types=1)` e fixa o fuso **America/Sao_Paulo**;
- desliga `display_errors` e liga `log_errors`: erros técnicos vão para o log do PHP e **nunca para a tela**;
- registra um *autoload* que carrega classes de `core/`, `models/` e `services/` pelo nome do arquivo.

## 5. Núcleo (`backend/core/`)

| Classe | Função |
|---|---|
| `Database` | Conexão PDO única (`Database::connection()`). Modo de erro por exceção, `FETCH_ASSOC`, *prepared statements* reais (`EMULATE_PREPARES = false`). Ao conectar, ativa o **modo SQL estrito** e fixa o fuso do MySQL em `-03:00` |
| `Session` | Sessão PHP: cookie `f1hub_session` com `HttpOnly` e `SameSite=Lax`; ID renovado no login; modo estrito; pasta de sessões própria; só guarda id, nome, e-mail e papel |
| `Csrf` | Token de 64 caracteres hexadecimais por sessão; `isValid()` compara com `hash_equals`; lê o token do campo `csrf_token` (formulário) ou do cabeçalho `X-CSRF-Token` (fetch) |
| `Response` | Respostas JSON padronizadas e cabeçalhos de segurança; `allowMethods()`, `text()` e `input()` (lê o corpo JSON) |
| `Input` | Leitura e normalização de campos do admin: `line`, `lines`, `id`, `list`, `checked`, `moneyToCents` (aceita "209,90", "1.299,90", "R$ 209"), `slug` |
| `View` | Apoio às páginas PHP: `e()` (escape HTML), `money()`, `dateTime()`, `redirect()` (HTTP 303), `securityHeaders()` |
| `Flash` | Mensagem de uma só exibição (padrão POST → redirecionamento → GET) |
| `LoginThrottle` | Limite de tentativas de login guardado no servidor (ver seção 9) |
| `AuthException` / `ConflictException` / `ValidationException` | Exceções que a API converte em 401/403, 409 e 422 |

## 6. API (`backend/api/`)

### Formato das respostas

```json
{ "ok": true,  "data": { } }
{ "ok": false, "error": "mensagem para o usuário", "fields": { "campo": "mensagem" } }
```

Todas as respostas saem com `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin` e `X-Frame-Options: DENY`.

| Código | Quando |
|---|---|
| 200 / 201 | Sucesso / recurso criado |
| 401 | Precisa entrar na conta |
| 403 | Token CSRF inválido ou sem permissão |
| 404 | Ação desconhecida |
| 405 | Método HTTP não permitido (a resposta traz `Allow`) |
| 409 | Algo mudou (preço, produto ou tamanho) |
| 422 | Dados inválidos (com `fields`) |
| 500 / 503 | Erro interno ou catálogo indisponível (detalhe só no log) |

### Endpoints

| Endpoint | Método | Login | CSRF | Descrição |
|---|---|---|---|---|
| `auth.php?action=me` | GET | — | — | Usuário logado (ou `null`) e o token CSRF |
| `auth.php?action=register` | POST | — | sim | Cria a conta (perfil `user`) e já inicia a sessão |
| `auth.php?action=login` | POST | — | sim | Entra: `email`, `password`, `remember` |
| `auth.php?action=logout` | POST | — | sim | Sai |
| `auth.php?action=profile` | POST | sim | sim | Altera o nome |
| `auth.php?action=password` | POST | sim | sim | Troca a senha: `currentPassword`, `newPassword`, `confirmPassword` |
| `products.php` | GET | — | — | Catálogo: `{ teams, categories, products }`, somente produtos **ativos**, preços em centavos |
| `orders.php?action=mine` | GET | sim | — | Pedidos do cliente, com itens |
| `orders.php?action=create` | POST | sim | sim | Fecha o pedido (PIX simulado) |
| `subscriptions.php?action=plans` | GET | — | — | Planos ativos |
| `subscriptions.php?action=mine` | GET | sim | — | Assinatura ativa e a última cancelada |
| `subscriptions.php?action=subscribe` | POST | sim | sim | Assina ou altera: `plan`, `team` (`surpresa` = todas), `shirtSize` |
| `subscriptions.php?action=cancel` | POST | sim | sim | Cancela a assinatura ativa |
| `health.php` | GET | — | — | Diagnóstico do banco; **só responde a 127.0.0.1 / ::1** |

Corpo de `orders.php?action=create`:

```json
{
  "items": [{ "productId": "slug-do-produto", "size": "M", "quantity": 2 }],
  "address": { "postalCode": "...", "state": "SP", "city": "...", "address": "...", "number": "..." },
  "expectedTotal": 12345,
  "checkoutKey": "identificador-da-finalizacao"
}
```

## 7. Serviços e regras de negócio (`backend/services/`)

### AuthService
- Nome: letras, 2 ou mais palavras, até 120 caracteres.
- Senha: 8 ou mais caracteres com letras e números, até 72 (limite do bcrypt). Guardada só como `password_hash()`; o hash é atualizado no login se o PHP passar a usar um algoritmo mais forte.
- E-mail e senha incorretos geram a **mesma mensagem e o mesmo tempo de resposta** (a senha é conferida mesmo quando o e-mail não existe).
- Todo cadastro nasce com `role = user`.
- As mesmas validações existem no front-end (`cadastro.js`), mas o servidor é quem decide.

### OrderService
- O navegador envia só **produto (slug), tamanho e quantidade**. Preço e total são **sempre recalculados** com os valores do banco.
- Até **10 unidades por item** e **20 itens diferentes** por pedido.
- Pagamento **PIX simulado com 5% de desconto**, arredondado ao centavo.
- Se o produto estiver inativo, o tamanho não existir ou o total exibido (`expectedTotal`) for diferente do calculado, o pedido é recusado com **409** para a tela se atualizar.
- O reenvio com a mesma `checkoutKey` (clique duplo) devolve o **mesmo pedido**, sem duplicar.
- O fechamento roda em **transação**, com as linhas dos produtos travadas (o admin não altera preço no meio da compra).
- Endereço validado: UF da lista oficial, cidade, logradouro e número com padrões próprios.

**Situação do pedido** (só avança; troca feita no admin):

```text
recebido ──> pago ──> enviado ──> entregue
   │          │
   └──────────┴──> cancelado        (cancelar só antes do envio)
```

`entregue` e `cancelado` são finais. A troca informa a situação que o administrador estava vendo: se outra pessoa já mudou, nada é alterado.

### SubscriptionService
- Exige login. Pagamento simulado: nada é cobrado.
- **Uma assinatura ativa por cliente**: assinar de novo com outro plano, equipe ou tamanho **altera** a atual (a linha do cliente é travada para duas abas não criarem duas assinaturas).
- Só planos ativos podem ser escolhidos.
- Equipe: uma do banco ou `surpresa` (gravada como `NULL`).
- Tamanho da camiseta (P, M, G, GG) obrigatório quando o plano inclui camiseta.
- Cancelar muda a situação para `cancelada` e registra a data (o histórico é preservado).

### ProductService e PlanService (CRUD do admin)
- Nome e *slug* únicos; o slug é gerado do nome quando fica em branco.
- Produto: preço maior que zero; preço "de" opcional e maior que o preço; ao menos um tamanho; "Único" não se mistura com P, M, G e GG; imagem escolhida entre as que já existem em `frontend/src/assets/images/`.
- Plano: frase de apoio obrigatória; preço mensal maior que zero; de 1 a 8 benefícios; **um único plano em destaque** ("Mais escolhido").
- Produto com pedidos e plano com assinaturas **não são excluídos, só desativados** (o histórico é preservado).

### AdminAccess
- Só contas com `role = admin`. O papel é lido **do banco a cada página**, não só da sessão.
- Sem login → `AuthException` 401 (o admin redireciona ao login). Logado sem ser admin → 403 ("Acesso restrito").

## 8. Modelos (`backend/models/`)

Contêm somente SQL (PDO com *prepared statements*). Nomes de coluna dinâmicos vêm sempre de listas fixas, nunca do usuário.

| Modelo | Tabelas | Operações principais |
|---|---|---|
| `User` | `users` | `findByEmail`, `findById`, `create`, `updatePasswordHash`, `updateName`, `search` (admin) |
| `Product` | `products`, `product_sizes` | `storefront`, `activeBySlugs` (com trava), `search`, `create`/`update` (com tamanhos, em transação), `setActive`, `delete` |
| `Plan` | `plans` | `storefront`, `activeBySlug`, `all`, `create`/`update` (mantém um único destaque), `setActive`, `delete` |
| `Subscription` | `subscriptions` | `activeForUser` (com trava), `lastCancelledForUser`, `create`, `change`, `cancel`, `search`, `totals` |
| `Order` | `orders`, `order_items` | `insert` (pedido e itens), `find`, `forUser`, `itemsFor`, `updateStatus`, `search`, `count`, `totals` |
| `Team` | `teams` | `all`, `idBySlug`, `exists` |
| `Category` | `categories` | `all`, `storefront`, `exists` |

## 9. Segurança

| Medida | Onde |
|---|---|
| Senhas só como hash (`password_hash` / `password_verify`) | `AuthService`, `User` |
| *Prepared statements* em todas as consultas | `backend/models/` |
| Token **CSRF** em toda requisição que altera dados | `Csrf`, `api/*.php`, `AdminAccess::isValidPost()` |
| Cookie de sessão `HttpOnly` + `SameSite=Lax`; ID renovado no login | `Session` |
| Sessão sem "Lembrar de mim" expira com o navegador ou após **2 h** sem uso; com "Lembrar de mim", dura **30 dias** | `Session` |
| **Limite de tentativas de login no servidor**: 5 erros por e-mail + IP, ou 20 por IP, dentro de 15 min, geram bloqueio de 5 min | `LoginThrottle` |
| Saída escapada com `htmlspecialchars` | `View::e()` |
| Preços e totais calculados no servidor | `OrderService` |
| Pastas internas bloqueadas pelo Apache (`Require all denied`); só `backend/api/` é pública | `backend/.htaccess`, `backend/api/.htaccess` |
| Papel de administrador conferido no banco a cada página | `AdminAccess` |
| Exportação CSV protegida contra injeção de fórmula (células que começam com `= + - @` recebem apóstrofo) | `pedidos-csv.php` |
| Cabeçalhos `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy` | `Response`, `View::securityHeaders()` |
| Instalador e `health.php` só respondem ao próprio computador | `instalar.php`, `health.php` |
| Erros técnicos só no log (`error_log('[F1Hub] ...')`), nunca na tela | `bootstrap.php` |

## 10. Área administrativa (`frontend/pages/admin/`)

Toda página começa com `require __DIR__ . '/includes/admin.php';`, que carrega o backend, envia os cabeçalhos de segurança e confere o acesso. A pasta `includes/` é bloqueada no navegador.

| Página | Função |
|---|---|
| `index.php` | Painel: receita, pedidos a processar, assinaturas ativas e receita mensal |
| `produtos.php`, `produto-form.php` | Lista com filtros; criar, editar, ativar/desativar e excluir produtos (com prévia do card) |
| `planos.php`, `plano-form.php` | Lista; criar, editar, ativar/desativar e excluir planos (com prévia do card da assinatura) |
| `pedidos.php`, `pedido.php` | Lista por situação, com busca; detalhe e troca de situação |
| `pedidos-csv.php` | Exporta a lista em CSV (`;` como separador, BOM UTF-8, até 5.000 linhas) |
| `assinaturas.php`, `usuarios.php` | Listas somente leitura |
| `sair.php` | Encerra a sessão |

Os formulários usam o padrão **POST → redirecionamento (303) → GET**, com token CSRF e mensagem `Flash`.

## 11. Banco de dados (resumo)

Estrutura completa em `database/database.sql`; detalhes em `database/README.md`.

| Tabela | Conteúdo |
|---|---|
| `users` | Clientes e administradores (`role`: `user` ou `admin`; e-mail único) |
| `teams`, `categories` | Equipes (5) e categorias de produto (6) |
| `products`, `product_sizes` | Produtos e tamanhos (P, M, G, GG, Único) |
| `plans` | Planos da F1Hub Box |
| `subscriptions` | Assinaturas (`ativa` / `cancelada`) |
| `orders`, `order_items` | Pedidos (`recebido`, `pago`, `enviado`, `entregue`, `cancelado`) e seus itens |

Decisões principais:

- **Dinheiro em centavos** (`INT`), para evitar erros de arredondamento.
- **Regras `CHECK`**: preço maior que zero, preço "de" maior que o preço, `total = subtotal − desconto`, quantidade maior que zero.
- **Histórico preservado**: `ON DELETE RESTRICT` em usuários, equipes, categorias, produtos e planos já usados. `CASCADE` só em tamanhos do produto e itens do pedido.
- **Cópia no momento da compra**: `order_items` guarda `product_name` e `unit_price_cents`, para o pedido não mudar se o produto for editado depois.
- **Modo SQL estrito** e fuso `-03:00` em toda conexão. Codificação `utf8mb4`, motor InnoDB.

## 12. Configuração e instalação

1. **Instalador (XAMPP):** `http://localhost/F1Hub/instalar.php` cria `backend/config/database.php`, executa `database/database.sql` e `database/seeds/dados_iniciais.sql` (5 equipes, 6 categorias, 45 produtos, 3 planos e 1 administrador de teste). Os scripts podem rodar mais de uma vez: só criam o que ainda não existe.
2. **Conexão:** `backend/config/database.php`; se o arquivo não existir, a conexão usa as variáveis de ambiente `F1HUB_DB_HOST`, `F1HUB_DB_PORT`, `F1HUB_DB_NAME`, `F1HUB_DB_USER` e `F1HUB_DB_PASSWORD`.
3. **Verificação:** `http://localhost/F1Hub/backend/api/health.php` confere a conexão e conta os registros de cada tabela.
4. **Hospedagem online:** ver `docs/PUBLICACAO.md` (use `database/f1hub_hospedagem.sql` e **não envie** `instalar.php`).

## 13. Como acrescentar um recurso

1. **Banco:** acrescente a tabela ou coluna em `database/database.sql` (e uma migração em `database/migrations/`).
2. **Model:** crie `backend/models/Nome.php` só com SQL.
3. **Service:** crie `backend/services/NomeService.php` com validação e regras; lance `ValidationException` (422) ou `ConflictException` (409).
4. **API:** crie `backend/api/nome.php` começando por `require __DIR__ . '/../bootstrap.php';`. Use `Response::allowMethods`, confira login e `Csrf::isValid` nas ações que alteram dados, e converta as exceções em respostas.
5. **Front-end:** acrescente a chamada em `frontend/js/services/` (ver `docs/DOCUMENTACAO_FRONTEND.md`).
