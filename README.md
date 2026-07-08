# Kurz Intelligence — Website

Statische Landingpage für **Kurz Intelligence**, den KI-gestützten Home-Assistant-Automationsservice
von Stephan Kurz. Das Angebot besteht aus zwei Produkten:

- **Flow** — Erstellung und Pflege von Home-Assistant-Automationen aus natürlicher Sprache
- **Guide** — automatisch gepflegtes, digitales Hausbuch (Dokumentation)

## Lokale Vorschau

Kein Build-Schritt nötig. Im Repo-Root ausführen:

```bash
python3 -m http.server 8000
```

Anschließend `http://localhost:8000` im Browser öffnen.

## Struktur

```
index.html          Landingpage (Hero, Vorteile, Leistungen, Preise, Über mich, FAQ, Kontakt)
impressum.html       Impressum
datenschutz.html     Datenschutzerklärung
css/style.css        Design/Layout
js/main.js           Navigation, FAQ-Accordion
assets/img/          Portraitfoto, Favicon/Logo
.github/workflows/   GitHub Pages Deployment
```

## Deployment

Der Workflow `.github/workflows/deploy-pages.yml` deployt die Seite bei jedem Push auf `main`
per GitHub Actions auf GitHub Pages. Dazu muss in den Repository-Einstellungen unter
**Settings → Pages** die Quelle einmalig auf „GitHub Actions" gestellt werden.
