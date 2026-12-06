# RoutineVault legal, support & growth site

Hosted with GitHub Pages at:

- Landing: https://azraz6.github.io/routinevault-legal/
- Features: https://azraz6.github.io/routinevault-legal/features.html
- GLP-1 tracker: https://azraz6.github.io/routinevault-legal/glp-1-tracker.html
- Medication log: https://azraz6.github.io/routinevault-legal/medication-log.html
- Reminders: https://azraz6.github.io/routinevault-legal/medication-reminders.html
- FAQ: https://azraz6.github.io/routinevault-legal/faq.html
- Articles: https://azraz6.github.io/routinevault-legal/blog.html
- Printable journal: https://azraz6.github.io/routinevault-legal/journal-template.html
- Privacy: https://azraz6.github.io/routinevault-legal/privacy.html
- Terms: https://azraz6.github.io/routinevault-legal/terms.html
- Support: https://azraz6.github.io/routinevault-legal/support.html

These are the URLs used in App Store Connect and in the app's review notes.

**Deployed:** December 6, 2026 — `azraz6/routinevault-legal` commit `93e21da`. The expanded site,
seven articles, printable journal PDF and the December 6 privacy policy are live.

The previous GitHub Pages host now redirects to this site so the URLs currently printed on the
live 1.0 App Store listing still resolve. Do not delete or archive that redirect until RoutineVault
1.0.1 is released.

## Update the site

The files in this folder are the source of truth. Deploy them to the `main` branch of
`azraz6/routinevault-legal`:

```bash
cd docs/site
git add .
git commit -m "Update RoutineVault site and articles"
git push
```

GitHub Pages publishes from the repository root of `main`.

## Content inventory

- `index.html` - positioning, features, free/Pro and article teasers
- `features.html` - full feature tour with current app screenshots
- `glp-1-tracker.html` - GLP-1 use case and boundary
- `medication-log.html` - record-keeping use case
- `medication-reminders.html` - schedules and notifications
- `faq.html` - privacy, records, reminders, backups and pricing
- `blog.html` + `blog/*.html` - seven educational articles
- `journal-template.html` + `assets/routinevault-medication-journal.pdf` - printable one-week journal
- `privacy.html`, `terms.html`, `support.html` - legal and support
- `sitemap.xml`, `robots.txt` - search indexing

Screenshots are web-sized copies of real app captures in `assets/screens/`. Do not use fabricated
reviews, ratings or medical claims.

## Before publishing a change

1. Keep the privacy policy accurate if data handling changes.
2. Do not add medical claims, dosing guidance or unsupported feature claims.
3. Keep the support email `info@qshoppro.com` monitored.
4. Re-generate the printable PDF if `journal-template.html` changes:
   ```bash
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
     --headless=new --disable-gpu --no-pdf-header-footer \
     --print-to-pdf="assets/routinevault-medication-journal.pdf" \
     "file://$PWD/journal-template.html"
   ```

## Local preview

```bash
cd docs/site
python3 -m http.server 8080
# open http://localhost:8080
```

## App Store Connect

- Privacy Policy URL → `https://azraz6.github.io/routinevault-legal/privacy.html`
- Support URL → `https://azraz6.github.io/routinevault-legal/support.html`
- Marketing URL → `https://azraz6.github.io/routinevault-legal/`
