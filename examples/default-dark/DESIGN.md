---
name: "Design System"
colors:
  blue-50: "#F0F5FF"
  blue-100: "#DCE8FF"
  blue-200: "#BED5FF"
  blue-300: "#96BAFF"
  blue-400: "#699BFF"
  blue-500: "#3F7DFF"
  blue-600: "#2563EB"
  blue-700: "#0946CD"
  blue-800: "#0032A4"
  blue-900: "#002177"
  red-50: "#FFF2F0"
  red-100: "#FFE0DB"
  red-200: "#FFC4BC"
  red-300: "#FF9B90"
  red-400: "#FF6459"
  red-500: "#EC3934"
  red-600: "#DC2626"
  red-700: "#A8000D"
  red-800: "#810008"
  red-900: "#5D0004"
  green-50: "#ECF9EE"
  green-100: "#D5F0DA"
  green-200: "#B5E2BD"
  green-300: "#89CD98"
  green-400: "#60B475"
  green-500: "#3B9D58"
  green-600: "#15803D"
  green-700: "#006B2E"
  green-800: "#005122"
  green-900: "#003915"
  orange-50: "#FFF2EC"
  orange-100: "#FFE1D1"
  orange-200: "#FDC7AB"
  orange-300: "#F4A57B"
  orange-400: "#DF8450"
  orange-500: "#CA6728"
  orange-600: "#B45309"
  orange-700: "#8C3E00"
  orange-800: "#6C2E00"
  orange-900: "#4C1E00"
  neutral-50: "#FCFCFC"
  neutral-100: "#E8E8E8"
  neutral-200: "#D4D4D4"
  neutral-300: "#BABABA"
  neutral-400: "#9E9E9E"
  neutral-500: "#868686"
  neutral-600: "#6F6F6F"
  neutral-700: "#585858"
  neutral-800: "#424242"
  neutral-900: "#2E2E2E"
  surface: "{colors.neutral-50}"
  primary: "{colors.blue-600}"
  on-primary: "#FFFFFF"
  primary-hover: "{colors.blue-800}"
  primary-pressed: "{colors.blue-900}"
  primary-fill: "{colors.blue-600}"
  primary-fill-hover: "{colors.blue-800}"
  primary-fill-pressed: "{colors.blue-900}"
  primary-fill-border: "{colors.primary-fill}"
  primary-fill-border-hover: "{colors.primary-fill-hover}"
  primary-fill-border-pressed: "{colors.primary-fill-pressed}"
  primary-container: "{colors.blue-50}"
  on-primary-container: "{colors.blue-700}"
  primary-container-hover: "{colors.blue-100}"
  primary-container-pressed: "{colors.blue-200}"
  primary-subtle-hover: "{colors.blue-50}"
  primary-subtle-pressed: "{colors.blue-100}"
  on-primary-subtle: "{colors.blue-700}"
  danger: "{colors.red-600}"
  on-danger: "#FFFFFF"
  success: "{colors.green-600}"
  on-success: "#FFFFFF"
  warning: "{colors.orange-600}"
  on-warning: "#FFFFFF"
  danger-hover: "{colors.red-800}"
  danger-pressed: "{colors.red-900}"
  danger-container: "{colors.red-50}"
  danger-container-hover: "{colors.red-100}"
  danger-container-pressed: "{colors.red-200}"
  on-danger-container: "{colors.red-700}"
  success-container: "{colors.green-50}"
  success-container-hover: "{colors.green-100}"
  success-container-pressed: "{colors.green-200}"
  on-success-container: "{colors.green-700}"
  warning-container: "{colors.orange-50}"
  warning-container-hover: "{colors.orange-100}"
  warning-container-pressed: "{colors.orange-200}"
  on-warning-container: "{colors.orange-700}"
  outline: "{colors.neutral-500}"
  disabled-container: "{colors.neutral-100}"
  on-disabled: "{colors.neutral-500}"
  focus-ring: "{colors.blue-600}"
  on-surface: "{colors.neutral-700}"
  on-surface-muted: "{colors.neutral-600}"
  neutral-subtle-hover: "{colors.neutral-100}"
  neutral-subtle-pressed: "{colors.neutral-200}"
  inverse-surface: "{colors.neutral-900}"
  on-inverse-surface: "#FFFFFF"
  link-visited: "{colors.blue-700}"
  surface-level-1: "{colors.surface}"
  surface-level-2: "{colors.surface}"
  surface-level-3: "{colors.surface}"
  surface-level-4: "{colors.surface}"
  surface-level-5: "{colors.surface}"
  scrim: "{colors.neutral-900}"
