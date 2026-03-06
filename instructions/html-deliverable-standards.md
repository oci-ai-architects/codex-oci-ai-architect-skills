# Instruction Module: HTML Deliverable Standards

## Purpose
Standards for producing high-quality, standalone HTML prototypes and solution portals.

---

## Core Principle
Single HTML file. No build tools. No npm. Works by double-clicking in any browser.

## CDN Versions (PINNED — Never Change in Working Files)

```html
<!-- Google Fonts - no version pin needed, stable -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">

<!-- Tailwind CSS — PINNED to 3.4.17 (v4 breaks v3 tailwind.config syntax) -->
<script src="https://cdn.tailwindcss.com/3.4.17"></script>

<!-- Lucide Icons — PINNED to 0.563.0 -->
<script src="https://unpkg.com/lucide@0.563.0/dist/umd/lucide.js"></script>

<!-- Mermaid — PINNED to v10 (v11 has breaking changes) -->
<script src="https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js"></script>
```

**NEVER use:** `@latest`, unversioned URLs, or npm packages.

## Tailwind Config (Required)

```js
tailwind.config = {
  theme: {
    extend: {
      colors: {
        oracle: {
          red: '#C74634',
          'red-dark': '#A33B2C',
          'red-light': 'rgba(199, 70, 52, 0.08)'
        },
        brand: {
          blue: '#1D4ED8',
          purple: '#7C3AED',
          green: '#059669',
          amber: '#D97706',
          cyan: '#0891B2'
        }
      },
      fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] }
    }
  }
}
```

## Mermaid Config

```js
mermaid.initialize({
  startOnLoad: true,
  theme: 'base',
  themeVariables: {
    primaryColor: '#fef2f2',
    primaryBorderColor: '#C74634',
    primaryTextColor: '#1e293b',
    lineColor: '#94a3b8',
    fontFamily: 'Inter, system-ui, sans-serif',
    fontSize: '13px'
  },
  flowchart: { useMaxWidth: true, htmlLabels: true, curve: 'basis' }
});
```

## PROTOTYPE Banner (Always Required)

```html
<div style="background:#C74634;color:white;text-align:center;padding:8px;font-size:14px;font-weight:600;position:sticky;top:0;z-index:50;">
  PROTOTYPE — For Demonstration Purposes Only
</div>
```

## Page Initialization (End of Body)

```html
<script>
  // Initialize Lucide icons after DOM ready
  lucide.createIcons();
</script>
```

## Quality Checklist

- [ ] Single HTML file (no external local files)
- [ ] All CDN URLs pinned to specific versions
- [ ] `tailwind.config` includes oracle-red color definitions
- [ ] Lucide icons render (not blank squares) — requires `lucide.createIcons()` call
- [ ] Mermaid diagrams render (not raw text) — check console for errors
- [ ] PROTOTYPE banner visible (sticky, always in view)
- [ ] Core interaction works end-to-end
- [ ] No broken navigation links
- [ ] No real customer data
- [ ] Works without internet? (optional but preferred for offline demos)

## Anti-Patterns

| Don't | Do Instead |
|-------|-----------|
| `cdn.tailwindcss.com` (no version) | `cdn.tailwindcss.com/3.4.17` |
| `@latest` in unpkg URLs | `@0.563.0` |
| Tailwind v4 config syntax | v3 config with `tailwind.config = {...}` |
| Multiple HTML files with CSS/JS references | Self-contained single file |
| `<img src="./local-file.png">` | Inline base64 or remote URL |
| `onclick="functionName()"` (global scope) | Attach listeners in `<script>` block |
| Mermaid in `<pre>` without init | `mermaid.initialize()` before diagrams |

## Folder Structure for Multi-Page Portals

```
deliverables/html/
├── index.html          # Main solution design portal
└── uc/                 # Use case subpages
    ├── use-case-1.html
    ├── use-case-2.html
    └── ...
```

Each subpage should also be self-contained with pinned CDN versions.
