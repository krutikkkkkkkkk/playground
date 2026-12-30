# Playground

Small interface experiments. Each one is a folder with its own `index.html`, served at `playground.krutikraut.com/<folder>`. There is no build step.

| Experiment | Path |
| --- | --- |
| Butterfly loading | `/butterfly-loading` |

## Butterfly loading

A loading screen that follows a monarch from caterpillar to chrysalis to butterfly. Built with three.js, loaded from a CDN. All shapes and textures are generated in code.

- `setProgress(0-100)` drives it from real loading progress and stops the automatic loop.
- `/butterfly-loading?clean` hides the replay button and slider, for recording.

Idea inspired by [@rohangotwal](https://x.com/rohangotwal)'s caterpillar loading UI.

## Run locally

```bash
npx serve .
```

## Add an experiment

Create a folder with an `index.html`, then add it to the list in the root `index.html`.
