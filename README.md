# Mastermind

Editor de apresentações em React + TypeScript, sucessor do editor monolítico `holy-grail.html`
(Dialcron v6). Roda no navegador, pode ser instalado como app e exporta apresentações em HTML
que abrem em qualquer navegador.

## O que ele faz

- **Edição no próprio slide:** texto, imagens, vídeos, formas e pacotes, editados direto no palco
  (seleção, arrastar, redimensionar, alinhar, copiar e colar entre slides).
- **Slides base:** cabeçalhos, rodapés e fundos repetidos em vários slides.
- **Animação:** linha do tempo com entradas, saídas, interpolação entre slides e efeitos de texto
  (gradiente, sombra, contorno, reflexo, animação por letra).
- **Pacotes:** elementos com formulário próprio e animação na apresentação. Embutidos: código
  (`code`), gráfico (`chart`), tela simulada (`sim`), QR Code (`qr`) e estilingue (`slingshot`). Outros
  podem ser importados (`.dialcron-pkg.json`).
- **Apresentar:** tela cheia (F5), visão do apresentador com notas, cronômetro e próximo slide, e
  tela de exibição separada para o projetor.
- **Ao vivo:** a plateia entra pelo celular com um código e conversa nos slides marcados.
- **Arquivos:** `.mmdeck` para salvar e continuar editando, `.html` para apresentar e PDF para imprimir.
  O rascunho fica salvo no navegador e há lista de recentes.
- **App instalável:** funciona sem internet depois da primeira visita e, no Chrome e no Edge, abre
  `.mmdeck` com dois cliques.

Funciona no Chrome, no Edge e no Firefox (os testes e2e rodam nos dois motores).

## Stack

- **Vite 6** + **React 18** + **TypeScript strict** (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`)
- **Zustand + Immer** para o estado do deck; histórico por snapshots
- **Tailwind CSS** com os tokens do design original
- **Vitest** (unit), **Playwright** (e2e em Chromium e Firefox), **Storybook** (visual)
- **Cloudflare Worker** com Durable Object para as salas ao vivo

## Scripts

```bash
npm install
npm run dev                # http://127.0.0.1:5173
npm run dev:worker         # worker das salas ao vivo (porta 8787)
npm run typecheck          # app + worker
npm run lint
npm run format:check
npm run test               # Vitest
npm run test:coverage
npm run test:e2e           # Playwright, Chromium e Firefox
npm run test:e2e:chromium
npm run test:e2e:firefox
npm run build
npm run storybook
```

O CI (`.github/workflows/ci.yml`) roda formatação, lint, typecheck, testes unitários, build e e2e
nos dois navegadores a cada push e PR.

## Estrutura

```
src/
  main.tsx              # escolhe a tela pela URL: editor, /join (plateia) ou /screen (projetor)
  App.tsx               # editor
  components/           # Layout, Sidebar, Stage, Inspector, Timeline, Text, PackageManager, common
  editor/               # ações do editor (inserir, arrumar, atalhos, efeitos, área de transferência, PWA)
  store/                # deckStore (Zustand + Immer + histórico) e uiStore
  packages/
    core/               # tipos, registro, deck, mídia, armazenamento, exportação, .mmdeck, host dos pacotes
    code/ chart/ sim/ qr/ slingshot/   # pacotes embutidos
    index.ts            # registerBuiltins (ordem = ordem do CSS)
  live/                 # cliente das salas ao vivo e protocolo
  spectator/            # telas da plateia (/join) e do projetor (/screen)
worker/                 # Cloudflare Worker + Durable Object das salas
public/
  presentation-template.html   # template da apresentação exportada
  manifest.webmanifest, sw.js  # app instalável e cache offline
tests/unit/             # Vitest
tests/e2e/              # Playwright
docs/                   # guias (abaixo) e histórico
```

## Como o editor funciona

O palco é um iframe com o deck em HTML real. Seleção, arraste e edição de texto acontecem dentro
dele, pelo script `src/packages/core/editorBridge.script.ts` (TypeScript compilado para uma string
pelo plugin `vite.inlineScript.ts`). O React conversa com o iframe por `postMessage`
(`iframeBridge.ts`) e guarda o deck no `deckStore`.

```ts
interface Slide {
  id: string;
  html: string; // <section class="slide ...">...</section>
}
interface Deck {
  title: string;
  slides: Slide[];
  // + slides base, configurações, transições
}
```

Prévias, apresentação, visão do apresentador e telas da plateia rodam em iframes com `sandbox`
(`frameSandbox.ts`), isolados do editor. O código de pacotes importados não roda no palco de edição;
só na apresentação, que fica nesse iframe isolado.

## Arquivos

| Formato              | Para quê                         | Conteúdo                                                          |
| -------------------- | -------------------------------- | ----------------------------------------------------------------- |
| `.mmdeck`            | Salvar e continuar editando      | zip com `manifest.json`, `deck.json`, `media/*` e `packages.json` |
| `.html`              | Apresentar em qualquer navegador | slides, CSS e runtime dos pacotes num arquivo só                  |
| `.dialcron-pkg.json` | Compartilhar pacotes             | `{ format: 'dialcron-package', spec: 1, packages: [...] }`        |

O `.mmdeck` guarda cada mídia uma vez só e leva junto os pacotes importados que a apresentação usa,
para abrir em outro computador sem "Pacote ausente". O editor também abre `.html` exportados por ele
e pelo editor antigo. Detalhes em `src/packages/core/mmdeck.ts`.

## Guias

- **Criar um pacote:** [`docs/PACKAGES.md`](docs/PACKAGES.md) (com um exemplo em `docs/examples/`).
- **Deploy no Cloudflare e CI/CD:** [`docs/DEPLOY.md`](docs/DEPLOY.md).
- **Interação ao vivo:** [`docs/LIVE.md`](docs/LIVE.md).
- **Decisão de arquitetura (2026-11-10):** [`ARCHITECTURE.md`](ARCHITECTURE.md).
- **Histórico da fase com vários agentes:** [`docs/history/`](docs/history/) (contrato, quadro e
  sincronização, mantidos só como registro).
