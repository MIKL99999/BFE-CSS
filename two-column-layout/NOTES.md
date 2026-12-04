# Two-column layout

Problem: https://bigfrontend.dev/css/two-column-layout

Lay out `.left` and `.right` side by side inside `.container`: widths in a 1:3 ratio, and `.left` at least 100px wide.

## Solution

`.container` is a flex row. `flex-grow: 1` on `.left` and `flex-grow: 3` on `.right` split the free space 1:3, and `min-width: 100px` stops `.left` from shrinking below 100px. Below a 400px container the ratio gives way to the minimum: `.left` stays at 100px and `.right` takes the rest.

## Caveat: `flex-grow` splits free space, not width

`flex-grow` alone leaves `flex-basis: auto`, so each column starts from its content width and only the remaining space is shared 1:3. The columns here are empty, so the ratio is exact. With text inside, the wider content would make the columns drift away from 1:3.

`flex: 1` / `flex: 3` sets `flex-basis: 0` too, so the whole width is shared 1:3 whatever the content:

```css
.left  { flex: 1; min-width: 100px; }
.right { flex: 3; }
```

## Other ways

- Grid: `.container { display: grid; grid-template-columns: minmax(100px, 1fr) 3fr; }`
- Width: `.left { width: 25%; min-width: 100px; }` with `.right { flex: 1; }` in a flex container.