typography:
  label-sm:
    fontFamily: "Allo"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 15px
    letterSpacing: 0px
  label-md:
    fontFamily: "Allo"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Allo"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-xl:
    fontFamily: "Allo"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 23px
    letterSpacing: 0px
rounded:
  control: 4px
  overlay: 4px
  avatar: 9999px
spacing:
  control-xs: 28px
  control-sm: 32px
  control-md: 40px
  control-lg: 48px
  control-xl: 56px
  icon-sm: 16px
  icon-md: 20px
  icon-lg: 24px
  icon-xl: 28px
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  tooltip-max-width: 240px
  menu-min-width: 160px
  floating-max-width: 320px
  dialog-max-width: 480px
  border-width: 1px
  focus-ring-width: 2px
  focus-ring-offset: 2px
components:
  button-filled:
    backgroundColor: "{colors.primary-fill}"
    textColor: "{colors.on-primary}"
  button-filled-hover:
    backgroundColor: "{colors.primary-fill-hover}"
    textColor: "{colors.on-primary}"
  button-filled-pressed:
    backgroundColor: "{colors.primary-fill-pressed}"
    textColor: "{colors.on-primary}"
  button-tonal:
    backgroundColor: "{colors.primary-container}"
    textColor: "{colors.on-primary-container}"
  button-tonal-hover:
    backgroundColor: "{colors.primary-container-hover}"
    textColor: "{colors.on-primary-container}"
  button-tonal-pressed:
    backgroundColor: "{colors.primary-container-pressed}"
    textColor: "{colors.on-primary-container}"
  button-outlined:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
  button-outlined-hover:
    backgroundColor: "{colors.primary-subtle-hover}"
    textColor: "{colors.on-primary-subtle}"
  button-outlined-pressed:
    backgroundColor: "{colors.primary-subtle-pressed}"
    textColor: "{colors.on-primary-subtle}"
  button-text:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
  button-text-hover:
    backgroundColor: "{colors.primary-subtle-hover}"
    textColor: "{colors.on-primary-subtle}"
  button-text-pressed:
    backgroundColor: "{colors.primary-subtle-pressed}"
    textColor: "{colors.on-primary-subtle}"
  button-danger:
    backgroundColor: "{colors.danger}"
    textColor: "{colors.on-danger}"
  button-danger-hover:
    backgroundColor: "{colors.danger-hover}"
    textColor: "{colors.on-danger}"
  button-danger-pressed:
    backgroundColor: "{colors.danger-pressed}"
    textColor: "{colors.on-danger}"
  button-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  chip-default:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  chip-default-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  chip-default-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  chip-selected:
    backgroundColor: "{colors.primary-container}"
    textColor: "{colors.on-primary-container}"
  chip-selected-hover:
    backgroundColor: "{colors.primary-container-hover}"
    textColor: "{colors.on-primary-container}"
  chip-selected-pressed:
    backgroundColor: "{colors.primary-container-pressed}"
    textColor: "{colors.on-primary-container}"
  chip-remove:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  chip-remove-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  chip-remove-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  chip-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  tooltip-plain:
    backgroundColor: "{colors.inverse-surface}"
    textColor: "{colors.on-inverse-surface}"
  link:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
  link-hover:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-hover}"
  link-pressed:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-pressed}"
  link-visited:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.link-visited}"
  link-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  badge-primary:
    backgroundColor: "{colors.primary-fill}"
    textColor: "{colors.on-primary}"
  badge-danger:
    backgroundColor: "{colors.danger}"
    textColor: "{colors.on-danger}"
  badge-success:
    backgroundColor: "{colors.success}"
    textColor: "{colors.on-success}"
  badge-warning:
    backgroundColor: "{colors.warning}"
    textColor: "{colors.on-warning}"
  badge-neutral:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  avatar-default:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  progress-primary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
  progress-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
  text-field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  text-field-muted:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-muted}"
  text-field-error:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
  text-field-read-only:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  text-field-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  search-field-clear:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  search-field-clear-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  search-field-clear-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  checkbox:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  checkbox-muted:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-muted}"
  checkbox-error:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
  checkbox-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  checkbox-selected:
    backgroundColor: "{colors.primary-fill}"
    textColor: "{colors.on-primary}"
  checkbox-selected-hover:
    backgroundColor: "{colors.primary-fill-hover}"
    textColor: "{colors.on-primary}"
  checkbox-selected-pressed:
    backgroundColor: "{colors.primary-fill-pressed}"
    textColor: "{colors.on-primary}"
  radio-selected:
    backgroundColor: "{colors.primary-fill}"
    textColor: "{colors.on-primary}"
  radio-selected-hover:
    backgroundColor: "{colors.primary-fill-hover}"
    textColor: "{colors.on-primary}"
  radio-selected-pressed:
    backgroundColor: "{colors.primary-fill-pressed}"
    textColor: "{colors.on-primary}"
  switch-on:
    backgroundColor: "{colors.primary-fill}"
    textColor: "{colors.on-primary}"
  switch-on-hover:
    backgroundColor: "{colors.primary-fill-hover}"
    textColor: "{colors.on-primary}"
  switch-on-pressed:
    backgroundColor: "{colors.primary-fill-pressed}"
    textColor: "{colors.on-primary}"
  slider:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
  slider-hover:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-hover}"
  slider-pressed:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-pressed}"
  tab:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-muted}"
  tab-selected:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  tab-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  tab-selected-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  tab-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  tab-selected-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  tab-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  accordion:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  accordion-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  accordion-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  accordion-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  menu-item:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  menu-item-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
  menu-item-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  menu-item-danger-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.danger-hover}"
  menu-item-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  menu-item-danger-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.danger-pressed}"
  menu-muted:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface-muted}"
  menu-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  popover:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  alert-danger:
    backgroundColor: "{colors.danger-container}"
    textColor: "{colors.on-danger-container}"
  alert-danger-hover:
    backgroundColor: "{colors.danger-container-hover}"
    textColor: "{colors.on-danger-container}"
  alert-danger-pressed:
    backgroundColor: "{colors.danger-container-pressed}"
    textColor: "{colors.on-danger-container}"
  alert-success:
    backgroundColor: "{colors.success-container}"
    textColor: "{colors.on-success-container}"
  alert-success-hover:
    backgroundColor: "{colors.success-container-hover}"
    textColor: "{colors.on-success-container}"
  alert-success-pressed:
    backgroundColor: "{colors.success-container-pressed}"
    textColor: "{colors.on-success-container}"
  alert-warning:
    backgroundColor: "{colors.warning-container}"
    textColor: "{colors.on-warning-container}"
  alert-warning-hover:
    backgroundColor: "{colors.warning-container-hover}"
    textColor: "{colors.on-warning-container}"
  alert-warning-pressed:
    backgroundColor: "{colors.warning-container-pressed}"
    textColor: "{colors.on-warning-container}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  card-hover:
    backgroundColor: "{colors.neutral-subtle-hover}"
    textColor: "{colors.on-surface}"
  card-pressed:
    backgroundColor: "{colors.neutral-subtle-pressed}"
    textColor: "{colors.on-surface}"
  card-focus-ring:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.focus-ring}"
  dialog:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  toast:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
  toast-success:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.success}"
  toast-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
