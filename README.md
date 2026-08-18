# Pre-Surgery Diet Instructions App

A single-file, patient-facing web app that walks patients through pre-surgery
diet instructions, branching based on whether they've taken a GLP-1
medication in the last month. Built to be institutionally neutral, bilingual
(English/Spanish), accessible, and readable at roughly a fourth-grade level.

## What it does

The app is a simple, linear flow:

1. **Disclaimer screen** — explains the app is informational only and does
   not replace guidance from the patient's care team.
2. **GLP-1 screening question** — asks whether the patient has taken any of
   six named GLP-1 medications (Ozempic, Wegovy, Mounjaro, Zepbound,
   Trulicity, Victoza) in the last month.
3. **Branch A — GLP-1 instructions**: clear liquids only for 24 hours before
   arrival, nothing at all within 2 hours of arrival.
4. **Branch B — Standard instructions**: a light snack allowed up to 8 hours
   before arrival, clear liquids only from 8 hours down to 2 hours before
   arrival, then nothing at all within 2 hours of arrival.

Both instruction screens carry a bold, high-visibility warning that adding
milk or cream to coffee (or drinking orange juice / pulpy juice) can delay
or cancel the patient's surgery.

## Key features

- **Single HTML file** — no build step, no external dependencies besides
  Google Fonts (Nunito for UI, Lora for headings). Can be opened directly in
  a browser or hosted anywhere as a static file.
- **Bilingual (English/Spanish)** — toggled with the 🌐 button in the top
  bar. All copy lives in a single JavaScript translation object (`T`), and
  `applyLang()` re-renders every visible string when the language is
  switched, including form labels, headings, and item chips.
- **Light/dark mode** — toggled with the 🌙/☀️ button. Implemented with CSS
  custom properties (`:root` vs. `[data-theme="dark"]`), so no separate
  stylesheet is needed.
- **Responsive layout** — a centered, max-width container with a
  single-column card layout that reflows to one or two columns on narrow
  screens (breakpoint at 420px).
- **Institutionally neutral** — no hospital or clinic branding anywhere in
  the UI, so it can be reused across facilities.
- **Accessibility-minded content** — short sentences, plain language, and
  color-coded step badges paired with emoji so the same information is
  conveyed both visually and in text.

## File structure

```
presurgery-diet-app.html   # everything: markup, CSS, and JavaScript
```

Inside the single file:

| Section | Purpose |
|---|---|
| `<style>` | CSS custom properties for theming, layout for the top bar, disclaimer card, question card, GLP-1 alert header, instruction step cards, stop cards, and timeline elements. |
| `#screen-disclaimer` | Screen 1: legal/informational disclaimer. |
| `#screen-question` | Screen 2: GLP-1 medication screening question. |
| `#screen-glp1` | Screen 3A: GLP-1 patient instructions (24-hour and 2-hour rules). |
| `#screen-standard` | Screen 3B: standard patient instructions (8-hour, 2-hour, and 0-hour rules), including the color-coded example timeline. |
| `<script>` | `goTo()` for screen navigation, `toggleTheme()` / `toggleLang()` for the top-bar controls, the `T` translation object, and `applyLang()` which pushes translated strings into the DOM by element ID. |

## How navigation works

Screens are plain `<div class="screen">` elements. `goTo(id)` removes the
`active` class from every screen and adds it to the target screen's ID,
then scrolls to the top. There's no routing library or state beyond two
JS variables: `lang` and `theme`.

## How translations work

Every visible string has a stable element ID (e.g. `disc-title`,
`glp1-24h-body`, chip IDs like `c1`–`c7`, `s1`–`s7`, `d1`–`d6`). The `T`
object holds an `en` and an `es` key, each with the same set of string
keys. `applyLang()` loops through the relevant IDs and sets
`textContent` or `innerHTML` (for strings containing `<strong>`/`<br>`
markup) from the current language's object.

**When adding or editing copy:** update the string in *both* `T.en` and
`T.es`, and make sure the corresponding element ID is set inside
`applyLang()`. A mismatch between the two languages is the most common
source of bugs in this app.

## Clinical content basis

The instruction content is based on standard pre-operative NPO (nothing by
mouth) guidance for two patient populations:

- Patients currently or recently (within the past month) on a GLP-1
  medication, who need a longer clear-liquid-only window due to delayed
  gastric emptying.
- All other patients, who follow a standard light-snack-then-clear-liquids
  taper.

This app does not replace official hospital/clinic patient education
materials — always verify against your institution's current NPO
guidelines before deploying.

## Usage

Just open `presurgery-diet-app.html` in any modern browser. To deploy it
for patients, host the single file on any static web server, or embed it
in a patient portal / kiosk as an iframe.

## Customization checklist

- **Add a new screen or step**: add the HTML block, give every text
  element a unique ID, add matching keys to both `T.en` and `T.es`, and
  wire them up in `applyLang()`.
- **Change colors/theme**: edit the CSS custom properties in `:root` and
  `[data-theme="dark"]` — all components reference these variables, so a
  single change propagates everywhere.
- **Add a medication to the screening list**: add a `<span>` to
  `.med-list` in `#screen-question`.
- **Re-brand for a specific facility**: intentionally not done by default
  (the app is designed to stay neutral) — add a logo/header only if this
  copy is being customized for one institution.

## Disclaimer

This app is a patient-education tool and does not provide medical advice.
It should always be reviewed and approved by clinical staff before use,
and patients should be directed to contact their care team with any
questions.
