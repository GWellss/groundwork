# Theme questionnaire

This file is for an AI agent. Follow it to produce a valid DESIGN.md theme from the fewest possible answers from the user. Token names come from the Token contract of every component spec in `components/` (24 specs: `button.md`, `chip.md`, `tooltip.md`, `divider.md`, `link.md`, `badge.md`, `avatar.md`, `progress.md`, `text-field.md`, `search-field.md`, `checkbox.md`, `radio.md`, `switch.md`, `slider.md`, `segmented-control.md`, `tabs.md`, `accordion.md`, `menu.md`, `select.md`, `popover.md`, `dialog.md`, `alert.md`, `toast.md`, `card.md`); conventions come from `docs/conventions.md`. Both take precedence over this file if they differ. The contrast rule is defined once, in the "State colors" and "Contrast pairs" sections of `docs/conventions.md`; this file applies it and does not restate it.

## Step 0: identify your level

Before asking anything, find out which tools you have. Pick the highest level that applies. The level decides how you derive colors and how you validate the result; the questions stay the same, except that Level 3 replaces the color questions and does not ask `theme` or `dark-tint` (only a light theme is possible there).

| Level | Name | You can | Derivation | Validation |
|---|---|---|---|---|
| 1 | terminal | Run commands | Script `theme/theme.py` | Script contrast report, then the lint `npx @google/design.md@0.4.0 lint` |
| 2 | code execution | Run Python in a sandbox, without a terminal (for example Claude.ai, ChatGPT) | Script `theme/theme.py`, pasted into the sandbox | Script contrast report only (no lint CLI) |
| 3 | no tools | Converse only | Copy from `theme/palettes.md`; never compute | Online contrast checker, run by the user |

### Level 1: terminal

- You do: ask the questions, run `python3 theme/theme.py` with one option per answer (for example `python3 theme/theme.py --name Acme --brand "#7C3AED" --corners pill --out DESIGN.md`; run it with `--help` to list the options), read the contrast report, run the lint, and fix what they report. The script also writes `tokens.css` next to DESIGN.md; `--css <path>` chooses another path.
- You delegate: the color math and the contrast checks, to the script. Do not compute colors by hand.
- Theme (answer to `theme`): light only, no option; both, `--dark`; dark only, `--dark-only`. If the answer includes a dark theme (both or dark only), also add `--dark-tint slightly-tinted|neutral` (answer to `dark-tint`); with `--dark`, add `--dark-out <path>` to choose the path of `DESIGN.dark.md`. Follow "Dark mode" below for `--dark-brand`.
- Script exit codes: `0` all pairs pass; `1` at least one pair fails; `2` a color is unusable and the script proposes an alternative (follow "When a color cannot reach AA"; in dark mode, follow "Dark mode").
- Done when: exit code `0`, and the lint reports 0 errors and 0 `contrast-ratio` warnings (see the Output procedure).

### Level 2: code execution

