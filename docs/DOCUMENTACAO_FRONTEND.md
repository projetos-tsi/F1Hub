# Documentação técnica — Front-end

> F1 Hub · Projeto Integrador (Senac — Sistemas para Internet)
> Responsáveis: Murilo de Oliveira Calixto (Front-end Lead) e Felipe Santana Alencar (Design Lead)
> Complementa `docs/IDENTIDADE_VISUAL.md`, `docs/ARQUITETURA.md` e `docs/INTEGRACAO_F1_HUB.md`.

## 1. Visão geral

O front-end do F1 Hub usa **HTML5, CSS3 e JavaScript com módulos ES, sem frameworks e sem etapa de compilação**: o navegador carrega os arquivos como estão. A tipografia (Inter e Syncopate) vem do Google Fonts.

| Parte | Tecnologia | Onde fica |
|---|---|---|
| **Loja** | Páginas HTML + CSS por página + módulos JavaScript | `frontend/home.html`, `frontend/src/pages/*.html`, `frontend/js/` |
| **Área administrativa** | PHP renderizado no servidor + `admin.js` (melhoria progressiva) | `frontend/pages/admin/*.php` |

Regra central: **o front-end nunca decide preço, total ou permissão**. Ele exibe os dados que a API entrega e o servidor confere tudo de novo (ver `docs/DOCUMENTACAO_BACKEND.md`).

## 2. Estrutura de pastas

```text
frontend/
  index.php                 Entrada da loja: inclui home.html
  home.html                 Página inicial
  css/styles.css            Folha de estilo do template (mantida)
  src/
    pages/                  Páginas da loja (HTML)
    style/                  CSS: base (style.css) e um arquivo por página
    assets/images/          Imagens de produtos, logo e fundos por equipe
    assets/videos/          Vídeos dos cards de equipe (5 equipes)
  js/
    main.js                 Ponto de partida de todas as páginas da loja
    cadastro.js             Tela de cadastro
    admin.js                Melhorias do admin (confirmações e prévias)
    pages/                  Um módulo por página
    services/               Única camada que conversa com a API e guarda estado
    ui/                     Componentes reutilizáveis
    data/size-guide.js      Tabelas do guia de medidas
  pages/admin/              Área administrativa (PHP)
```

## 3. Páginas da loja

Todas incluem `reset.css` e carregam o CSS da própria página.

| Página | Arquivo | CSS | JavaScript |
|---|---|---|---|
| Início | `home.html` (via `index.php`) | `style.css`, `style-team-video.css` | `main.js` → `home-page.js` |
| Catálogo geral | `src/pages/catalogo.html` | `style-catalogo.css` | `main.js` → `general-catalog-page.js` |
| Equipes | `equipes.html` | `style-equipes.css`, `style-team-video.css` | `main.js` |
| Página de cada equipe | `ferrari.html`, `mercedes.html`, `rbr.html`, `mclaren.html`, `williams.html` | `style-equipes.css` | `main.js` → `catalog-page.js` |
| Produto | `produto.html` | `style-produto.css` | `main.js` → `product-page.js` |
| Carrinho | `carrinho.html` | `style-carrinho.css` | `main.js` → `cart-page.js` |
| Finalização | `checkout.html` | `style-checkout.css` | `main.js` → `checkout-page.js` |
| Assinatura F1Hub Box | `assinatura.html` | `style-assinatura.css` | `main.js` → `subscription-page.js` |
| Minha conta | `conta.html` | `style-conta.css` | `main.js` → `account-page.js` |
| Login | `login.html` | `login.css` | `login-page.js` |
| Cadastro | `cadastro.html` | `login.css`, `cadastro.css` | `cadastro.js` |
| Privacidade e Termos | `privacidade.html`, `termos.html` | `style-institucional.css` | `main.js` |

`main.js` importa todos os módulos de página e chama o `init` de cada um. Cada `init` só age se encontrar na página os elementos que procura, então um único `main.js` serve a todas as telas.

## 4. Módulos JavaScript

