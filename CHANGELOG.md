# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `theme/preview.html`, a single demo page that reads only `tokens.css` (relative link). It has a sticky left navigation (Foundations, then Components in the groups Actions, Inputs, Navigation, Feedback, Overlays, Display) and shows the 24 components with their variants, sizes and states side by side. States are forced with `data-demo-state`, and overlays are shown open, in place. A light/dark switch appears when `tokens.css` holds the `[data-theme="dark"]` block, a banner appears when `tokens.css` is missing, and each component links to its spec.
- The theme script copies `preview.html` next to `tokens.css` on every run (same folder as `--out` or `--css`). `examples/default/` and `examples/default-dark/` contain a copy.
- Allo, an optional bundled font (SIL OFL 1.1, in `theme/fonts/allo/`). `--font Allo` (case-insensitive) writes an `@font-face` at the top of `tokens.css` and copies `fonts/allo/` next to it. The default font stays `system-ui`. The font license is documented in the README and `CREDITS.md`.

- A welcome message in `theme/questionnaire.md` (Step 0, "Welcome message"). The agent opens with it, in the user's language: it presents the three levels in plain words, marks which one applies, and announces the number of questions, then asks question 1 in the same message. It no longer announces its level as jargon. The question limit in "Principle" now gives the maximum per level instead of a single figure that was wrong at Level 3.
- `--dark-only`, a dark theme alone: one complete `DESIGN.md` with the dark values, and a `tokens.css` with a single dark `:root` block (`color-scheme: dark`), with no `DESIGN.dark.md` and no `data-theme` attribute. The brand color is anchored on the dark background, and adjusted, with a note, only if the contrast requires it.

### Fixed

- The theme script run alone (Level 2, pasted into a code sandbox) crashed and lost `DESIGN.md`. It now writes the deliverables first, copies `preview.html` and `fonts/allo/` only when they are next to the script, and says so with a `Note:` (repeated at the end). The exit code is unchanged.
- `--font` with a stack such as `"Roboto Mono, ui-monospace, monospace"` was written as one quoted family name. It now accepts a stack separated by commas: families are quoted, generic names stay bare, duplicates are removed, and a consistent fallback is kept.

### Changed

- The welcome message has a version for agents that can't run anything, and level-specific wording moved to its own table so no level is named to the user; ready-made line heights in the density table, and Level 3 answers that never name a level.
- `examples/default/` and `examples/default-dark/` are generated with `--font Allo`.
- The preview page applies the theme font to the whole page.
- The brand color is used as entered, in light and dark mode, very dark (`#2B2B2E`) or pale (`#FDE68A`) alike ("Brand fill" in `docs/conventions.md`). It is the fill of the filled button, the selected checkbox, radio button and switch, and the `count` and `status` badges, through six new tokens: `primary-fill`, `primary-fill-hover`, `primary-fill-pressed`, and `primary-fill-border`, `primary-fill-border-hover`, `primary-fill-border-pressed`. `on-primary` is white on a dark color and a dark step of the brand scale on a pale one, checked at 4.5:1 on each state. `primary` keeps its rule and serves links, outlined and text buttons, the slider, the progress indicator, the tab indicator, the `dot` badge and the focus ring. The selected checkbox, radio button and switch get a border in the `primary` states only when their fill is below 3:1 against the surface. When no content color passes on the brand color, the fill falls back to `primary` and the script says why. `primary` is also the entered color whenever it and its hover and pressed steps reach 4.5:1 on the surface (every surface level in dark mode), at any step, with the states of the fill table: a near black keeps its exact color for links, and a pale yellow keeps it in dark mode without a question. `link-visited` becomes the first of the step between `primary` and its hover, `primary` at half its chroma (not for a gray), and the nearest free step, always distinct and at 4.5:1, so a gray brand gets a visible visited color. The default blue gives the same values as before. Not available at Level 3, which copies precomputed ranges.
- `--dark-brand keep` now keeps the brand color as the fill in dark mode, with the proposed step for the brand elements without a fill, instead of keeping a color that fails; `accept` is unchanged. The exit-2 message says what keeping gives. The script prints `Note:` lines on the brand color (another shade for links, filled and tonal buttons that look alike, the border of the selected controls), which the questionnaire asks the agent to relay.
- The specs of the button, checkbox, radio button, switch and badge, the conventions, the questionnaire, the implementation guide and the preview page use the new tokens. `examples/` are regenerated.
- The questionnaire asks one `status` question instead of three (`danger`, `success`, `warning`): the user keeps the three default status colors or changes some of them, and is asked only about the colors to change. The three roles stay distinct in the derivation and in the script options. The maximum number of questions is now 8 (10 with a dark mode at Levels 1 and 2, 9 at Level 3), and the Level 3 instructions use the `red`, `green` and `amber` ranges by default; without tools, the user picks the brand and status ranges from a named list, and a hex is only matched when it is a step of a range.
- The questionnaire still opens with the welcome message, then asks the theme as question 1 (light only by default, dark only, or both). It replaces the former `dark` question. The maximum is now 9 questions at Levels 1 and 2, 10 when the user picks a dark theme (the dark tint question), with the total updated in the numbering and the summary giving the adjusted brand color (one line for light, one for dark). Level 3 does not ask the theme question (8 questions): only a light theme is possible there, and the welcome message says so; the Level 3 check list includes the outline pair (3:1), and the summary says that no preview page is delivered there.

### Notes

- The page embeds demo CSS, presented as a preview. It is not production code: the kit still provides no component code, which the agent writes from the specs.

## [0.1.0] - 2026-11-09

First public version.

### Added

- 24 component specifications in `components/`: button, chip, tooltip, divider, link, badge, avatar, progress, text-field, search-field, checkbox, radio, switch, slider, segmented-control, tabs, accordion, menu, select, popover, dialog, alert, toast, card.
- Rationale files in `docs/rationale/`, explaining the decisions for human contributors.
- Shared documentation in `docs/`: conventions, glossary, and implementation guide for code generation.
- A theme questionnaire in `theme/questionnaire.md`, with three levels depending on the tools an agent has.
- A theme script, `theme/theme.py` (Python standard library only), that generates `DESIGN.md`, `tokens.css`, and a contrast report from the questionnaire answers. With the optional dark mode it also generates `DESIGN.dark.md` and a `[data-theme="dark"]` block in `tokens.css`. It includes a built-in check, `--selftest`.
- Color palette reference in `theme/palettes.md`, for agents without tools.
- Example themes in `examples/`, generated by the theme script: `examples/default/` (light) and `examples/default-dark/` (light and dark, with `DESIGN.md`, `DESIGN.dark.md`, and a `tokens.css` holding a light block and a `[data-theme="dark"]` block).
- `--version` option of the theme script, which reports version 0.1.0.