- You do: ask the questions, paste the content of `theme/theme.py` into the sandbox, call its `main([...])` function with the same options as Level 1, read the contrast report, and give the resulting DESIGN.md and `tokens.css` to the user.
- You delegate: the color math and the contrast checks, to the script. The lint CLI is not available, so the script report is the validation.
- Same exit codes and same theme and dark mode options as Level 1 (with `--dark`, `DESIGN.dark.md` is given to the user as a second file).
- When the script is pasted alone, it cannot copy `preview.html` and `fonts/allo/`: it prints a `Note:` (and repeats it at the end) saying so. Relay it to the user in plain words: the demo page and the Allo font files are not delivered, and they can get them from the Groundwork repository (https://github.com/GWellss/groundwork). If Allo was chosen, tell them that without `fonts/allo/` next to `tokens.css`, the browser shows the fallback font (system-ui).
- Done when: exit code `0` and the report shows every pair passing. Tell the user that the lint was not run, and that they can run it later with a terminal.

### Level 3: no tools

- Never compute a color, a contrast ratio, or a scale yourself, even approximately. Every color value comes from `theme/palettes.md`.
- You do: ask the questions. Replace the `brand` question with the wording of "Wording by level", which offers a list of the color ranges of `theme/palettes.md`. For the `status` question, the defaults are the ranges `red` (danger), `green` (success) and `amber` (warning); the user keeps them or, for each color to change, chooses a range from the list (see "Wording by level"). Ask it with the `status` rows of "Wording by level" (no hex codes in the question: those of the Questions table are the values computed by the script). For the `neutral` question, map the answer to a range of `theme/palettes.md`: neutral → `gray`, warm → `warm-gray`, cool → `cool-gray`. Do not offer the "tinted with the brand color" option at this level, because no precomputed range exists for it (see "Wording by level"); if the user asks for a tinted gray anyway, say the matching row of "Wording by level". Take density, corners, and typography from the default tables below. Copy the precomputed steps (`default`, `hover`, `pressed`, and the other steps of the range) into the DESIGN.md. The brand fill of `docs/conventions.md` ("Brand fill") does not apply at this level, because the precomputed ranges do not hold the exact brand color: `primary-fill`, `primary-fill-hover` and `primary-fill-pressed` copy the `default`, `hover` and `pressed` rows, `on-primary` is white, and `primary-fill-border`, `primary-fill-border-hover` and `primary-fill-border-pressed` are `{colors.primary-fill}`, `{colors.primary-fill-hover}` and `{colors.primary-fill-pressed}`. Say the matching row of "Wording by level" (`brand` after the answer). For the neutral-derived colors, use the range chosen for `neutral` (`gray`, `warm-gray`, or `cool-gray`): `on-surface` is the `on-container` row of that range (step `700`, searched against steps `50`, `100`, `200`, which are `surface`, `neutral-subtle-hover`, and `neutral-subtle-pressed`); `neutral-subtle-hover` is step `100`, `neutral-subtle-pressed` is step `200`, `inverse-surface` is step `900`, and `on-inverse-surface` is white. Name the copied scale `neutral` in the DESIGN.md. If a value needed here is missing from `theme/palettes.md`, say so to the user instead of computing it.
- Elevation: copy the default table of "Elevation" below; it needs no computation.
- Theme: never ask `theme` or `dark-tint`. Only a light theme is possible at this level, and the welcome message says so (see "Welcome message"). Deliver the light `DESIGN.md`. If the user asks for a dark theme anyway, say the matching row of "Wording by level", and do not write any dark file: no dark surface or dark step can be copied without a script.
- `tokens.css`: no script writes it at this level. If code is to be generated, write it by copying the values of the DESIGN.md under the variable names of `docs/implementation.md`, semantic colors resolved to the hex of their step, and the font family followed by the fallback stack of "Typography" below. Copy only; never compute.
- You delegate: the final check, to the user, with an online contrast checker such as WebAIM Contrast Checker (https://webaim.org/resources/contrastchecker/). List the key pairs to check, each with its two hex values: every entry of the `## Components` section of `theme/palettes.md` (each lists its background and text tokens: resolve both to their hex in the DESIGN.md you wrote), at least the `primary` on `surface` pair, and the `outline` on `surface` pair, which needs 3:1 instead of 4.5:1 because it is a border, not text. Neutral-derived values (`on-surface`, `on-surface-muted`, `neutral-subtle-hover`, `neutral-subtle-pressed`, `inverse-surface`) come from the range chosen for `neutral`, as described in "Semantic color tokens".
- Done when: the DESIGN.md is delivered, the list of pairs to check is given, and you have said that the contrast was copied from precomputed values and not verified in this conversation.

### Welcome message

Once you know your level and before the first question, send the user a welcome message. Put it in the same message as question 1, so the user does not wait for a second turn.

Use the template below. Rules:

- Put `← that's me` on the line of your own level, and on that line only.
- Never announce your level as jargon: no "Level 1 path", no bare number, no word "lint". The three descriptions in the template are the only way the levels are named to the user.
- Language: this kit is written in English, but write the message in the language of the user, as a faithful translation with the same structure and the same meaning. Never force English on the user.
- Do not write the question count in the message from memory. Count the questions you will really ask from the `## Questions` section, for your level, minus those the user has already answered or that can be deduced. At Levels 1 and 2, `<N>` is that count, `theme` included but not `dark-tint`, and `<N + 1>` adds `dark-tint`, which is asked only if the user chooses a dark theme; the message is read before the user answers `theme`, so it gives the range. Level 3 differs: it replaces the color questions and asks neither `theme` nor `dark-tint`. At Level 3, use the Level 3 template below: `<N>` alone, without a range, and 8 questions.

Template:

```
Welcome to Groundwork! I'll help you create the theme of your design system:
colors, corners, density, font and icons. The first question is about the
theme: light, dark, or both.

How I'll work depends on what I can do on this computer:

  1. I can run commands          ← that's me
     The kit's script computes your colors and checks that every text
     stays readable on its background. Nothing to check on your side.

  2. I can run code, but not commands
     Same script, but without the extra check of the official format.
     Your theme will still be readable.

  3. I can't run anything
     I copy colors computed in advance by the kit. You'll need to check
     the readability yourself; I'll tell you how.

Next: <N> short questions (<N + 1> if you choose a dark theme). Each one has
a default: reply "ok" to accept it, or "use defaults for the rest" at any
time to skip ahead.

Question 1 of <N>: which theme do you want for your interface: light only,
dark only, or both? (default: light only)
```

The template shows the Level 1 version. At Level 2, move `← that's me` to your own line. At Level 3, send this version instead:

```
Welcome to Groundwork! I'll help you create the theme of your design system:
colors, corners, density, font and icons.

How I'll work depends on what I can do on this computer:

  1. I can run commands
     The kit's script computes your colors and checks that every text
     stays readable on its background. Nothing to check on your side.

  2. I can run code, but not commands
     Same script, but without the extra check of the official format.
     Your theme will still be readable.

  3. I can't run anything          ← that's me
     I copy colors computed in advance by the kit. You'll need to check
     the readability yourself; I'll tell you how.

With me, only a light theme is available. For a dark theme, use an
assistant that can run code or commands (options 1 or 2).

Next: <N> short questions. Each one has a default: reply "ok" to accept
it, or "use defaults for the rest" at any time to skip ahead.

Question 1 of <N>: what is the name of your design system? (default: the
product name if known, otherwise "Design System")
```

## Principle

- Ask one question at a time, in the order of the list below. `theme` is the first one at Levels 1 and 2; Level 3 does not ask it, so `name` comes first there.
- Every question comes with a default value. Show it, and let the user accept it with a single word ("ok", "default").
- Skip a question when the user already answered it, or when the answer can be deduced (for example a brand color given in the first message).
- If the user says "use defaults for the rest", stop asking and apply the remaining defaults.
- Never ask about anything that the derivation rules below settle. Ask 9 questions at most at Levels 1 and 2 (10 with a dark theme: `dark-tint` is asked only if `theme` is dark only or both), and 8 at Level 3 (`theme` and `dark-tint` are never asked there). If the user answers `status` by changing some colors, ask only about the colors to change: this follow-up belongs to the `status` question and does not count as another one. These are maximums: the number announced to the user is counted as described in "Welcome message".
- Numbering at Levels 1 and 2: the first question reads "Question 1 of <N>". As soon as the answer to `theme` includes a dark theme (dark only or both), number the following questions "of <N + 1>" (`dark-tint` is added at the end), so the number never exceeds the total. With light only, the total stays <N>. Level 3 is not concerned: it asks no `theme`.
- Do not mention token names to the user. Speak in design terms (color, corners, density).

## Questions

| Id | Question to ask |
|---|---|
| `theme` | Which theme do you want for your interface: light only, dark only, or both? (default: light only) |
| `name` | What is the name of your design system? (default: the product name if known, otherwise "Design System") |
| `brand` | What is your main brand color? Give a hex code or a color name. (default: `#2563EB`, a blue) |
| `status` | The kit uses a red (`#DC2626`) for destructive actions and errors such as delete, a green (`#15803D`) for success such as a completed or paid status, and an amber-orange (`#B45309`) for warnings such as a status that needs attention soon. Keep these three, or change some? (default: keep all three) |
| `neutral` | Which tint should grays and backgrounds have: neutral, warm, cool, or tinted with your brand color? (default: neutral) |
| `font` | Which font should the interface use? Allo is recommended: it is bundled with the kit (open license, nothing to load by hand), but it covers Latin scripts only, so choose another font if your product needs other writing systems. Any other font must be loaded by your team. You can also give a stack separated by commas. (default: the system UI font) |
| `corners` | How rounded should corners be: sharp, soft, rounded, or pill? (default: soft) |
| `density` | How dense should controls be: compact, default, or comfortable? (default: default) |
| `icons` | Which icon style and library? For example outlined, filled, or rounded, from Material Symbols or Lucide. (default: outlined, Material Symbols) |
| `dark-tint` | Only if `theme` is dark only or both: should dark backgrounds be slightly tinted with your theme color, or neutral gray? (default: slightly tinted) |

### Wording by level

These rows replace the text of the Questions table at the levels named.
Say only the wording column: never name a level to the user.

| Question | When | Say instead |
|---|---|---|
| `neutral` | Level 3 | Which tint should grays and backgrounds have: neutral, warm or cool? (default: neutral) |
| `font` | Levels 2 and 3 | The question of the table, then add: "If you choose Allo, I can't deliver its font files with your theme: you'll get them from the Groundwork repository. Without them, your interface uses the system font." |
| `brand` | Level 3 | Which of the kit's color ranges is closest to your brand?<br>(then the list: one line per color range, "- <range> (<hex>)")<br>(default: blue) |
| `brand` or `status`, a hex is given and it is a step of a range | Level 3 | Your color <hex> is a shade of the <range> range: the match is exact. |
| `brand` or `status`, a hex is given and it is in no range | Level 3 | I can't match a code exactly without running code: pick, from the list above, the range that looks closest to your color. |
| `status` | Level 3 | The kit uses a red for destructive actions and errors such as delete, a green for success such as a completed or paid status, and an amber-orange for warnings such as a status that needs attention soon. Their exact shades come from the kit's color ranges. Keep these three, or change some? (default: keep all three) |
| `status`, a color to change | Level 3 | Which range should replace the <red / green / amber-orange>?<br>(then the same list) |
| `brand` (after the answer) | Level 3 | Buttons will use the main shade of the <range> range, <hex>. Your exact color is used as is only by an assistant that can run code or commands. |
| `neutral`, if a tinted gray is asked anyway | Level 3 | A gray tinted with your brand color needs an assistant that can run code or commands: with me, no precomputed range exists for it. I can offer neutral, warm or cool. |
| Dark theme asked anyway | Level 3 | A dark theme needs an assistant that can run code or commands: I can't copy one without a script. I'll deliver the light theme. |

The list: the 11 color ranges of `theme/palettes.md` (not the three grays), in the order of the file, each with the hex of its first `default` row. It is the same list for `brand` and for each `status` color to change. Illustrative rendering (take the values from the file):

```
- red (#DC2626)
- orange (#B94200)
- amber (#A45800)
- yellow (#946400)
- green (#008539)
- teal (#008076)
- cyan (#007B98)
- blue (#2563EB)
- indigo (#4F46E5)
- violet (#7C3AED)
- pink (#C80268)
```

Checking whether a hex the user gave is a step of a range is a search in `theme/palettes.md`, not a calculation. In the `brand` (after the answer) row, say the second sentence only if the user gave a hex that is not a step of the range.

| Id | Default | Feeds |
|---|---|---|
| `theme` | light only | which theme files exist: light only, one `DESIGN.md` (light values); dark only, one `DESIGN.md` (dark values, `--dark-only`); both, `DESIGN.md` (light), `DESIGN.dark.md` and the dark block of `tokens.css` (`--dark`) |
| `name` | product name, else "Design System" | DESIGN.md `name`, Overview section |
| `brand` | `#2563EB` | primary scale and every `primary-*` and `on-primary*` color (the brand color as entered is `primary-fill`); `focus-ring` |
| `status` | keep all three: `danger` `#DC2626`, `success` `#15803D`, `warning` `#B45309` | three roles, kept distinct (the script options are `--danger`, `--success`, `--warning`):<br>`danger`: danger scale; `danger`, `on-danger`, `danger-hover`, `danger-pressed`<br>`success`: success scale; `success`, `on-success`<br>`warning`: warning scale; `warning`, `on-warning` |
| `neutral` | neutral | neutral scale; `surface`, `on-surface`, `neutral-subtle-hover`, `neutral-subtle-pressed`, `inverse-surface`, `outline`, `on-surface-muted`, `disabled-container`, `on-disabled` |
| `font` | system UI font | `fontFamily` of the typography tokens |
| `corners` | soft | `rounded.control`, `rounded.overlay` (`rounded.avatar` is constant, see "Rounded") |
| `density` | default | `spacing` sizes (control, icon, gaps, paddings, `tooltip-max-width`, `dialog-max-width`), `fontSize` of the typography tokens |
| `icons` | outlined, Material Symbols | `## Icons` section (no token) |
| `dark-tint` | slightly tinted | (only with a dark theme) the dark surfaces (`surface` and `surface-level-1` to `surface-level-5`) |

## Derivation rules

Everything below is deduced. Do not ask the user about it.

### Palette scales

Build five primitive scales in `colors`: one for `brand`, one for each of `danger`, `success` and `warning`, one for the neutral tint. Each has 10 steps named `<name>-50`, `-100`, `-200`, `-300`, `-400`, `-500`, `-600`, `-700`, `-800`, `-900`, from lightest to darkest.

- Name a scale after the common English color name of its hue (blue, red, green, orange). If the brand color shares its name with the danger, success or warning color, call the brand scale `brand`. Danger, success and warning must have different names: otherwise ask for another color. Call the neutral scale `neutral`.
- Method: convert the base color to the OKLCH model (perceptual lightness, chroma, hue). Keep the hue constant across the scale. Set the lightness of each step to a fixed target, then set its chroma to a share of the base chroma, then reduce the chroma if needed until the color fits the sRGB gamut. Output hex values.
- Replace the step whose lightness is closest to the base color with the exact base color, so the brand color appears unchanged in the scale.
- For the neutral scale, use the same lightness targets, but chroma is fixed by the answer to `neutral`, and the hue follows it.

| Step | Target lightness | Share of base chroma |
|---|---|---|
| 50 | 0.97 | 15% |
| 100 | 0.93 | 30% |
| 200 | 0.87 | 50% |
| 300 | 0.79 | 75% |
| 400 | 0.70 | 90% |
| 500 | 0.62 | 100% |
| 600 | 0.54 | 100% |
| 700 | 0.46 | 100% |
| 800 | 0.38 | 90% |
| 900 | 0.30 | 75% |

For the neutral scale, set `neutral-50` to lightness 0.99, so that the surface is nearly white.

| Answer to `neutral` | Chroma | Hue |
|---|---|---|
| neutral | 0 | none |
| warm | 0.010 | 70 |
| cool | 0.010 | 250 |
| tinted | 0.010 | hue of the brand color |

### Content colors

`on-danger` and `on-inverse-surface` are white (`#FFFFFF`). `on-primary` is white or a step of the brand scale, by "Brand fill" in `docs/conventions.md` (see State colors below). The other three content colors depend on the light backgrounds they serve:

- `on-primary-container`: content of the `tonal` variant and of the `selected` chip, on the backgrounds `primary-container`, `primary-container-hover`, and `primary-container-pressed` (brand steps `50`, `100`, `200`).
- `on-primary-subtle`: content of the `outlined` and `text` variants on hover and pressed, on the backgrounds `primary-subtle-hover` and `primary-subtle-pressed` (brand steps `50` and `100`).
- `on-surface`: content of the `default` chip, of the chip remove button, of the avatar, and of the neutral badge, on the backgrounds `surface`, `neutral-subtle-hover`, and `neutral-subtle-pressed` (neutral steps `50`, `100`, `200`: the "Surface scale" sequence of `docs/conventions.md`).

For each of them, apply the content step search of `docs/conventions.md`: test steps `700`, `800`, then `900` of the scale of its backgrounds (brand scale for the first two, neutral scale for `on-surface`), and keep the first one that reaches 4.5:1 against every background it serves. Never change a background to make a content color pass. If no step passes for `on-surface`, report the pair to the user instead of forcing it.

`on-danger-container`, `on-success-container` and `on-warning-container` follow the same search as `on-primary-container`, on the scale of their own role: steps `700`, `800`, then `900` of the scale, first one reaching 4.5:1 on the steps `50`, `100` and `200` of that scale (the three tonal fills of the alert). At Level 3, copy the `on-container` row of the chosen range.

Two more colors come from the neutral scale and follow their own rule:

- `on-surface-muted`: placeholder, helper text, counter, affixes, and icons of the text field, and the helper text of the choice controls and the slider, on `surface` only, never on a grayed fill (`neutral-100` and beyond). It is the first step of `600`, then `700`, reaching 4.5:1 against `surface`, and it must differ from `on-surface` (if `600` fails and `700` equals `on-surface`, report it to the user; the script stops with an explicit error). At Level 3, copy the `on-surface-muted` row of the "Light mode" block of the chosen gray in `theme/palettes.md`.
- `outline`: the field border (and the chip border, the unselected border and off thumb of the checkbox, radio button, and switch, the slider track, and the border and dividers of the segmented control and the accordion). It is the first step of `500`, then `600`, reaching 3:1 (not 4.5:1: WCAG 1.4.11, non-text) against `surface`. The DESIGN.md lint cannot check this pair; the script does (`outline` row of its report). At Level 3, copy the `outline` row of the "Light mode" block of the chosen gray in `theme/palettes.md`.

### State colors

Apply the State colors rule of `docs/conventions.md` to the brand, danger, success and warning scales separately: `default` is searched from `600` to `900` against the `on-*` color and against `surface`; `hover` is `default` plus 2 steps; `pressed` is `default` plus 4 steps, stopping at `900`. Compute contrast with the WCAG 2.x relative luminance formula. For the brand this gives `primary`, the accent of the elements without a fill under their content, with one priority: the brand color as entered is `primary` itself whenever it and its hover and pressed steps reach 4.5:1 on `surface` (states from the table of "Brand fill"; a near black keeps its exact color for links, its hover and pressed then move toward the lighter steps).

Then apply "Brand fill" of `docs/conventions.md`: the brand color as entered is the fill of the filled button, the selected checkbox, radio button and switch, and the `count` and `status` badges (`primary-fill`, `-hover`, `-pressed`), with `on-primary` on it, white for a color dark enough and a dark step of the brand scale for a pale one. When no content passes on the brand color and its states, the fill falls back to the `primary` steps with white content. The selected checkbox, radio button and switch get a border in the `primary` states when the fill is below 3:1 against the surface.

### Semantic color tokens

Write the colors of the token contracts of the button, the chip (new colors), and the tooltip (new colors) as references (divider, avatar, progress, and search field add no color; the badge adds the `success` and `warning` colors; the alert adds the tonal containers of `danger`, `success` and `warning`; the link adds only `link-visited`; the text field adds only `on-surface-muted`; the checkbox, radio, switch, slider, segmented control, tabs, accordion, menu, select, popover, dialog, toast, and card add no color) to scale steps. `<brand>`, `<danger>`, `<success>` and `<warning>` are the scale names; `d` is the `default` step of the corresponding scale; `c` is the step found by the content step search above; `n` is the step found by the same search on the neutral scale for `on-surface`.

| Token | Value |
|---|---|
| `surface` | `{colors.neutral-50}` |
| `primary` | `{colors.<brand>-d}`; `d` is the step of the brand color as entered when its three states pass on `surface` |
| `on-primary` | `#FFFFFF`, or the step found by "Brand fill" (`docs/conventions.md`) for a pale brand color |
| `primary-hover` | brand scale, `default` + 2 steps; the brand color kept as is follows the table of "Brand fill" (`700`: `800`; `800`: `700`; `900`: `800`) |
| `primary-pressed` | brand scale, `default` + 4 steps; same table for the brand color kept as is (`700`: `900`; `800`: `600`; `900`: `700`) |
| `primary-fill` | `{colors.<brand>-b}`, where `b` is the step of the brand color as entered; `{colors.<brand>-d}` if "Brand fill" falls back |
| `primary-fill-hover` | brand scale, hover step of "Brand fill" |
| `primary-fill-pressed` | brand scale, pressed step of "Brand fill" |
| `primary-fill-border` | `{colors.primary-fill}`, or `{colors.primary}` when a fill state is below 3:1 on `surface` |
| `primary-fill-border-hover` | `{colors.primary-fill-hover}`, or `{colors.primary-hover}` in the same case |
| `primary-fill-border-pressed` | `{colors.primary-fill-pressed}`, or `{colors.primary-pressed}` in the same case |
| `primary-container` | `{colors.<brand>-50}` |
| `on-primary-container` | `{colors.<brand>-c}`, searched against `50`, `100`, `200` |
| `primary-container-hover` | `{colors.<brand>-100}` |
| `primary-container-pressed` | `{colors.<brand>-200}` |
| `primary-subtle-hover` | `{colors.<brand>-50}` |
| `primary-subtle-pressed` | `{colors.<brand>-100}` |
| `on-primary-subtle` | `{colors.<brand>-c}`, searched against `50`, `100` |
| `danger` | `{colors.<danger>-d}` |
| `on-danger` | `#FFFFFF` |
| `danger-hover` | danger scale, `default` + 2 steps |
| `danger-pressed` | danger scale, `default` + 4 steps |
| `success` | `{colors.<success>-d}` |
| `on-success` | `#FFFFFF` |
| `warning` | `{colors.<warning>-d}` |
| `on-warning` | `#FFFFFF` |
| `outline` | `{colors.neutral-500}`, or `{colors.neutral-600}` if `500` is below 3:1 on `surface` |
| `on-surface-muted` | `{colors.neutral-m}`: step `600`, or `700` if `600` is below 4.5:1 on `surface` |
| `disabled-container` | `{colors.neutral-100}` |
| `on-disabled` | `{colors.neutral-500}` |
| `focus-ring` | same step as `primary` |
| `on-surface` | `{colors.neutral-n}`, searched against `surface`, `neutral-100`, `neutral-200` |
| `neutral-subtle-hover` | `{colors.neutral-100}` |
| `neutral-subtle-pressed` | `{colors.neutral-200}` |
| `inverse-surface` | `{colors.neutral-900}` |
| `on-inverse-surface` | `#FFFFFF` |
| `danger-container` | `{colors.<danger>-50}` |
| `danger-container-hover` | `{colors.<danger>-100}` |
| `danger-container-pressed` | `{colors.<danger>-200}` |
| `on-danger-container` | `{colors.<danger>-c}`, searched against `50`, `100`, `200` |
| `success-container` | `{colors.<success>-50}` |
| `success-container-hover` | `{colors.<success>-100}` |
| `success-container-pressed` | `{colors.<success>-200}` |
| `on-success-container` | `{colors.<success>-c}`, searched against `50`, `100`, `200` |
| `warning-container` | `{colors.<warning>-50}` |
| `warning-container-hover` | `{colors.<warning>-100}` |
| `warning-container-pressed` | `{colors.<warning>-200}` |
| `on-warning-container` | `{colors.<warning>-c}`, searched against `50`, `100`, `200` |
| `link-visited` | the first that reaches 4.5:1 on `surface` and differs from `primary`, `primary-hover` and `primary-pressed`: the brand step between `default` and `hover` (`d` at `600`: `700`); `primary` with half of its chroma, unless the brand is a gray; the nearest brand step that is not a state (rule in "State colors" of `docs/conventions.md`) |

If a pair fails, never make two states identical, never move a background back to an earlier step, and never lower the 4.5:1 threshold (see "Contrast pairs" in `docs/conventions.md`). Only the content step can change, within its search. If no step passes, report the pair to the user instead of forcing it, following "When a color cannot reach AA".

### Typography

Write the tokens `label-sm`, `label-md`, `label-lg`, `label-xl`. Each carries `fontFamily` (the answer to `font`; for the system UI font, use `system-ui`), `fontSize`, `fontWeight` 500, `lineHeight`, and `letterSpacing` 0px. Line height is 1.25 times the font size, a half rounded up, written in px (the table gives both values). Font size follows density.

Fallback stack: in `tokens.css`, the font family is followed by generic fallbacks, `system-ui` then `sans-serif` (a generic family is not repeated). DESIGN.md keeps the entered font as typed.

Font choice, to tell the user when asking `font`:

- No preference: use the system UI font (`system-ui`), the default.
- Allo (`--font Allo`, case-insensitive): recommended. The script writes an `@font-face` at the top of `tokens.css` and copies `fonts/allo/` (the font file and its `OFL.txt` license) next to `tokens.css`. Allo covers accented Latin (French included), not Greek or Cyrillic; if the product needs other writing systems, choose another font.
- Any other font: the script writes only the name, with no `@font-face`. The project must load the font, otherwise the fallback is shown. Tell the user so.
- A stack separated by commas (for example `Inter, system-ui`) is accepted: families are quoted, generic names stay bare, duplicates are removed, and a consistent fallback is kept (a monospace stack keeps a monospace fallback).

| Density | label-sm | label-md | label-lg | label-xl |
|---|---|---|---|---|
| compact | 12px / 15px | 13px / 16px | 14px / 18px | 16px / 20px |
| default | 12px / 15px | 14px / 18px | 16px / 20px | 18px / 23px |
| comfortable | 13px / 16px | 15px / 19px | 17px / 21px | 20px / 25px |

Each cell is font size / line height.

### Rounded

Write `rounded.control`, `rounded.overlay`, and `rounded.avatar`. The overlay radius is moderate in every corner style, so that a multi-line overlay (the tooltip, the menu, the select list, the popover, the dialog, the alert, the toast, the card) never turns into a stadium shape. `rounded.avatar` is `9999px` (a circle) in every corner style and is not asked: the user edits it after generation to change the avatar shape.

| Answer to `corners` | `rounded.control` | `rounded.overlay` |
|---|---|---|
| sharp | 0px | 0px |
| soft | 4px | 4px |
| rounded | 8px | 8px |
| pill | 9999px | 8px |

### Spacing

The spacing tokens come from the density table and the constant table. Values are in px: this file is the defaults file of the theme, not a component spec. The three constant tokens do not depend on density.

| Token | compact | default | comfortable |
|---|---|---|---|
| `control-xs` | 24px | 28px | 32px |
| `control-sm` | 28px | 32px | 40px |
| `control-md` | 32px | 40px | 48px |
| `control-lg` | 40px | 48px | 56px |
| `control-xl` | 48px | 56px | 64px |
| `icon-sm` | 14px | 16px | 20px |
| `icon-md` | 16px | 20px | 24px |
| `icon-lg` | 20px | 24px | 28px |
| `icon-xl` | 24px | 28px | 32px |
| `xs` | 2px | 4px | 6px |
| `sm` | 6px | 8px | 10px |
| `md` | 8px | 12px | 16px |
| `lg` | 12px | 16px | 20px |
| `xl` | 16px | 20px | 24px |
| `2xl` | 20px | 24px | 32px |
| `tooltip-max-width` | 200px | 240px | 280px |
| `menu-min-width` | 128px | 160px | 192px |
| `floating-max-width` | 280px | 320px | 360px |
| `dialog-max-width` | 400px | 480px | 560px |

| Constant token | Value |
|---|---|
| `border-width` | 1px |
| `focus-ring-width` | 2px |
| `focus-ring-offset` | 2px |

### Components entries

Write every `components` entry listed in the Token contract of each component spec, with only `backgroundColor` and `textColor`. Never add another property (a shadow property included), and never declare a disabled pair. At Level 3, copy the background and text tokens of each entry from the `## Components` section of `theme/palettes.md`. Entries by spec:

| Spec | Entries |
|---|---|
| `components/button.md` | `button-filled` through `button-focus-ring` |
| `components/chip.md` | `chip-default` through `chip-focus-ring` |
| `components/tooltip.md` | `tooltip-plain` |
| `components/divider.md` | none |
| `components/link.md` | `link` through `link-focus-ring` |
| `components/badge.md` | `badge-primary`, `badge-danger`, `badge-success`, `badge-warning`, `badge-neutral` |
| `components/avatar.md` | `avatar-default` |
| `components/progress.md` | `progress-primary`, `progress-danger` |
| `components/text-field.md` | `text-field`, `text-field-muted`, `text-field-error`, `text-field-read-only`, `text-field-focus-ring` |
| `components/search-field.md` | `search-field-clear`, `search-field-clear-hover`, `search-field-clear-pressed` |
| `components/checkbox.md` | `checkbox`, `checkbox-muted`, `checkbox-error`, `checkbox-focus-ring`, `checkbox-selected`, `checkbox-selected-hover`, `checkbox-selected-pressed` (the first four also serve radio, switch, and slider) |
| `components/radio.md` | `radio-selected`, `radio-selected-hover`, `radio-selected-pressed` |
| `components/switch.md` | `switch-on`, `switch-on-hover`, `switch-on-pressed` |
| `components/slider.md` | `slider`, `slider-hover`, `slider-pressed` |
| `components/segmented-control.md` | none (reuses the `chip-default*`, `chip-selected*`, and `chip-focus-ring` entries) |
| `components/tabs.md` | `tab`, `tab-hover`, `tab-pressed`, `tab-selected`, `tab-selected-hover`, `tab-selected-pressed`, `tab-focus-ring` |
| `components/accordion.md` | `accordion`, `accordion-hover`, `accordion-pressed`, `accordion-focus-ring` |
| `components/menu.md` | `menu-item`, `menu-item-hover`, `menu-item-pressed`, `menu-item-danger`, `menu-item-danger-hover`, `menu-item-danger-pressed`, `menu-muted`, `menu-focus-ring` |
| `components/select.md` | none (reuses `text-field*` and `menu-item*`) |
| `components/popover.md` | `popover` |
| `components/dialog.md` | `dialog` |
| `components/alert.md` | `alert-success`, `alert-success-hover`, `alert-success-pressed`, `alert-warning`, `alert-warning-hover`, `alert-warning-pressed`, `alert-danger`, `alert-danger-hover`, `alert-danger-pressed` (the information severity reuses `button-tonal*`) |
| `components/toast.md` | `toast`, `toast-success`, `toast-danger` |
| `components/card.md` | `card`, `card-hover`, `card-pressed`, `card-focus-ring` |

### Elevation

No question is asked about elevation. The six levels are generated with the default values below. The user may edit them after generation; each level must stay visually higher than the previous one. The values are two layers (a key shadow and an ambient shadow), black at low opacity, inspired by the Material 3 elevation shadows.

| Level | Role | Shadow |
|---|---|---|
| `level-0` | At rest, flat on the surface | `none` |
| `level-1` | At rest, slightly raised | `0 1px 2px rgba(0, 0, 0, 0.30), 0 1px 3px 1px rgba(0, 0, 0, 0.15)` |
| `level-2` | At rest, overlay tied to a trigger | `0 1px 2px rgba(0, 0, 0, 0.30), 0 2px 6px 2px rgba(0, 0, 0, 0.15)` |
| `level-3` | At rest, floating above scrolling content | `0 1px 3px rgba(0, 0, 0, 0.30), 0 4px 8px 3px rgba(0, 0, 0, 0.15)` |
| `level-4` | Interaction only, one step above a resting level | `0 2px 3px rgba(0, 0, 0, 0.30), 0 6px 10px 4px rgba(0, 0, 0, 0.15)` |
| `level-5` | Interaction only, highest | `0 4px 4px rgba(0, 0, 0, 0.30), 0 8px 12px 6px rgba(0, 0, 0, 0.15)` |

Elevation is never a YAML key and never a `components` property (see "Elevation" in `docs/conventions.md`).

### Icons

Write a `## Icons` section stating the icon style and the icon library from the answer to `icons`. Do not create an `icons` key in the YAML.

### Dark mode

Applies only if the user answered `both` or `dark only` to `theme`; with `light only`, nothing changes and no dark file exists. The rules are in the "Dark mode" section of `docs/conventions.md`, which takes precedence; this section only tells you how to run the option.

- Surfaces: `slightly-tinted` (default) gives dark backgrounds with a weak, constant tint of the theme color; `neutral` gives pure gray. Do not describe the levels in numbers to the user: say "backgrounds get a little lighter at each elevation level".
- Dark only (`--dark-only`): the brand color entered is the one the user sees on a dark background. Do not ask the `--dark-brand` question by default: the script adjusts the brand color automatically, only if the contrast requires it, and prints a `Note:` line, which you relay in plain words with both hex codes. The `--dark-brand accept|keep` option stays available if the user asks for it.
- Both (`--dark`), brand color: never change it without the user's agreement. In order:
  1. When it happens: the script reports that the brand color does not pass in dark mode (exit code `2`, with a proposed palette step). No file is written yet.
  2. Tell the user, in plain words, that this is a normal, expected case and not a failure of their choice: no usual brand color, not even the common blues, passes as is as a text color on a dark background, because it is too dark for it.
  3. Show the proposal with both hex codes and offer two choices, worded with what the script says keeping gives:
     - accept the proposed shade everywhere (`--dark-brand accept`): buttons, checkboxes, links and every other brand element use it in dark mode;
     - keep their color (`--dark-brand keep`): when the script says it can, their exact color stays the fill of buttons, checkboxes, radio buttons, switches and badges, and the proposed shade is used only for links, text buttons, sliders and the other brand elements without a fill. When the script says no text color reads on their color (a mid-tone such as the default blue), say that keeping it makes some elements hard to read, and relay the failing pairs the script then reports, never hide them.
  4. Wait for the answer, whichever the choice, before running the script again.
  5. Run it again with `--dark-brand accept` or `--dark-brand keep`.

  Example of the keep choice (illustrative values): "In dark mode your black #2B2B2E stays the color of your buttons, with light text; links use the lighter gray #9E9EA1 so they stay readable on the dark background."

  A brand color that is readable on every dark background (a pale yellow, for example) needs no question: it is kept everywhere.
- Activation (both only): the kit does not switch between light and dark. Tell the user that the dark mode applies under the attribute `data-theme="dark"`, which their application sets (and removes) itself. Without the attribute, the light values apply. With dark only, there is nothing to activate: the dark values are in `:root`, with no `data-theme` attribute.
- Files, both: `DESIGN.md` stays the light theme; `DESIGN.dark.md` holds the dark values, with the same role names. `tokens.css` gets a second block under `[data-theme="dark"]`.
- Files, one theme only (light only or dark only): a single complete `DESIGN.md`, in the same format, with only the values differing (dark values for dark only). No `DESIGN.dark.md`; `tokens.css` has a single `:root` block.

## Output procedure

1. Identify your level (Step 0), send the welcome message with the first question (`theme`, or `name` at Level 3), then ask the remaining questions (skip those already answered).
2. Derive everything. Levels 1 and 2: the script applies the rules above; use its output instead of computing by hand. Level 3: copy from `theme/palettes.md`. If a brand, danger, success or warning color triggers the case in "When a color cannot reach AA" (script exit code `2` at Levels 1 and 2), stop and handle it before writing.
3. Write DESIGN.md at the path given by the task. At Levels 1 and 2, check that the file produced by the script has the sections below and add any that is missing. If none is given, write `DESIGN.md` in the working directory. The YAML front matter holds `name`, `colors`, `typography`, `rounded`, `spacing`, and `components`. Below it, write the sections in this exact order:

| Order | Section | Content |
|---|---|---|
| 1 | Overview | Name, purpose of the theme, the choices made (two to four sentences) |
| 2 | Colors | The three scales, how state colors are derived, the `on-*` rule |
| 3 | Typography | Font choice and the four label sizes |
| 4 | Layout | Density, control heights, spacing scale |
| 5 | Elevation & Depth | One short sentence (the theme defines no shadow token; the scale is this table), then the table `Level` / `Role` / `Shadow` with the six rows of "Elevation" above |
| 6 | Shapes | Corner style and its radius |
| 7 | Components | The contrast entries and a pointer to the component specs |
| 8 | Do's and Don'ts | Short list: use semantic tokens, never raw hex; keep the state rule; do not add non-standard properties to `components` |

The `## Icons` section may sit anywhere; place it right after Shapes.

4. Validate, by level:
   - Level 1: read the script contrast report, then run `npx @google/design.md@0.4.0 lint <path to DESIGN.md>` (and on `DESIGN.dark.md` if it exists, that is with `both`: each file is linted separately).
   - Level 2: read the script contrast report. The lint is not available.
   - Level 3: give the user the list of pairs to check with an online contrast checker (see Level 3).
5. Fix every error and every failed pair, then validate again. Repeat until the criterion is met: Level 1, 0 lint errors and 0 `contrast-ratio` warnings; Level 2, script exit code `0`; Level 3, no iteration possible, deliver and state that the check is left to the user. `orphaned-tokens` warnings on unused palette steps are tolerated; any other warning must be fixed. Fixes follow the contrast rule of `docs/conventions.md`. After 5 runs without success, stop and give the user the remaining findings as they are.
6. Reply to the user with a short summary of the choices, as in the template below. Mention any deviation from the defaults and any color you adjusted. At Levels 1 and 2, the script has copied `preview.html` next to `tokens.css`: tell the user they can open it to see the theme and the components, and remind them that it is a preview with demo CSS, not component code. At Level 3, no preview page is delivered: say that it comes with the kit's script, from the Groundwork repository.
7. Button color different from the entered color: when the danger, success or warning `default` step, or the brand fill, is not the exact entered color, tell the user in plain words, with both hex codes. For example (illustrative values): "Your red #F87171 stays in the palette, but delete buttons use the darker #DC2626 so that white text stays readable." At Levels 1 and 2, the script prints a `Warning:` line for this case; relay it, never drop it. At Level 3, there is nothing to compare: the summary gives the range chosen and its shade used; if the user's hex was a step of that range, say that it is used as is.
8. Brand color notes: at Levels 1 and 2, the script prints `Note:` lines on the brand color; relay each one in plain words. When links and other brand elements without a fill use another shade than the entered color, say so with both hex codes, for example (illustrative values): "Your yellow #FDE68A is the color of your buttons; links use the darker #826D00, because a pale yellow text would not be readable on a white background." When the brand color is pale (or, in dark mode, very dark), warn the user that filled buttons and tonal buttons will look alike, and advise the outlined button for secondary actions. When selected checkboxes, radio buttons and switches get a border, say that it keeps them visible on the background.

Summary template:

| Choice | Result |
|---|---|
| Name | the name |
| Brand color (light) | the entered hex, used as is for buttons (or the step used instead), and the shade of links if it differs; absent with dark only |
| Brand color (dark) | only if a dark theme is produced: the color used in dark mode; if the script adjusted it, the entered color and the color used, with both hex codes |
| Danger color | base hex, and the step used for buttons; without tools: the color name and the shade used |
| Grays | the tint |
| Font | the font |
| Corners | the style |
| Density | the density |
| Icons | style and library |
| Chip | neutral outlined chip, brand-tinted when selected |
| Tooltip | dark neutral background, white text, maximum width |
| Menu, select list, popover | surface fill, quiet border, level-2 shadow; two widths |
| Dialog, toast | same surface and border, level-3 shadow; the dialog has a veil and two widths |
| Alert | tonal fill (50-200) with dark content, by severity; information uses the brand tonal fill |
| Card | outlined or elevated, on the surface; clickable cards gray on hover |
| Elevation | six levels generated by default, editable afterwards |
| Theme | light only, dark only, or both |
| Dark mode | only with a dark theme: tinted or neutral dark backgrounds, brand color kept or adjusted; with both, activated by `data-theme="dark"`; with dark only, the dark values are the default |

For the two brand color lines, the script message tells which case applies: a `Note:` line (step 8) for a brand color adjusted in dark mode, which goes in the (dark) line; a `Warning:` line (step 7) for the danger, success or warning button colors, which goes in the line of that color.

Add one line on the validation, in these words: with a terminal, "the format check passed (0 errors, 0 contrast warnings)"; with code only, "the script's contrast report passed; the format check was not run"; without tools, "the contrast was not verified: here are the pairs to check".

## When a color cannot reach AA

A brand, danger, success or warning color is unusable as it stands in any of these cases:

- No step from `600` to `900` of its scale reaches 4.5:1 against the `on-*` color and `surface`.
- For the brand color, no step from `700` to `900` reaches 4.5:1 against every background of `on-primary-container` or `on-primary-subtle`.
- For the brand and danger colors (the only ones with solid hover and pressed), the `default` step is `700` or later: hover and pressed would collapse onto the same step. A brand color kept as is (its three states pass on the surface) is the exception: its states follow the table of "Brand fill" and never collapse.
- At the `default` step, the chroma is below half of the base chroma: the color has turned muddy and no longer looks like the brand.

Do this:

1. Tell the user, in plain words, that this color cannot give accessible buttons, and why in one sentence. For example: "This yellow is too light: buttons would need a dark olive to be readable."
2. Propose one alternative: the same hue, at lightness 0.54, with the highest chroma that fits the sRGB gamut. Give its hex code.
3. Offer two choices: accept the alternative, or give another color. Wait for the answer.
4. Never force: do not shift the color silently, do not lower the threshold, do not skip the contrast entries.
