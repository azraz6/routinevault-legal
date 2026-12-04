# RoutineVault legal & support site

Hosted with GitHub Pages at:

- Landing: https://azraz6.github.io/routinevault-legal/
- Privacy: https://azraz6.github.io/routinevault-legal/privacy.html
- Terms: https://azraz6.github.io/routinevault-legal/terms.html
- Support: https://azraz6.github.io/routinevault-legal/support.html

These are the URLs used in App Store Connect and in the app's review notes.

The previous GitHub Pages host now redirects to this site so the URLs currently printed on the
live 1.0 App Store listing still resolve. Do not delete or archive that redirect until RoutineVault
1.0.1 is released.

## Update the site

The files in this folder are the source of truth. Deploy them to the `main` branch of
`azraz6/routinevault-legal`:

```bash
cd docs/site
git add .
git commit -m "Update RoutineVault legal pages"
git push
```

GitHub Pages publishes from the repository root of `main`.

## Before publishing a change

1. Keep the effective date current.
2. Do not add medical claims, dosing guidance or unsupported feature claims.
3. Keep the support email `info@qshoppro.com` monitored.
4. Re-check the App Store privacy answers if data handling changes.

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
