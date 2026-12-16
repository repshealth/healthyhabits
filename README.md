# Healthy Habits Fitness

Static site for Healthy Habits Fitness (Rose Zahnn). No build step, no
dependencies. Open `index.html` in a browser and it runs.

## Structure

```
index.html             Main site
january/index.html     The January Reset, six week challenge landing page
january/thank-you.html Books the free call on Calendly
img/                   Shared images, used by every page
```

The January page is an application flow, not a checkout. The visitor answers a
short survey, then lands on the thank you page and books a free Feel Good
Strategy Session with Rose on Calendly:

`https://calendly.com/amazing180/free-feel-good-strategy-session`

The January page references the shared folder as `../img/`. If you ever move
that page somewhere else, fix those paths or give it its own copy of `img/`.

## Deploying

Any static host will serve this as is. For GitHub Pages, go to Settings,
Pages, and publish from the `main` branch at root. The `.nojekyll` file stops
Jekyll trying to process it. The site then lives at the repo's Pages URL and
the challenge page at `/january/`.

## Brand

| Token | Hex | Used for |
|---|---|---|
| Paper | `#FBF7F1` | Default background |
| Sand | `#F3EADC` | Alternating sections, wave dividers |
| Honey | `#EFD9AE` | Numbers, accents, dark section highlights |
| Brick | `#A8382C` | Headings, buttons, announcement bars |
| Sage | `#7E8A6C` | Section labels, ticks, handwritten notes |
| Olive | `#5E6B4E` | Focus rings, secondary accents |
| Forest | `#2F3626` | Dark sections and footer |
| Ink | `#3A352F` | Body text |
| Soft | `#5F584F` | Secondary text |

Fonts are Google Fonts: Lora 600 for headings, Nunito Sans 400/700 for body,
Caveat 600 for the handwritten accents.

## Notes on the code

Both pages are single files with their CSS in the head and per-section
`<style>` blocks next to the markup they style, so a section can be lifted out
whole. Scripts sit at the bottom of each page and use no libraries.

Interactive parts, all plain JavaScript:

- Drag to compare before and after sliders. Each is a range input overlaid on
  two stacked images, so it works with mouse, touch and arrow keys.
- Testimonial carousel on the main site, a native scroll container with
  scroll snap plus prev and next buttons.
- Countdown on the January page. Change the date in one place, the
  `data-start` attribute on `#cd`.
- Animated counters, scroll progress bar, header that shrinks on scroll.
- FAQ accordion on the January page, built on native `details` elements.
- Free guide popup on the main site, a native `<dialog>` so Escape, the focus
  trap and returning focus to the button all come from the browser. Anything
  with a `data-guide` attribute opens it: the header button, the mobile menu
  and the guide section's call to action.
- Application survey on the January page. It validates in the browser, stores
  the answers in `sessionStorage` so the thank you page can greet by name, then
  sends the visitor to `thank-you.html`. There is a marked spot in the script
  where a real form endpoint goes, and a fallback that surfaces the Calendly
  link in place if that redirect is ever blocked.

`prefers-reduced-motion` is respected throughout.

## Outstanding

**The free guide popup has no backend.** It asks for first name and email,
validates both and shows a confirmation, but sends nothing. There is a marked
line in `index.html` where the call to your list provider goes.

**The survey has no backend.** Answers are not sent anywhere yet. Point the
marked line in `january/index.html` at your form endpoint, or replace the whole
form with a GHL form embed and set its redirect to `thank-you.html`.

**Calendly is a link, not an embed.** The thank you page links out to Calendly
because an artifact preview cannot iframe another site. Hosted anywhere else
you can swap in Calendly's inline widget, which keeps people on the page. The
exact snippet is commented into `january/thank-you.html` above the button.

**Start date.** The January page assumes Monday 11 January 2027. It appears in
the announcement bar, the join section, the final call to action and the
countdown's `data-start`.

**Image quality.** `img/rose-portrait.jpg` and `img/guide-cover.jpg` were
recovered from a screenshot of the old website, so they are soft. Replace them
with the originals when Rose sends them. Same dimensions, same filenames, no
code change needed.

**Contact form.** The form on the main site has no backend. It validates and
shows a confirmation in place. Wire it to a real endpoint before launch.

**Transformation photos.** The wall under the featured sliders holds three
images. Rose's media library has roughly a dozen more, but several are repeat
shots of the four women already featured, so they need checking before they go
in. KJ is deliberately not a slider: her before and after were shot at very
different distances and read as two different people.
