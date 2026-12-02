# Swish Dance website: notes for Claude

This is the website for Swish Dance, a boutique ballroom studio in Dandenong South, VIC (since 2007).
It is one static page with no build step: everything (HTML, CSS, JavaScript) is in `index.html`.

## Preview and publish
- Preview locally: `python3 -m http.server 8000`, then open http://localhost:8000
- It is served by GitHub Pages from the `main` branch root. Pushing to `main` updates the live page within a minute or two.

## The look (keep it consistent)
- Clean, airy, editorial. Inter 500 with tight negative tracking (about -0.06em) on big headings; small 10px uppercase labels tracked out to 0.16em; pill-shaped buttons; big rounded panels (20 to 28px radius).
- One accent: Swish terracotta `--accent: #d27867` (lighter `--accent2: #e9a493`). Navy from the old brand is `#011627`.
- Headings are plain Inter throughout: no italic, no serif and no coloured accent words (a deliberate choice: it read as too "AI"). The serif italic is only used for the small "Swish" wordmark, which echoes the logo.
- Light theme is the default; the moon/sun button switches to dark. Colours live in the CSS variables at the top of `<style>`.
- Motion is calm: headings rise out of a mask, sections fade up as they scroll in (`.rv`, stagger with `style="--d:120ms"`).
  The hero "stage" is the one big moment: the terracotta swish draws itself, a glowing tracer runs along it, then the dancers are revealed and the ribbon weaves in front of them.
- Everything respects `prefers-reduced-motion`.

## Content facts (don't invent new ones)
- Address: Unit 7 / 10 Assembly Drive, Dandenong South VIC 3175. Phone 0423 862 420. Email info@swishdance.com.au. Facebook: facebook.com/SwishDance
- Group classes (Junior, Adult, Awards, Instructional Social): $16 a person per class. Private lessons $85/hour or $45/half hour. Wedding dance lessons $80/hour.
- Founder: Peter Head, 50+ years in DanceSport as a competitor and studio owner.
- There's no timetable on the site yet. If one is added, put it in the Classes section.

## Things still to do
- Photos are loaded from the old site (swishdance.com.au/wp-content/...). Before switching the domain over, download them into an `images/` folder and update the `src` paths, or they'll break when the old WordPress site goes.
- The contact form doesn't send anywhere yet; it only shows a thank-you. Hook it up to a form service (for example Formspree or Netlify Forms) or replace it with a mailto link.