---

## Overview

Design System is a design system theme for buttons, chips, tooltips, dividers, links, badges, avatars, progress indicators, text fields, search fields, checkboxes, radio buttons, switches, sliders, segmented controls, tabs, accordions, menus, selects, popovers, dialogs, alerts, toasts, cards and the components built on them. It uses a blue brand color (#2563EB), a red danger color (#DC2626), a green success color (#15803D), a orange warning color (#B45309), neutral grays, the Allo font, soft corners and default density. Every value lives in this file; component specs only reference tokens.

## Colors

The theme has five primitive scales: `blue-50` to `blue-900` for the brand, `red-50` to `red-900` for destructive actions, `green-50` to `green-900` for success, `orange-50` to `orange-900` for warnings, and `neutral-50` to `neutral-900` for grays and backgrounds. State colors are semantic tokens that point to scale steps. The `default` step is the first step from 600 to 900 reaching 4.5:1 in the worse case between white and `{colors.surface}`; `hover` is `default` plus 2 steps and `pressed` is `default` plus 4 steps, stopped at 900. The brand color itself is the brand `default` when it and its hover and pressed steps reach 4.5:1 on the surface (from step 700 they move one step at a time, and from 800 toward the lighter steps). Here the `default` steps are `blue-600` (brand), `red-600` (danger), `green-600` (success) and `orange-600` (warning). Content on a filled danger, success or warning color (`on-danger`, `on-success`, `on-warning`) is always white. The brand color as entered is the solid fill of the elements that carry content: the filled button, the selected checkbox, radio button and switch, and the count and status badges (`primary-fill`, `primary-fill-hover`, `primary-fill-pressed`, with `on-primary` checked at 4.5:1 on all three). Here they are `blue-600`, `blue-800` and `blue-900` with white content. `primary` and its states are the accent of the elements without a fill under their content (links, outlined and text buttons, slider, progress, tab indicator, `dot` badge). The selected checkbox, radio button and switch draw their border in `primary-fill-border` (with `-hover` and `-pressed`): the fill itself, or the `primary` states when a fill state is below 3:1 against the surface; here the fill, so no border shows. Tonal containers use steps 50, 100 and 200 (enabled, hover, pressed); `on-primary-container` and `on-primary-subtle` are the first step from 700 to 900 reaching 4.5:1 on every background they serve. The neutral chip uses `surface`, `neutral-subtle-hover` and `neutral-subtle-pressed` (neutral 50, 100, 200) with `on-surface`, found by the same search on the neutral scale. The tooltip is `inverse-surface` (neutral 900) with white `on-inverse-surface`. Links, badges, avatars and progress indicators reuse these tokens: the link moves its content color (`primary`, `primary-hover`, `primary-pressed`, then `link-visited` when visited: the brand step between `primary` and `primary-hover`, else `primary` at half its chroma, else the nearest brand step that is not a state, always at 4.5:1) on the surface, the status badge adds `success` and `warning` fills, the avatar and the neutral badge use `neutral-subtle-pressed` with `on-surface`, and the progress indicator is `primary` or `danger` on the surface. The text field adds one color, `on-surface-muted` (neutral step 600, or 700 if 600 is below 4.5:1), for the placeholder, the helper text, the counter and the affixes; its value and label use `on-surface`, its error uses `danger`, and a read-only field is filled with `neutral-subtle-hover`. The field border is `outline`, kept at 3:1 or more on the surface (neutral step 500, or 600), a non-text check that the script reports and the lint cannot. The focus ring (`focus-ring`, the brand `default` step, moved to a darker step if needed) is checked the same way at 3:1 against every fill it can sit on: the surface, the neutral hover and pressed fills, and the selected container in its three states, because segments, tabs and the small round buttons draw it inside. The search field reuses the text field tokens. `on-surface-muted` is used on the surface only, never on a grayed fill, and the script refuses a theme where it equals `on-surface`. The checkbox, radio and switch select with `primary-fill` (`on-primary` mark), draw their unselected border in `outline` and reuse `danger` for errors; the slider track is `outline` and its fill and thumb are `primary`. Segmented controls reuse the chip tokens (`outline` for their border and dividers). Tabs show their selected tab with a `primary` indicator and keep the label on `on-surface` (quiet `on-surface-muted` for an unselected tab at rest, on the surface only); accordion headers use the neutral chip fills with `on-surface`. The divider has no text and declares no pair. Menus, select lists and popovers float on `surface` with a quiet `neutral-subtle-pressed` border and the `level-2` shadow, so they add no color: items and options use the neutral fills (`surface`, `neutral-subtle-hover`, `neutral-subtle-pressed`) with `on-surface`, quiet `on-surface-muted` for group titles and for a shortcut at rest (on the surface only), and a destructive item moves from `danger` to `danger-hover` and `danger-pressed` as its fill darkens. Two spacing tokens size them: `menu-min-width` and `floating-max-width`. Dialogs, toasts and cards reuse the same surface, border and neutral fills, with `level-3` for the dialog and the toast; the dialog adds one width token, `dialog-max-width`, and its scrim is `inverse-surface` at a fixed opacity. The alert adds tonal containers for `danger`, `success` and `warning` (`<role>-container`, `-hover` and `-pressed` are steps 50, 100 and 200, with `on-<role>-container`, the first step from 700 to 900 reaching 4.5:1 on all three), as `primary-container` does for the brand, which the information alert reuses. The toast icon uses `success` or `danger` on the surface. The theme has a dark mode (DESIGN.dark.md, applied under `data-theme="dark"`): `surface-level-1` to `surface-level-5` equal `surface` here and only differ in dark mode, and `scrim`, the veil behind the dialog, is `neutral-900`.

## Typography

The interface font is Allo. Four label sizes serve the button sizes: sm 12px, md 14px, lg 16px, xl 18px. Weight is 500 and line height is 1.25 times the font size.

## Layout

Density is default. Control heights: xs 28px, sm 32px, md 40px, lg 48px, xl 56px. Spacing scale: xs 4px, sm 8px, md 12px, lg 16px, xl 20px, 2xl 24px. Borders are 1px and the focus ring is 2px wide with a 2px offset.

## Elevation & Depth

This theme defines no shadow token: the elevation scale is this table.

| Level | Role | Shadow |
|---|---|---|
| `level-0` | At rest, flat on the surface | none |
| `level-1` | At rest, slightly raised | `0 1px 2px rgba(0, 0, 0, 0.30), 0 1px 3px 1px rgba(0, 0, 0, 0.15)` |
| `level-2` | At rest, overlay tied to a trigger | `0 1px 2px rgba(0, 0, 0, 0.30), 0 2px 6px 2px rgba(0, 0, 0, 0.15)` |
| `level-3` | At rest, floating above scrolling content | `0 1px 3px rgba(0, 0, 0, 0.30), 0 4px 8px 3px rgba(0, 0, 0, 0.15)` |
| `level-4` | Interaction only, one step above a resting level | `0 2px 3px rgba(0, 0, 0, 0.30), 0 6px 10px 4px rgba(0, 0, 0, 0.15)` |
| `level-5` | Interaction only, highest | `0 4px 4px rgba(0, 0, 0, 0.30), 0 8px 12px 6px rgba(0, 0, 0, 0.15)` |

## Shapes

Corners are soft: `rounded.control` is 4px and `rounded.overlay` (tooltip, menu, select list, popover, dialog, alert, toast, card) is 4px. `rounded.avatar` is 9999px (a circle) whatever the corners; edit it to change the avatar shape.

## Icons

Icon style: outlined. Icon library: Material Symbols.

## Components

The `components` entries declare one `backgroundColor` and `textColor` pair per button variant, per chip group and per `enabled`, `hover` and `pressed` state, plus the focus rings against the surface, the tooltip pair, the link states against the surface, the badge variants, the avatar, the progress indicators, the text field (value, muted text, error, read-only, focus ring), the search field clear button, the mark on the selected fill of the checkbox, radio and switch, the choice control text (label, muted, error, focus ring), the slider thumb, the tab labels (unselected and selected, with their focus ring), the accordion headers, the menu items and select options (neutral and destructive, with their muted text and focus ring), the popover, dialog and toast text, the toast status icons, the alert tonal fills (danger, success, warning; the information alert reuses the tonal button entries) and the card states with its focus ring, so the lint checks contrast. The segmented control declares nothing of its own: it reuses the `chip-*` entries. Disabled pairs are exempt (WCAG 1.4.3) and are not declared. See the component specs in the kit: `button.md`, `chip.md`, `tooltip.md`, `divider.md`, `link.md`, `badge.md`, `avatar.md`, `progress.md`, `text-field.md`, `search-field.md`, `checkbox.md`, `radio.md`, `switch.md`, `slider.md`, `segmented-control.md`, `tabs.md`, `accordion.md`, `menu.md`, `select.md`, `popover.md`, `dialog.md`, `alert.md`, `toast.md`, `card.md`.

## Do's and Don'ts

- Do use semantic tokens such as `{colors.primary}`, never raw hex values.
- Do keep the state rule: `default`, then plus 2 steps for hover, then plus 4 steps for pressed.
- Don't add non-standard properties to `components`.
- Don't declare disabled pairs in `components`.
