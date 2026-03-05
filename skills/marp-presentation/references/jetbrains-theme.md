# JetBrains-Inspired Dark Theme for Marp

## Complete CSS Block

Copy this into the Marp frontmatter `style:` field:

```css
@import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard/dist/web/static/pretendard.min.css');
@import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&display=swap');

section {
  font-family: Pretendard, -apple-system, sans-serif;
  background-color: #1e1f22;
  color: #bcbec4;
}
section * {
  font-family: inherit;
}
h1, h2, h3 {
  color: #6C9EF8;
}
strong {
  color: #CF8E6D;
}
code {
  background-color: #2b2d30;
  color: #a9b7c6;
  font-family: 'JetBrains Mono', Pretendard, monospace;
}
pre {
  background-color: #2b2d30 !important;
  color: #bcbec4;
}
pre code {
  color: #bcbec4;
  font-family: 'JetBrains Mono', Pretendard, monospace;
}
blockquote {
  border-left: 4px solid #3574F0;
  color: #8b8e94;
}
a { color: #6C9EF8; }
table { border-collapse: collapse; width: 100%; }
table th {
  background-color: #3574F0;
  color: #ffffff;
  padding: 0.4em 0.8em;
}
table td {
  background-color: #2b2d30;
  color: #bcbec4;
  padding: 0.4em 0.8em;
  border-bottom: 1px solid #393b40;
}
table tr:nth-child(even) td {
  background-color: #232427;
}

/* Lead slides (section dividers) */
section.lead h1 { font-size: 2.5em; }
section.invert { background-color: #2b2d30; }

/* Small class for dense content */
section.small pre, section.small code { font-size: 0.7em; }
section.small table { font-size: 0.6em; }
section.small blockquote { font-size: 0.85em; }
section.small ul, section.small ol, section.small p { font-size: 0.85em; }

/* Multi-column layout */
.cols { display: flex; gap: 1.5em; align-items: flex-start; }
.cols > div { flex: 1; }
.cols figcaption, .cols p { font-size: 0.75em; text-align: center; color: #8b8e94; }

/* De-emphasized hash/ID text */
.hash { font-size: 0.75em; font-weight: 300; color: #5e6060; font-family: Consolas, monospace; }

/* Section header indicator */
header { font-size: 0.6em; color: #6C9EF8; opacity: 0.5; font-weight: 400; }
section.lead header { display: none; }
```

## Color Palette Reference

Based on JetBrains IDE (Darcula/New UI) color scheme:

| Token | Hex | Role |
|-------|-----|------|
| `bg-main` | `#1e1f22` | Main background |
| `bg-surface` | `#2b2d30` | Elevated surfaces (code, tables) |
| `bg-alt` | `#232427` | Alternating rows |
| `border` | `#393b40` | Subtle borders |
| `text` | `#bcbec4` | Primary text |
| `text-muted` | `#8b8e94` | Secondary text, captions |
| `text-dim` | `#5e6060` | De-emphasized (hashes, IDs) |
| `blue` | `#6C9EF8` | Headings, links, keywords |
| `brand` | `#3574F0` | Table headers, accents |
| `orange` | `#CF8E6D` | Bold text, highlights, strings |
| `code` | `#a9b7c6` | Inline code text |
| `white` | `#ffffff` | Table header text |

## Alternative Font Pairings

| Body | Code | Notes |
|------|------|-------|
| **Pretendard** | **JetBrains Mono** | Recommended. Inter-based + coding font |
| Inter | Fira Code | All-Latin alternative |
| Noto Sans KR | Source Code Pro | Google Fonts fallback |
| IBM Plex Sans KR | IBM Plex Mono | Unified IBM family |

## Alternative Color Palettes

### GitHub Dark
- bg: `#0d1117`, text: `#c9d1d9`, accent: `#58a6ff`, surface: `#161b22`

### Vercel/Next.js
- bg: `#000000`, text: `#ededed`, accent: `#0070f3`, surface: `#111111`

### Stripe Docs
- bg: `#0a2540`, text: `#adbdcc`, accent: `#635bff`, surface: `#1a3a5c`
