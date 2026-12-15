# Oedipus the King: Classical Age study site

A static, single-page website on Sophocles' *Oedipus the King*, read through Aristotle's *Poetics*, in a red-figure-vase style. No build step, no dependencies.

## Open it
Open `index.html` in a browser. For a local server instead:

```bash
python3 -m http.server 8080
```

Fonts (Cinzel, Cormorant Garamond) load from Google Fonts and fall back to Georgia offline.

## Files
- `index.html`: all content, one section per topic
- `css/style.css`: the theme (palette, meander bands, shard cards, frieze, responsive rules)
- `js/main.js`: optional enhancements (mobile menu, scroll-spy, reveal on scroll, tap-to-show glossary). The page reads fully with JavaScript off.

## Sections
Α Author · Β The Age · Γ Summary (setting, characters, story) · Δ Analysis · Ε Themes & Motifs · Ζ Symbols · Η Conventions (unities, noble birth, hamartia, free will) · Θ How it resonates today (incl. Gender, Power & SDG 5) · Ι Conclusion & References

## Content sources
- `docs/oedipus-the-king.md` and `docs/poetics-of-aristotle.md`: extractions of the two presentation decks.
- `docs/site-plan.md`: the design plan the site was built from.
- Text marked † on the site is general background I added (festival practice, the 430 BCE plague, the Sphinx riddle, the name's meaning, stagecraft, and Aristotle's Ch. 15/24 remarks).
- The Philippine-law part of section Θ is the presenters' analysis. The site labels it as such, and as "not legal advice."

## Editing
- Colours are CSS variables at the top of `style.css`. Text pairs meet WCAG AA (body text 14.8:1; small terracotta labels ≥ 4.6:1).
- Glossary pop-ups: `<span class="term" tabindex="0" data-def="…">word</span>`.
- Character cards are `<details class="shard">` blocks.

## Deploy on Render
In the Render dashboard: **New → Static Site**, connect the `Adb-Polar/oedipus-the-king` repo, and set:

| Field | Value |
|---|---|
| Branch | `main` |
| Root Directory | *(leave empty)* |
| Build Command | *(empty; or `echo "static"` if required)* |
| Publish Directory | `.` |

Render serves it at `https://<name>.onrender.com` and redeploys on every push to `main`. All asset paths are relative, so no code changes are needed.
