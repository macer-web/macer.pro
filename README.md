# macer.pro

Website von **macer.pro by Tim Oberle** – Ideen- und Konzeptentwicklung in Technologie,
Technik, Energie und Kreativität. Statische Seite, gehostet über GitHub Pages unter
[macer.pro](https://macer.pro).

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html` | Startseite: Fokus, Arbeitsweise, Projekte, Über mich, Kontakt, Impressum, Datenschutz |
| `showcase.html` | 20 technische Fragen mit Antworten, filterbar nach Thema |
| `404.html` | Fehlerseite im Seitenstil |
| `assets/site.css` | Gemeinsame Regeln (Tokens, Header, Navigation, Brand, Footer) |
| `assets/logo.webp` | Logo-Lockup, 640 px breit |
| `assets/favicon.*`, `assets/icon-*.png`, `assets/apple-touch-icon.png` | Favicon-Set aus der Sternmarke |
| `assets/og-image.png` | Vorschaubild für Social Sharing, 1200×630 |
| `assets/site.webmanifest` | PWA-Manifest |
| `robots.txt`, `sitemap.xml` | Crawler-Steuerung |
| `CNAME` | Domain für GitHub Pages |

Jede Seite bindet `assets/site.css` **vor** ihrem Inline-`<style>` ein, damit
seitenspezifische Regeln weiterhin gewinnen.

## Sprache

Beide Seiten sind zweisprachig. Die Umschaltung läuft über `?lang=en`, wird in
`localStorage` gespeichert und in die URL geschrieben. `hreflang`-Alternates stehen
im `<head>` und in `sitemap.xml`.

## Showcase-Reihenfolge

`showcase.html` sortiert die Karten per URL-Parameter:

- ohne Parameter – kuratierte Reihenfolge (Standard)
- `?order=random` – bei jedem Aufruf neu gemischt
- `?order=fixed` – ursprüngliche Reihenfolge 01–20

Die Nummern werden auf die Anzeigeposition umgeschrieben.

## Deployment

Push auf `main` genügt; GitHub Pages veröffentlicht automatisch. Es gibt keinen
Build-Schritt, keine Abhängigkeiten und keine externen Ressourcen.

## Konventionen

- Farben und Abstände ausschließlich über die CSS-Tokens in `assets/site.css`.
- Keine externen Schriften, Skripte oder Analysewerkzeuge (siehe Datenschutz).
- Neue Seiten brauchen `canonical`, `hreflang`, `og:*` und einen Eintrag in `sitemap.xml`.
- Der Firmenname lautet ab 1. Januar 2027 „macer.pro by Tim Oberle“.
