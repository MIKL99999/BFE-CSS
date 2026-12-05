# Two-column layout

Problem: https://bigfrontend.dev/css/two-column-layout

Lay out `.left` and `.right` side by side inside `.container`: widths in a 1:3 ratio, and `.left` at least 100px wide.

`style.css` holds the main solution (variant 1). Every variant is in `solutions/`; open `index.html` and switch between them with the dropdown.

| # | File | Idea | Notes |
|---|------|------|-------|
| 1 | [01-flex.css](solutions/01-flex.css) | `display: flex`, `flex-grow: 1` / `3`, `min-width: 100px` on `.left` | Splits free space, not width (see caveat below). |
| 2 | [02-grid.css](solutions/02-grid.css) | `display: grid; grid-template-columns: minmax(100px, 25%) auto` | `.left` is 25% (the 1 of 1:3) but never under 100px, `.right` takes the rest. All rules sit on `.container`. |

## Variant 1: flex

`.container` is a flex row. `flex-grow: 1` on `.left` and `flex-grow: 3` on `.right` split the free space 1:3, and `min-width: 100px` stops `.left` from shrinking below 100px. Below a 400px container the ratio gives way to the minimum: `.left` stays at 100px and `.right` takes the rest.

## Caveat: `flex-grow` splits free space, not width

`flex-grow` alone leaves `flex-basis: auto`, so each column starts from its content width and only the remaining space is shared 1:3. The columns here are empty, so the ratio is exact. With text inside, the wider content would make the columns drift away from 1:3.

`flex: 1` / `flex: 3` sets `flex-basis: 0` too, so the whole width is shared 1:3 whatever the content:

```css
.left  { flex: 1; min-width: 100px; }
.right { flex: 3; }
```

## Variant 2: grid

`minmax(100px, 25%)` gives `.left` a quarter of the container, so `.right` with `auto` gets the other three quarters: 1:3. Below a 400px container 25% is less than 100px; when the max of `minmax()` is smaller than the min, the max is ignored, so `.left` stays at 100px.

`auto` stretches to fill the leftover space only while `justify-content` is `normal` / `stretch` (the default). With long unbreakable content in `.left` an `auto` track could also grow; `1fr` instead of `auto` behaves the same here.

## Other ways

- Grid with `fr`: `grid-template-columns: minmax(100px, 1fr) 3fr`
- Width: `.left { width: 25%; min-width: 100px; }` with `.right { flex: 1; }` in a flex container.
