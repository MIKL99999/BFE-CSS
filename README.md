# BFE CSS — My Solutions

My solutions to the CSS problems on [BigFrontEnd.dev](https://bigfrontend.dev/css).

## Structure

Each problem lives in its own folder, named after the slug in the problem's URL:

```
bfe-css/
├── _template/                     # template for a new problem
│   ├── index.html
│   └── style.css
├── center-an-element-vertically/  # https://bigfrontend.dev/css/center-an-element-vertically
│   ├── index.html
│   ├── style.css                  # main solution
│   ├── solutions/                 # (optional) alternative approaches, one file each
│   └── NOTES.md                   # (optional) notes, alternative approaches
└── ...
```

## Adding a new problem

1. Take the slug from the problem URL: `https://bigfrontend.dev/css/<slug>`.
2. Copy the template:
   ```bash
   cp -r _template <slug>
   ```
3. Add the problem link and your solution to `index.html` and `style.css`.
4. Open `index.html` in a browser and check the result.
5. Commit:
   ```bash
   git add <slug>
   git commit -m "solve: <slug>"
   git push
   ```

## Progress

| # | Problem | Status |
|---|---------|--------|
| 1 | [center-an-element-vertically](https://bigfrontend.dev/css/center-an-element-vertically) | ✅ |
| 2 | [truncate-text-with-ellipsis-in-one-line](https://bigfrontend.dev/css/truncate-text-with-ellipsis-in-one-line) | ✅ |
| 3 | [truncate-text-in-multiple-lines-with-ellipsis](https://bigfrontend.dev/css/truncate-text-in-multiple-lines-with-ellipsis) | ✅ |
| 4 | [two-column-layout](https://bigfrontend.dev/css/two-column-layout) | ✅ |
| 5 | [modal-with-max-height](https://bigfrontend.dev/css/modal-with-max-height) | ✅ |
| 6 | [checkbox-style](https://bigfrontend.dev/css/checkbox-style) | ✅ |
| 7 | [nth-child](https://bigfrontend.dev/css/nth-child) | ✅ |
| 8 | [twitter-layout](https://bigfrontend.dev/css/twitter-layout) | ✅ |