### 4.1 `main.js` — comportamento comum a todas as páginas
- Menu suspenso de equipes e categorias (abre por clique no celular e por *hover* ou foco no desktop) e menu "hambúrguer" até 800 px.
- Carrega o catálogo (`catalogService.load()`), remove do carrinho os itens que deixaram de ser vendidos e monta o menu de categorias com as que têm produtos ativos.
- Contador do carrinho no cabeçalho (atualizado pelo evento `f1hub:cart-updated`).
- Botão de conta: "Minha conta" se houver sessão; senão, login com `?redirect=` para voltar à página atual.
- Teclado: `Esc` fecha menus, busca e menu móvel.

### 4.2 `services/` — dados e estado
| Módulo | Função |
|---|---|
| `api-client.js` | Cliente da API PHP: envia e recebe JSON, guarda o token CSRF e o manda em toda requisição que altera dados. Se o token vencer, busca outro e **repete a requisição uma vez**. Erros chegam como `ApiError` |
| `auth-service.js` | Usuário logado (a fonte da verdade é a sessão do servidor, consultada uma vez por página); `safeRedirectTarget()` só aceita `?redirect=` para o próprio site |
| `catalog-service.js` | Carrega os produtos **ativos** de `products.php` uma vez por página; depois responde na hora (busca sem acentos e sem diferenciar maiúsculas, com várias palavras em qualquer ordem; filtros por equipe, categoria, tamanho e piloto; ordenação). Tem o objeto `routes` com os endereços das páginas e `pixDiscount()` (5%, mesma conta do servidor) |
| `cart-service.js` | Carrinho no `localStorage` (chave `f1hub.cart.v1`). Guarda **só slug, tamanho e quantidade**, nunca o preço. Limites: 10 unidades por item e 20 itens diferentes. `prune()` remove o que deixou de ser vendido e guarda o aviso (`f1hub.cart.removed`) |
| `subscription-service.js` | Planos e assinatura do cliente, via `subscriptions.php`; opção "Surpresa" (todas as equipes) |

### 4.3 `pages/` — um módulo por tela
| Módulo | O que faz |
|---|---|
| `home-page.js` | Banner em carrossel (pausa com o mouse, com foco ou com a aba oculta), vitrines, abas por modelagem e escolha de piloto |
| `general-catalog-page.js` | Catálogo com filtros e ordenação; filtros iniciais pela URL (`?category=`, `?pilot=`, `?team=`) |
| `catalog-page.js` | Página de uma equipe: produtos com painel de filtros, "limpar filtros" e botão de carregar mais |
| `product-page.js` | Produto, tamanhos, guia de medidas em `<dialog>` e produtos similares; produto desativado mostra "não encontrado" |
| `cart-page.js` | Itens, economia em promoções e aviso dos itens retirados |
| `checkout-page.js` | Exige login; valida o endereço com as mesmas regras do servidor; envia produto, tamanho e quantidade, mais `expectedTotal` e uma `checkoutKey`; se o preço mudou, o servidor recusa (409) e a tela é atualizada |
| `subscription-page.js` | Planos do banco; monta a box (plano, equipe e tamanho); assinar e alterar |
| `account-page.js` | Dados do cliente, pedidos com linha do tempo da situação, "Comprar de novo" e assinatura (cancelamento) |
| `login-page.js` | Login e redirecionamento: `?redirect=` ou, sem ele, painel para administradores e "Minha conta" para clientes |
| `cadastro.js` | Valida os campos no navegador, alterna a visibilidade das senhas e envia o cadastro a `auth.php` |

### 4.4 `ui/` — componentes reutilizáveis
| Módulo | Função |
|---|---|
| `product-card.js` | Modelos de card de produto (selo, preço "de/por", preço no PIX), resultado de busca e `escapeHtml()` para toda informação que entra no HTML |
| `product-carousel.js` | Carrossel horizontal com setas, usando rolagem nativa com `scroll-snap` (toque, trackpad e teclado) |
| `search-controller.js` | Busca instantânea em painel; avisa se o catálogo não chegou |
| `filter-panel.js` | No celular, o painel de filtros fica recolhido atrás do botão "Filtrar por" |
| `team-videos.js` | Vídeo ao passar o cursor (ou focar com o teclado) nos cards de equipe |

