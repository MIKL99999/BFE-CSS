# Modal with max height

Problem: https://bigfrontend.dev/css/modal-with-max-height

`.modal` inside `.modals` has a 50px `.modal-header` and a `.modal-body` that fills the rest. The modal is 300px wide, at most 300px tall, centered in the viewport, and keeps at least 30px from the viewport top and bottom.

`style.css` holds the main solution (variant 1). Every variant is in `solutions/`; open `index.html` and switch between them with the dropdown.

| # | File | Idea |
|---|------|------|
| 1 | [01-flex.css](solutions/01-flex.css) | `.modals` is a flex container that centers the modal; `.modal` is a flex column with `flex: 0 0 50px` header and `flex: 1` body. |
| 2 | [02-grid.css](solutions/02-grid.css) | `.modals` uses `display: grid; place-items: center`; `.modal` uses `grid-template-rows: 50px auto`. |

## How the max height works

`height: 100%` makes the modal as tall as the space left inside `.modals` after the 30px padding, and `max-height: 300px` caps it. On a tall viewport the modal is 300px; on a short one it shrinks and keeps the 30px gaps.

The `padding` adds to the 100% size unless `box-sizing: border-box` is set. `index.html` sets it (and full-height `html, body`) for the local preview.
