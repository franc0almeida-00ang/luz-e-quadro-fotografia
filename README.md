# Luz & Quadro — Estúdio Fotográfico

Website institucional para a Luz & Quadro, estúdio de fotografia autoral em Florianópolis/SC especializado em casamentos, retratos corporativos, ensaios newborn e cobertura de eventos.

## Stack

HTML5, CSS3 e JavaScript puro (vanilla) — sem frameworks, sem build tools, sem dependências de npm.

## Estrutura

```
luz-e-quadro-fotografia/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## Como visualizar localmente

Basta servir a pasta com qualquer servidor estático, por exemplo:

```bash
python3 -m http.server 8307
```

Depois acesse `http://localhost:8307` no navegador.

## Funcionalidades

- Layout 100% responsivo (mobile, tablet, desktop)
- Header fixo com fundo dinâmico ao rolar a página
- Menu hambúrguer mobile com painel lateral
- Contadores animados (ensaios, anos de atuação, especialidades, avaliação média) via `requestAnimationFrame` + `IntersectionObserver`, disparados uma única vez
- Animações de entrada por scroll (`[data-aos]` + `IntersectionObserver`)
- Acordeão de perguntas frequentes com animação de altura via JavaScript
- Formulário de contato com validação nativa e handler de envio demonstrativo (sem backend)
- Botão flutuante do WhatsApp com efeito de pulso
- Meta tags de SEO e Open Graph, `lang="pt-BR"`, HTML semântico e atributos de acessibilidade (`aria-label`, `alt`, `aria-live`)

## Paleta de cores

| Variável | Valor | Uso |
|---|---|---|
| `--bg` | `#111014` | Fundo principal |
| `--bg-alt` | `#17161b` | Fundo de seções alternadas |
| `--card` | `#1d1c22` | Cartões e formulários |
| `--border` | `#302e38` | Bordas |
| `--text` | `#f4f2f0` | Texto principal |
| `--text-muted` | `#a39fae` | Texto secundário |
| `--accent` | `#e0a458` | Âmbar — destaque principal |
| `--accent-2` | `#8c7ae6` | Roxo — uso pontual |

Tipografia: `DM Serif Display` (títulos) + `DM Sans` (corpo de texto), via Google Fonts.
