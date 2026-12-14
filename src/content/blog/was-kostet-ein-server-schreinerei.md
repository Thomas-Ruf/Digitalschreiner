---
title: "Was kostet ein eigener Server wirklich? Eine ehrliche 5-Jahres-Rechnung für Schreinereien"
description: "Alle reden von der Cloud, doch in den meisten Schreinereien steht nach wie vor ein lokaler Server. Was er über fünf Jahre tatsächlich kostet und warum 100 Prozent Cloud in unserer Branche oft noch scheitert."
bullets:
  - "Ehrliche Vollkosten: Mit Anschaffung, Lizenzen, Installation, Strom, Wartung und Backup kostet ein lokaler Server über fünf Jahre real zwischen 32'000 und 53'000 Franken."
  - "Warum 100 % Cloud oft klemmt: Klassische Schreiner-ERPs, schwere 3D-CAD-Bibliotheken und die direkte CNC-Anbindung brauchen heute meist noch ein schnelles lokales Netz."
  - "Wirtschaftlichster Mittelweg: Einen schlanken lokalen Server für ERP, CAD und Maschinen betreiben und E-Mail, Office sowie Baustellenfotos konsequent in die Cloud auslagern."
date: 2026-12-14T08:00:00+01:00
image: "/images/serverkosten-schreinerei.svg"
tags: ["Finanzen", "IT-Kosten", "Server", "Cloud", "Infrastruktur"]
---

Alle fünf bis sieben Jahre wiederholt sich in vielen Schreinereien dasselbe Schauspiel: Der bestehende Server im Technikraum kommt ans Ende seiner Lebensdauer, Windows Server oder die Datenbank brauchen ein Upgrade, und der IT-Partner legt eine Offerte für die Erneuerung auf den Tisch. Beim Blick auf die Endsumme muss man erst einmal leer schlucken.

Schnell steht dann die Frage im Raum: *«Brauchen wir diesen Kasten im Keller überhaupt noch? Heute ist doch alles in der Cloud.»*

Um diese Frage sauber zu beantworten, muss man zwei Dinge trennen: erstens die **ehrliche Vollkostenrechnung** ohne Schönfärberei, und zweitens die **technische Realität im Schreineralltag**.

## Die ehrliche 5-Jahres-Rechnung für den eigenen Server

Viele Betriebe haben beim Server nur den reinen Hardwarepreis im Kopf («So ein Server kostet doch bloss sechstausend Franken»). In der Realität ist das Blech der kleinste Teil der Rechnung.

Für eine typische Schweizer Schreinerei mit etwa 8 bis 20 Arbeitsplätzen (Büro, AVOR, Werkstatt-Terminals) sehen die realistischen Kosten über eine Laufzeit von **5 Jahren** so aus:

### 1. Einmalige Anschaffung & Einrichtung
| Position | Realistische Bandbreite (CHF) |
|---|---|
| **Server-Hardware** (schnelle NVMe/SSD-Speicher, Redundanz, Garantie) | 4'500 – 7'500 CHF |
| **Lizenzen** (Windows Server, Benutzer-CALs, ggf. SQL-Server) | 2'500 – 4'500 CHF |
| **Umfeld & Sicherheit** (USV-Notstrom, kleines Rack, lokales Backup-NAS) | 1'500 – 3'000 CHF |
| **IT-Dienstleistung** (Einrichtung, Datenmigration, Tests, Netzwerk/Firewall) | 5'500 – 8'000 CHF |
| **Total Einmalkosten** | **14'000 – 23'000 CHF** |

### 2. Laufende Betriebskosten (über 5 Jahre)
Ein Server, den niemand überwacht und dessen Backups niemand prüft, ist ein Zeitbomben-Risiko. Dazu kommen die laufenden Kosten:

- **Wartung, Monitoring, Updates & externes Cloud-Backup:** rund 250 bis 420 CHF pro Monat, über 5 Jahre also **15'000 – 25'200 CHF**
- **Stromverbrauch im 24/7-Dauerbetrieb** (Server, NAS, USV, Kühlung/Switch, ca. 600 bis 950 CHF pro Jahr), über 5 Jahre **3'000 – 4'750 CHF**

### Unter dem Strich über fünf Jahre

> Über fünf Jahre kostet ein sauber betriebener lokaler Server eine Schreinerei real zwischen **32'000 und rund 53'000 Franken**, umgerechnet also **530 bis 880 Franken jeden Monat**. Danach beginnt der Zyklus von vorn.

