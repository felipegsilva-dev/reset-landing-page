# RESET — Saúde Mental na Educação

Landing page institucional do projeto **RESET**, uma plataforma que integra tecnologia, psicologia e educação para monitorar o bem-estar emocional de alunos em tempo real.

## Estrutura do Projeto

```
reset-landing-page/
├── index.html          # Página principal
├── css/
│   └── style.css       # Todos os estilos
├── js/
│   └── script.js       # Animação dos contadores e interações
├── assets/
│   ├── images/         # Imagens gerais
│   ├── icons/          # Ícones customizados
│   └── logos/          # Logotipos e variações da marca
└── README.md
```

## Tecnologias

- HTML5 semântico
- CSS3 (variáveis, Grid, Flexbox, animações)
- JavaScript vanilla (IntersectionObserver, requestAnimationFrame)
- Google Fonts: [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) + [Inter](https://fonts.google.com/specimen/Inter)

## Funcionalidades

- Navbar fixa com blur/glassmorphism
- Hero com animações de pulso e chips flutuantes
- Seção de estatísticas com contadores animados ao scroll
- Grade de soluções com hover interativo
- Ondas SVG de transição entre seções
- Totalmente responsivo (breakpoint em 900px)
- Respeita `prefers-reduced-motion`

## Como usar

Basta abrir o `index.html` diretamente no navegador — não requer build, bundler ou servidor.

```bash
# Opcionalmente, com live-server (Node.js):
npx live-server
```

## Paleta de Cores

| Variável        | Valor       | Uso                        |
|-----------------|-------------|----------------------------|
| `--purple`      | `#BC63FF`   | Destaque principal         |
| `--purple-dim`  | `#9B3DDB`   | Hover do roxo              |
| `--teal`        | `#2ECC71`   | Indicadores positivos      |
| `--navy`        | `#0D1B3E`   | Fundo escuro               |
| `--navy-mid`    | `#112352`   | Cards e seções escuras     |
| `--off-white`   | `#F0F4FF`   | Seção de contexto (clara)  |

---

© 2025 RESET — Saúde Mental na Educação
