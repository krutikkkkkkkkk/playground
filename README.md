# Playground

Where I put experiments: interface ideas, animations, 3D, and things I made to see if they would work. Some are polished, some are rough.

Live at [playground.krutikraut.com](https://playground.krutikraut.com)

## Experiments

| Experiment | What it is |
| --- | --- |
| [Butterfly loading](https://playground.krutikraut.com/butterfly-loading) ([code](butterfly-loading)) | A loading screen that goes from caterpillar to chrysalis to butterfly |

## How it works

Each experiment is a folder with its own `index.html`, and the folder name is its URL. They don't share code, so one can't break another. There is no build step, and every push to `main` goes live.

To run it locally:

```bash
npx serve .
```

## Adding an experiment

1. Create a folder, such as `my-experiment`, with an `index.html` inside.
2. Add preview images to `my-experiment/preview`, named `1.webp`, `2.webp` and so on, at 16:10. The home page plays through them on hover, and the last one is the cover.
3. Add a block to the top of `experiments.js`.
4. Add a row to the table above.

If an experiment needs explaining, give its folder a `README.md`.

---

Made by [Krutik Raut](https://krutikraut.com) · [@krutikkkkkkkkk](https://x.com/krutikkkkkkkkk)