Wer glaubt, der eigene Server im Haus sei nach dem Kauf «gratis», vergisst schlicht, Wartung, Strom und Ersatzbeschaffung in seine Gemeinkosten einzurechnen.

---

## Warum «100 Prozent Cloud» in der Schreinerei trotzdem oft scheitert

Wenn der lokale Server monatlich bis zu 880 Franken kostet, stellt sich sofort die Frage: Warum kündigt man ihn nicht morgen und schiebt alles in die Cloud?

Für ein reines Treuhandbüro oder eine Werbeagentur funktioniert das problemlos. In einer produzierenden Schreinerei stösst der reine Cloud-Betrieb heute aber noch an drei sehr konkrete Grenzen:

### 1. Die Architektur vieler Schreiner-ERPs
Ein grosser Teil der im Schweizer Schreinerhandwerk etablierten Branchenlösungen basiert nach wie vor auf einer klassischen Client-Server-Architektur mit lokaler SQL-Datenbank. Man kann diese Systeme zwar in ein externes Rechenzentrum (über gemietete Terminalserver / Remote Desktop) auslagern, das kostet für 10 bis 15 Mitarbeitende inklusive Hosting-Gebühren aber schnell **1'000 bis 1'800 Franken im Monat** und fühlt sich im Alltag beim Scrollen, Drucken und Dateiwechsel oft zäher an als lokal.

### 2. Schwere 3D-CAD-Daten und Beschlägekataloge
Hier liegt in der Praxis der grösste Stolperstein. Wenn ein AVOR-Mitarbeiter im CAD einen komplexen Innenausbau öffnet, lädt das Programm im Hintergrund hunderte 3D-Beschläge, Plattenstrukturen, Makros und Bauteilbibliotheken. Im lokalen Gigabit-Netzwerk passiert das in Bruchteilen einer Sekunde. Über eine Internetleitung in die Cloud, selbst mit gutem Glasfaseranschluss, summieren sich die Millisekunden Verzögerung zu spürbarer Wartezeit bei jedem Klick. Und nichts verbrennt in der AVOR teurere Stunden als ein träges CAD.

### 3. Die direkte Verbindung in die Werkstatt
Postprozessoren für die CNC, Übergabeordner für die Zuschnittoptimierung, Etikettendrucker an der Maschine oder lokale Lizenz-Dongles erwarten ein stabiles internes Netzwerk. Fällt draussen auf der Strasse der Internetanschluss für vier Stunden aus, darf in der Werkstatt nicht die CNC stillstehen.

---

## Die wirtschaftlich vernünftigste Lösung heute: Schlankes Hybrid-Setup

Weder blindes Festhalten am überladenen Haus-Server noch ein erzwungener Komplettumzug in die Cloud ist für die meisten Schreinereien aktuell die beste Rechnung. Am meisten Ruhe und das beste Kosten-Nutzen-Verhältnis bringt ein **konsequent aufgeräumter Hybrid-Ansatz**:

1. **Lokal bleibt nur, was Tempo und Maschinenkontakt braucht:** Die SQL-Datenbank des Branchen-ERPs, die zentralen CAD/CAM-Bibliotheken und die direkte Übergabe an die CNC-Maschinen. Dadurch reicht ein kompakter, aber mit schnellen NVMe-SSDs bestückter Server vollkommen aus.
2. **Alles andere zieht in die Cloud um:** Eigene E-Mail-Server im Keller (lokaler Exchange), riesige Fotoarchive von Baustellen, allgemeine Office-Dokumente und der mobile Zugriff vom Tablet auf der Montage gehören in eine moderne Cloud-Umgebung (wie Microsoft 365). Das entlastet den lokalen Server enorm, halbiert das Backup-Volumen und macht die Monteure unterwegs unabhängig von anfälligen VPN-Verbindungen.
3. **Sauberes 3-2-1-Backup als Pflicht:** Auch beim schlanken Server gilt: Eine Sicherung auf dem NAS direkt neben dem Server hilft weder bei einem Brand noch bei einem Verschlüsselungstrojaner (Ransomware). Mindestens eine verschlüsselte Kopie muss täglich automatisiert ausser Haus.
4. **Monatlich zurücklegen statt alle sechs Jahre erschrecken:** Wer die realen 600 bis 850 Franken pro Monat fix in seinen Betriebsgemeinkosten einkalkuliert, hat beim nächsten Hardware-Wechsel kein Finanzloch, sondern eine sauber geplante Ersatzinvestition.
