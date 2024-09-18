## Relevant files in the code base

There is a TON of code in `pxt-microbit`, and we definitely don't need to understand all of it!

- [See all diffs from MakeCode micro:bit frontend.](https://github.com/microsoft/pxt-microbit/compare/master...chibitronics:pxt-microbit:master)

### Key files


**Files we'll update most often:**

- `libs/core/chibiclip.ts`: This is the Chibi Clip extension code. This follows the format explained by the [MakeCode block API](https://makecode.com/defining-blocks). If we want to make changes to the Chibi Clip blocks, we will need to edit this file.
  - One undocumented part of the block API that we're using: `parts=chibiclip` is what is used to enable our Chibi Clip visualization.
- `sim/visuals/chibiclip.ts`: This file defines the Chibi Clip visualization. Most of the time if we want to edit the Chibi Clip visualization, we should edit this file.

**Other relevant files:**

- `libs/core/pxtparts.json`: This is a config file that tells MakeCode that we have our own custom vizualization, `chibiclip`.
- `sim/dalboard.ts`: This is the plumbing needed to connect our Chibi Clip visualization with the rest of the editor & hook up the state we will listen to.

