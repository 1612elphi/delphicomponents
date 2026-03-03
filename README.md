# delphicomponents

Grab-bag of small, dependency-free React components.

## StatusCircle

A circular status indicator that approximates [Linear](https://linear.app)'s issue status icons. Pure inline SVG, zero dependencies beyond React.

### States

| Status | Visual |
|---|---|
| `backlog` | Dotted circle outline |
| `todo` | Solid circle outline |
| `in-progress` | Pie wedge fill (0–100%) |
| `done` | Filled circle + checkmark |
| `cancelled` | Filled circle + X |

### Usage

Copy `StatusCircle/` into your project and import:

```tsx
import { StatusCircle } from "./StatusCircle";

<StatusCircle status="backlog" color="#888" className="h-4 w-4" />
<StatusCircle status="todo" color="#f97316" className="h-4 w-4" />
<StatusCircle status="in-progress" progress={75} color="#eab308" className="h-4 w-4" />
<StatusCircle status="done" color="#22c55e" className="h-5 w-5" />
<StatusCircle status="cancelled" color="#ef4444" className="h-5 w-5" />
```

### Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `status` | `"backlog" \| "todo" \| "in-progress" \| "done" \| "cancelled"` | — | **Required.** Which state to render. |
| `progress` | `number` (0–100) | `0` | Fill percentage. Only applies when `status="in-progress"`. |
| `color` | `string` | `"currentColor"` | Any CSS colour. |
| `className` | `string` | — | Applied to root `<svg>`. Use for sizing (e.g. Tailwind `h-4 w-4`). |
| `weight` | `number` (1–5) | `2` | Stroke thickness. Inner icons (check, X) scale with this. |

### Notes

- ViewBox is `0 0 24 24`. Size the component via CSS width/height.
- Follows the same sizing convention as [lucide-react](https://lucide.dev) — set dimensions via `className`, not a `size` prop.
- `"currentColor"` default means it inherits text colour out of the box.

## License

[Unlicense](LICENSE) — public domain.
