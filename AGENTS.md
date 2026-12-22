# C-3PO.nvim

Neovim color picker, converter, yanker and highlighter, forked from uga-rosa/ccc.nvim (`:Ccc` is now `:C3`, `require("ccc")` is `require("c3po")`). Setup, commands and release flow: `.github/CONTRIBUTING.md`.

## Commands

- `make test`: vusted suite in `test/`. Run before every commit.
- `make format`: stylua. CI runs `stylua --check lua test`.
- `make demo` loads the user's own Neovim config, so its output depends on the machine. Run it only when a demo is out of date.
- Codecov statuses are informational. Still read its PR comment and add the missing cases.

## Where things live

- `lua/c3po/core.lua`: `Core:pick()` asks the LSP first (`opts.lsp`), then the pickers, and applies `recognize` to choose input and output.
- `lua/c3po/handler/picker.lua`: `pick()` serves the cursor, `info_in_range()` the highlighter. Both take the earliest match across pickers.
- `lua/c3po/picker/init.lua`: the scan loop shared by the css and hex pickers. `lua/c3po/utils/pattern.lua`: the token DSL. `picker/latex.lua`: every xcolor model, with `LatexPicker.only({...})` for the single-model views.
- `handler/lsp.lua` is for picking only. Highlighting LSP colors is `vim.lsp.document_color`'s job.
- `blink.lua` never requires blink.

## Rules

- **The picker contract is one method**: `parse_color(self, s, init?, bufnr?)` returns 1-indexed inclusive columns, RGB floats in [0,1], optional alpha and `hl_def`. On a non-match it must advance `init` and keep scanning, or the rest of the line is abandoned.
- **A picker that matches a name, not a literal, sets `readonly = true`**, so `:C3 pick` can never overwrite `\textcolor{R2D2}` with a hex.
- **`pattern.create()` has no identifier or character-class token.** Anything needing one is a raw vim regex (see the HTML model in `latex.lua`). Use `\C` when names differ only by case, and `\zs`/`\ze` to narrow the reported span.
- **Single-model views go before the broad picker in `pickers`.** List order breaks ties: `latex_rgb_float` before `latex_rgb`, `latex_gray15` before `latex_gray`, `latex` last.
- **Output `name` fields must be unique**: `recognize` looks outputs up by name. Presets whose xcolor models differ only by case carry the scale instead (`latex_hsb360`, `latex_hsb240`), because most filesystems treat `latex_hsb.lua` and `latex_Hsb.lua` as one file.
- **Minimum is Neovim 0.12; CI also runs nightly.** When nightly goes red, check for a removed API first: an error inside an Async runner is swallowed by its `:catch` and looks like a color bug.
- `CITATION.cff` carries a version that release-please does not touch.

## Tests

- `test_rgb` asserts the match is the whole string minus one leading and one trailing space. A case with surrounding text writes its own assertions.
- `feed()` in `test/helper.lua` drives the UI. A sequence that passes through insert mode must arrive in a single `feed()` call.
