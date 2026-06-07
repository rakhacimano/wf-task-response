Work Fusion screenshot reference

Color tokens, converted from the existing UI CSS and validated against the provided screenshots:

```css
:root {
  --bg: oklch(98.2% 0.002 255.0);
  --surface: oklch(100.0% 0.000 299.1);
  --fg: oklch(21.0% 0.032 264.8);
  --muted: oklch(55.1% 0.024 264.6);
  --border: oklch(92.8% 0.006 266.1);
  --accent: oklch(54.1% 0.247 293.0);
}
```

Font stacks:

- Display: `figmaSans`, `figmaSans Fallback`, `SF Pro Display`, system-ui, Helvetica, sans-serif.
- Body: `figmaSans`, `figmaSans Fallback`, `SF Pro Text`, system-ui, Helvetica, sans-serif.
- Mono: `figmaMono`, `figmaMono Fallback`, `SF Mono`, Menlo, ui-monospace, monospace.

Observed layout posture:

- 356px pale sidebar with nested section groups, left rail guide lines, and lavender active row fills.
- Main workspace is a large white rounded canvas with a 1px cool-grey border and subtle shadow.
- Topbar is 104px tall in the screenshot composition, with a small sidebar-toggle icon, breadcrumb text, administrator selector, and circular avatar.
- Content begins with a compact page title row: 64px purple gradient icon, 32px title, muted subtitle, and a right-aligned primary CTA.
- Data pages use a bordered table shell with toolbar row, 1px grid lines, sticky-looking grey table header, pill status chips, colored icon buttons, and bottom pagination.
