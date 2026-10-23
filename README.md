# digital-schreiner.ch

Blog über Verbesserung und Digitalisierung im Schreinerhandwerk in der Schweiz. Gebaut mit [Astro](https://astro.build), gehostet kostenlos auf GitHub Pages.

## Neuen Beitrag schreiben

1. Neue Datei in `src/content/blog/` anlegen, z.B. `cnc-einstieg.md` (Dateiname = URL)
2. Bilder nach `public/images/` legen und mit `/images/datei.jpg` einbinden
3. Committen & pushen auf `main` → Webseite aktualisiert sich automatisch (ca. 1–2 Min.)

```markdown
---
title: "Titel"
description: "Kurzbeschreibung für Übersicht & Google"
bullets:
  - "Kernpunkt 1: Kurze Kernaussage auf einen Blick."
  - "Kernpunkt 2: Zweiter wichtiger Punkt für den Leser."
  - "Kernpunkt 3: Konkreter Nutzen oder Lösungsansatz."
date: 2026-10-20
updated: 2026-11-05               # optional: Datum der letzten Überarbeitung
image: "/images/titelbild.svg"   # optional: Übersichtsgrafik / Titelbild
tags: ["CNC", "Lean"]
draft: false                      # true = nicht veröffentlichen
---

Text in Markdown ...

![Bildbeschreibung](/images/foto.jpg)
```

## Lokal ansehen

```
npm install
npm run dev
```
→ http://localhost:4321
