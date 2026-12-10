# Badge rationale

For human contributors: why the spec is the way it is. Agents do not need this file.

| Decision | Reason |
|---|---|
| Count, dot, and status text | Material 3 badges are count and dot. Smart Interface Design Patterns defines badges as always static and used for feedback indicators, notification counts, and status updates (draft, new, pending, -7%), so a short text form belongs to the badge family. Static data tags ("PDF 262 KB") sit in the same static family and use the `neutral` status badge |
| Text form named "status badge" | Naming it explicitly keeps it apart from the chip in specs, code, and conversation. Interactive components (chips) must look different from static ones |
| Status badge: no states, no border, no icon, smaller than any chip, radius `rounded.overlay` | The chip is the interactive one: it has hover, pressed, focus, a border, icons, and the control radius (a stadium in pill themes). The status badge shares none of these, is shorter than the smallest chip (`icon-md` or `icon-lg` against `control-xs`), and never takes a stadium shape, so it cannot be mistaken for a button |
| Status badge needs no host, count and dot do | A status stands next to the content it qualifies or in a table cell; a number or a dot means nothing without the element it counts |
| Status badge reuses `primary`, `danger`, `neutral`, and adds `success` and `warning` | A status such as "Paid" or "Expiring" needs a positive and a cautionary color; borrowing `primary` or `danger` for them gave the wrong signal. The roles follow the `danger` model exactly: one color, one scale, `default` plus 2 and plus 4 for hover and pressed, white content on a solid fill, one `components` entry each |
| `success` and `warning` on `status` only | `count` and `dot` carry a number or a bare shape where a green or amber has no clear meaning. They are added to the other components when a need appears |
| `success` and `warning` have no hover or pressed colors | No component uses a solid `success` or `warning` as an interactive fill: the badge is static, the alert takes tonal containers (`<role>-container`) and the toast keeps the surface. The four tokens (`success-hover`, `success-pressed`, `warning-hover`, `warning-pressed`) were removed rather than kept unused; recreate them (default plus 2 and plus 4 steps, like `danger`) if an interactive solid success or warning component appears |
| White content on `warning`, no dark content | The scale is built from fixed lightness targets, so step `600` of an amber or orange scale is already dark (about 5:1 with white) and the State colors rule holds unchanged. Lighter yellows (a step `600` that fails 4.5:1 with white) are reported by the script with a proposed alternative, as for any color |
| Default colors `#15803D` and `#B45309` | They sit at lightness 0.54, like the blue and red defaults, so the default step equals the entered color and the theme prints no adjustment warning. Brighter greens and ambers (`#16A34A`, `#D97706`) work too but are replaced by a darker step for the fill |
| Not a chip | A chip is an interactive control with a label. A badge is attached, passive, numeric; mixing them would blur two accessibility models (button semantics versus text attached to a host) |
| `dot` forbidden on `neutral` | Without text, the shape must reach 3:1 against its surroundings (WCAG 1.4.11). `primary` and `danger` do through the State colors rule; neutral step 200 does not |
| Fully rounded, fixed geometry | A badge is a pill by nature, as the chip avatar is a circle. It must not follow the corner style: a sharp theme would make a square dot |
| Two sizes, heights from icon tokens | `s` (16 px by default) suits a 20 px icon, `m` the usual hosts. Material 3 has two sizes (6 and 16 dp) |
| `label` required | A visible number alone does not say what it counts; the dot says nothing to assistive technologies without it |
| Visible digits hidden from assistive technologies | The number is read once, inside `label`, with its meaning |
| `max` 99 with "99+" | Matches Material 3 and keeps the badge narrow; `label` keeps the real number |
| Zero not rendered | A badge with 0 signals nothing and adds noise |
| Colors reused | `primary`, `danger`, and the chip neutral cover the intents of `count` and `dot`; only `success` and `warning` are new tokens |
| `count` and `status` in `primary-fill`, `dot` in `primary` | A container with a value takes the brand color as entered, like the filled button, with its content checked at 4.5:1. A `dot` has no content, so only its shape tells it apart: it takes the brand accent, which reaches 4.5:1 on the surface even when the brand color is pale |
| Text in a `count` and a standalone count are `avoid` | Neither breaks accessibility. The count shape is made for digits, and a number alone means nothing without its host; the fix is a `status` badge, or a host. An empty `status` is `forbidden`: no accessible text |
