# Truncate text in multiple lines with ellipsis

Problem: https://bigfrontend.dev/css/truncate-text-in-multiple-lines-with-ellipsis

Same as [one-line truncation](../truncate-text-with-ellipsis-in-one-line/), but allow up to 3 lines and show `…` at the end of line 3. Shorter text must stay as is.

The problem page did not show its HTML when fetched, so the class name `.multi-line` is assumed by analogy with `.one-line` from problem 2. Rename it if BFE uses another one.

`style.css` holds the main solution (variant 1). Every variant is in `solutions/`; open `index.html` and switch between them with the dropdown.

| # | File | Idea | Notes |
|---|------|------|-------|
| 1 | [01-webkit-line-clamp.css](solutions/01-webkit-line-clamp.css) | `display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 3; overflow: hidden` | The standard answer. Prefixed, but works in all modern browsers, Firefox included. |
| 2 | [02-max-height-fails.css](solutions/02-max-height-fails.css) | `max-height: 3 * line-height; overflow: hidden` | **Fails.** Cuts after 3 lines but draws no `…`: `text-overflow: ellipsis` only works on one line. |

## Why all four properties

- `display: -webkit-box` and `-webkit-box-orient: vertical` are the old flexbox model. `-webkit-line-clamp` only works with exactly this pair.
- `-webkit-line-clamp: 3` keeps at most 3 lines and puts `…` at the end of the last one.
- `overflow: hidden` hides lines 4 and beyond. Without it they still render below.

No `white-space: nowrap` and no `text-overflow` here: the text must wrap.

## Gotchas

- Padding: the box keeps its `padding-bottom`, so with `overflow: hidden` part of line 4 can peek through the padding. Use no bottom padding on the clamped element, or put the padding on a wrapper.
- A long word with no spaces is clamped too, but may get cut mid-word.
- The unprefixed `line-clamp` property is still a draft; do not rely on it yet.

## Without line-clamp

There is a float trick (a full-height `::before` float that pushes a `…` float to the end of the text), but it needs a wrapper element and a solid background behind the `…`. For a single element, use line-clamp. In JS you would measure `scrollHeight > clientHeight` and trim the string word by word.
