# Build Finder

Every hardware build that runs a chosen LLM at the speed you need, cheapest per token per second first:
https://wanabai.com/build-finder/

This repository holds the published site, two built files:

- `index.html`: the page. Pick a model, the tokens per second each session should get, the most you would pay per tok/s
  and the sessions at once; it lists every measured build and every estimate that handles them, by the price of the
  whole build divided by its speed. The catalog, the model and the typeface are inside the file, so it makes no request
  once loaded.
- `paper.html`: how every speed and price on the page is worked out, and how the estimates compare with measured runs.
  It is written from the same data and code as the page, so its numbers are the page's own.

GitHub Pages serves them from the root of the `main` branch.

The page embeds the Inter typeface, copyright 2020 The Inter Project Authors, under the SIL Open Font License 1.1
(`inter-LICENSE.txt`).