## 5. Fluxos principais

### Catálogo
`main.js` → `catalogService.load()` → `GET backend/api/products.php` → cada página renderiza a partir da memória, sem novas requisições. Se a API não responder, as páginas mostram um aviso no lugar dos produtos.

### Compra
```text
Carrinho (localStorage: slug, tamanho, quantidade)
  → checkout.html (exige login; endereço; PIX com 5% de desconto)
  → POST orders.php?action=create  { items, address, expectedTotal, checkoutKey }
  → servidor recalcula tudo com os preços do banco
  → número do pedido  →  "Minha conta" mostra o pedido com a linha do tempo
```

### Assinatura
`assinatura.html` → `GET subscriptions.php?action=plans` → escolha de plano, equipe (ou "Surpresa") e tamanho → `POST subscribe`. O cancelamento fica em "Minha conta".

### Sessão e segurança no navegador
- A sessão é um cookie `HttpOnly` do servidor; o JavaScript não lê o cookie. `auth-service.js` pergunta ao servidor quem está logado.
- Toda requisição que altera dados leva o cabeçalho `X-CSRF-Token`.
- Todo texto vindo do banco ou do usuário passa por `escapeHtml()` antes de entrar no HTML.
- O destino `?redirect=` só é aceito se apontar para o próprio site.

## 6. Estilo (CSS)

- **Tokens** no bloco `:root` de `src/style/style.css`: cores (`--carbon`, `--red`, `--red-dark`, `--surface`, `--canvas`, `--line`, `--muted`, `--green` e uma cor por equipe), `--page` (largura máxima de 1440 px), `--radius` (18 px) e `--shadow`. Valores e uso estão em `docs/IDENTIDADE_VISUAL.md` e no Design Guide.
- Um arquivo CSS por página, mais o `style.css` de base e o `reset.css`.
- Cada equipe tem um fundo próprio atrás das fotos, definido por `[data-team="..."]`.
- O admin usa `style-admin.css`, com o mesmo visual da loja.

### Responsividade
Abordagem *desktop-first* com `max-width`. Principais pontos de quebra usados: **1120, 1100, 1000, 960, 900, 820, 800, 620, 560, 520 e 420 px**. O menu vira "hambúrguer" até 800 px e a interface foi conferida de 320 px até o desktop.

### Acessibilidade
- Link "Pular para o conteúdo" (`.skip-link`) e texto só para leitores de tela (`.sr-only`).
- Foco visível (`:focus-visible`) com anel vermelho, além de foco por teclado nos cards de equipe.
- Mensagens com `role="status"` e `role="alert"`; campos inválidos com `aria-invalid="true"` e texto de erro iniciado por "⚠".
- Menu com `aria-expanded`; botões do cabeçalho com `aria-label`.
- Janelas de guia de medidas e de confirmação com `<dialog>` nativo (fecham com `Esc`).
- `prefers-reduced-motion` respeitado nas animações.

## 7. Área administrativa (visão do front-end)

As páginas são PHP e funcionam **sem JavaScript**. O `admin.js` só melhora a experiência: janela de confirmação própria (`<dialog>` no visual do site, em vez do `confirm()` do navegador) para formulários com `data-confirm`, prévia ao vivo do card de produto e de plano, e rolagem do menu no celular até a seção atual. Detalhes de cada página no `docs/DOCUMENTACAO_BACKEND.md`, seção 10.

## 8. Como acrescentar uma página

1. Crie `frontend/src/pages/nova.html` copiando o cabeçalho e o rodapé de uma página existente, com `reset.css` e um `style-nova.css`.
2. Carregue `<script type="module" src="../../js/main.js">`.
3. Crie `frontend/js/pages/nova-page.js` exportando `initNovaPage(catalogReady)`; ele deve **encerrar logo** se os elementos da página não existirem.
4. Importe e chame o `init` em `main.js`.
5. Se precisar de dados novos, crie o método em `js/services/` (que chama `api` de `api-client.js`) e o endpoint em `backend/api/`.
6. Acrescente o endereço em `routes` (`catalog-service.js`).
