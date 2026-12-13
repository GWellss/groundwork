# Groundwork

A reference kit that lets an AI agent bootstrap a design system without starting from scratch.

Status: version 0.1.0 (see [CHANGELOG.md](CHANGELOG.md)). The kit is usable, but the specs and the format may still change before 1.0.

## What and why

All design systems share invariants: component anatomy, named sizes, states, variants. They differ by a theme: colors, radius, typography, icon style.

This kit captures the invariants as detailed component specifications, and isolates the theme in a single file. An agent asks the user a few questions, fills in the theme, then generates component code from the specs and the theme, in the stack chosen by the user.

## Relation to DESIGN.md

This kit complements [Google's DESIGN.md](https://github.com/google-labs-code/design.md) (alpha format, Apache-2.0). It is an independent project and is not affiliated with or endorsed by Google.

- The theme is a valid DESIGN.md file: YAML tokens (`colors`, `typography`, `rounded`, `spacing`), checked with its lint, contrast included.
- The kit never duplicates DESIGN.md. It never adds non-standard properties to `components`; it only declares standard `backgroundColor` and `textColor` entries so the DESIGN.md lint checks contrast.
- The kit adds what DESIGN.md does not cover: component specs (anatomy, sizes, variant by state matrix, accessibility, behavior), a questionnaire to fill the theme, and implementation conventions for code generation.
- The pinned DESIGN.md CLI version is `@google/design.md` 0.4.0.
- W3C DTCG 2025.10 JSON is only an optional export format.
- Icon style is recorded in a free `## Icons` section of DESIGN.md, not as a token.
- The kit does not use the `css-vars` export (it does not cover `typography`): the theme script generates `tokens.css` itself, with fixed variable names (see `docs/implementation.md`).
- Theme choice: light only (default), dark only, or both. One theme means one complete `DESIGN.md`. With both, the dark values are in a second file, `DESIGN.dark.md`, and in a `[data-theme="dark"]` block of `tokens.css`; the application decides when to apply them (see "Dark mode" in `docs/conventions.md`).
- Theme validation: 0 errors and 0 `contrast-ratio` warnings; `orphaned-tokens` warnings on unused palette steps are tolerated.

## Requirements

- Python 3, standard library only (no package to install), to run the theme script.
- Node.js only for the optional DESIGN.md lint (`npx @google/design.md@0.4.0 lint <file>`).

## Quick start

### With an AI agent

The kit is designed to be used by an agent. Give it the repository: the URL `https://github.com/GWellss/groundwork`, or a cloned folder that the agent can read. Then send it a prompt such as:

```
Read theme/questionnaire.md in this repository and follow it to create the theme of my design system.
Then write the component code from the specs in components/ and docs/implementation.md, for the web.
```

The agent then:

1. Introduces itself and tells you what it can do on your machine, then asks you a few questions (theme: light, dark or both; then name, brand color, corners, density, font, icons), each with a default you can accept.
2. Generates the theme and checks the color contrast.
3. Writes the component code in your stack, reading every value from `tokens.css`.

You get a `DESIGN.md` theme, a `tokens.css` file, a `preview.html` page to look at the theme (see "Preview page" below), `DESIGN.dark.md` if you asked for both themes, and the component code. The steps are detailed in "How an agent uses the kit" below.

What the agent can do depends on its tools. With a terminal it runs the theme script and the lint; with code execution only, it runs the script without the lint; with no tools, it copies precomputed colors from [theme/palettes.md](theme/palettes.md) and you check the contrast yourself; only a light theme is available in that case. See the three levels in [theme/questionnaire.md](theme/questionnaire.md).

### Without an agent

You can generate a theme yourself with the script (Python 3, no package to install):

```
git clone https://github.com/GWellss/groundwork.git
cd groundwork
python3 theme/theme.py --help
```

Then generate your theme in a folder of your own. For example, a violet theme with rounded corners and a dark mode:

```
mkdir -p my-theme
python3 theme/theme.py --name Acme --brand "#7C3AED" --corners rounded --dark --dark-brand accept --out my-theme/DESIGN.md
```

The script does not create the output folder, hence the `mkdir`. It prints the contrast report, and writes `my-theme/DESIGN.md`, `my-theme/tokens.css`, `my-theme/preview.html` (copied only when `preview.html` is next to the script; otherwise the script prints a `Note:` saying so) and, because of `--dark` (both themes), `my-theme/DESIGN.dark.md`. Without `--dark` you get the light theme only; `--dark-only` gives a single `DESIGN.md` with the dark values. `--dark-brand accept` accepts the nearest palette step if your brand color is too dark for a dark background (usual brand colors are); use `keep` to refuse it and have the failing pairs reported. Writing the component code is up to you, from the specs in `components/`.

### Preview page

Each time it runs, the theme script copies `theme/preview.html` next to `tokens.css` (same folder as `--out` or `--css`), when `preview.html` is next to the script; if not, it prints a `Note:` and the page is to be taken from the repository. Open `preview.html` from that folder by double-clicking it, or with a `file://` address: no server is needed. The page reads only `tokens.css` (relative link) and shows your theme at a glance:

- the foundations (colors, typography, spacing, radius, elevation);
- the 24 components with their variants, sizes and states side by side (hover, pressed and focus are forced for display with `data-demo-state`; overlays are shown open, in place);
- a light/dark switch, if `tokens.css` holds the `[data-theme="dark"]` block;
- a link to the spec of each component;
- a banner if `tokens.css` is missing.

The CSS embedded in the page is demo CSS, written only to display the tokens. It is a preview, not production code: the kit still provides no component code, which the agent writes from the specs in `components/`. Examples are in `examples/default/preview.html` and `examples/default-dark/preview.html`.

### Fonts

`--font` sets the interface font. Without it, the theme uses `system-ui`. It accepts one family or a stack separated by commas (for example `"Inter, system-ui"`): families are quoted, generic names stay bare, duplicates are removed, and a consistent fallback is kept.

The kit bundles one font, Allo, as an option (recommended in the questionnaire, not the default). With `--font Allo` (case-insensitive), the script writes an `@font-face` at the top of `tokens.css` and copies `fonts/allo/` (`AlloVariableFriendly.woff2`, weights 100 to 900, and `OFL.txt`) next to `tokens.css`, when they are next to the script (if the script was run alone, it prints a `Note:` and you get them from the repository). Allo covers accented Latin, French included, but not Greek or Cyrillic. For any other font, the script writes only the name: your team must load the font. `DESIGN.md` keeps the font as typed.

The options that apply the questionnaire choices are described in [theme/questionnaire.md](theme/questionnaire.md). To regenerate the examples of this repository, see [CONTRIBUTING.md](CONTRIBUTING.md).

## How an agent uses the kit

1. Ask the user the questionnaire to collect theme choices. The questionnaire first asks the agent to identify its level (terminal, code execution, or no tools), which decides how colors are derived and checked.
2. Write the theme as a DESIGN.md file.
3. Run the DESIGN.md lint and fix any error.
4. Read the component specs and `docs/implementation.md`. Each configuration of a spec has a status (`allowed`, `forbidden`, `avoid`, `out-of-scope`), defined in `docs/conventions.md`; the agent handles it as `docs/implementation.md` states.
5. Generate the component code in the stack chosen by the user, reading every value from `tokens.css`. The theme script writes `tokens.css` next to DESIGN.md in step 2; without the script (Level 3 of the questionnaire), the agent copies it from DESIGN.md. The script's `--css <path>` option chooses another path for `tokens.css` (see `theme/questionnaire.md`). The script also copies `preview.html` next to `tokens.css`; the user can open it to see the theme (demo CSS, not to be reused as component code).

## Structure

```
theme/        questionnaire, theme script (DESIGN.md and tokens.css, plus a copy of the preview page), palettes, preview.html (demo page)
  fonts/allo/     the optional Allo font (woff2) and its OFL.txt license
components/   one spec per component (24): button, chip, tooltip, divider, link, badge, avatar, progress, text-field, search-field, checkbox, radio, switch, slider, segmented-control, tabs, accordion, menu, select, popover, dialog, alert, toast, card
docs/         glossary, conventions, implementation
docs/rationale/  explanations of the decisions, for human contributors; not needed by agents
examples/     example themes, generated with --font Allo
  default/        light theme: DESIGN.md, tokens.css, preview.html, fonts/allo/
  default-dark/   light and dark theme: DESIGN.md, DESIGN.dark.md, tokens.css, preview.html, fonts/allo/
```

Other files at the root: [LICENSE](LICENSE), [CREDITS.md](CREDITS.md), [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), [SECURITY.md](SECURITY.md), [CHANGELOG.md](CHANGELOG.md). Continuous integration is in `.github/`: it runs the script self-test and checks that the examples are up to date (both blocking), and runs the DESIGN.md lint (not blocking).

## What's ready and what's planned

| Ready (0.1.0) | Planned |
|---|---|
| 24 component specs | Other technologies than the web |
| Questionnaire and theme script (DESIGN.md, `tokens.css`, `preview.html`) | Target technologies asked in the questionnaire |
| Light, dark or both themes | Multi-format output (iOS, Android) |
| Example themes, CI | A web interface to set the theme |

## Scope

For now, the kit targets the web only. The theme script produces `tokens.css` (CSS custom properties), and the agent writes component code that reads those variables. The kit never ships production HTML or CSS for the components; the only HTML and CSS it provides is the demo `preview.html` (see "Preview page"), a consultation aid whose CSS is not meant to be reused. Other technologies are not yet supported by the script; opening the kit to them is a planned evolution (see Roadmap).

## Roadmap

Planned, not yet available:

- Multi-format output: the theme script computes the theme once, then writes it in several formats. For example `tokens.css` for the web, a Swift file plus a light/dark `.xcassets` asset catalog for iOS, and Android later.
- Target technologies in the questionnaire: it will ask at the start which technology or technologies are targeted (several choices allowed).
- Component code stays written by the agent from the specs, whatever the target.
- A web interface to set the theme may come later.

## License

MIT, see [LICENSE](LICENSE), except the Allo font in `theme/fonts/allo/` and its copies (`fonts/allo/` next to a generated `tokens.css`), which is under the SIL Open Font License 1.1 (license text in `OFL.txt`). Allo is by Josh Puckett (https://github.com/joshpuckett/allo), derived from Inter. Third-party credits are in [CREDITS.md](CREDITS.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). To report a vulnerability, see [SECURITY.md](SECURITY.md).
