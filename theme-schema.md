# Editor Theme Format (`tail-editor-theme/0.1`)

A `tail-editor` theme is a standalone `theme.json` file that sets color tokens (light and dark variants) and reading typography tokens. Themes control editor appearance only and never alter stored content graphs.

## Structure

```json
{
  "schema": "tail-editor-theme/0.1",
  "id": "warm-paper",
  "name": "Warm Paper & Blueprint",
  "author": "Aslan French",
  "variants": {
    "light": {
      "ink": "#0c112b",
      "paper": "#fefcf9",
      "chrome": "#f3efe5",
      "line": "rgb(12 17 43 / 14%)",
      "borderControl": "rgb(12 17 43 / 36%)",
      "accent": "#2657eb",
      "onAccent": "#ffffff",
      "danger": "#b42318"
    },
    "dark": {
      "ink": "#e8e9f0",
      "paper": "#12152a",
      "chrome": "#1b1f38",
      "line": "rgb(232 233 240 / 16%)",
      "borderControl": "rgb(232 233 240 / 38%)",
      "accent": "#7c9cff",
      "onAccent": "#0c112b",
      "danger": "#ff7b72"
    }
  },
  "typography": {
    "sans": "'IBM Plex Sans', system-ui, sans-serif",
    "mono": "'IBM Plex Mono', ui-monospace, monospace",
    "fontSize": "16px",
    "lineHeight": "1.55",
    "measure": "42rem"
  }
}
```

## Token Mapping

| JSON key | CSS custom property | Role |
| --- | --- | --- |
| `variants.<mode>.ink` | `--ink` | Primary text & icon stroke |
| `variants.<mode>.paper` | `--paper` | Canvas & input background |
| `variants.<mode>.chrome` | `--chrome` | Sidebars & status bar background |
| `variants.<mode>.line` | `--line` | Subtle dividers |
| `variants.<mode>.borderControl` | `--border-control` | WCAG AA (`>= 3:1`) interactive borders |
| `variants.<mode>.accent` | `--accent` | Active tab, link, focus ring, primary action |
| `variants.<mode>.onAccent` | `--on-accent` | Label/icon ink inside primary accent fills |
| `variants.<mode>.danger` | `--danger` | Destructive actions & error text |
| `typography.sans` | `--font-sans` | Body prose & UI chrome |
| `typography.mono` | `--font-mono` | Titles, headings, code, and slugs |
| `typography.fontSize` | `--font-size` | Base document font size |
| `typography.lineHeight` | `--line-height` | Base document line height |
| `typography.measure` | `--measure` | Reading column width |
