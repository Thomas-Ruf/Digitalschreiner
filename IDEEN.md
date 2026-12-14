# Ideen-Backlog & Themen-Sammlung

> **Hinweis für den Agenten / Workflow:**
> Diese Datei dient als zentrale Sammelstelle für Blogbeitrags-, Content- und Projektideen. 
> - **Neue Ideen:** Werden unter *Offene Ideen* ergänzt.
> - **Ideensuche:** Wenn nach neuen Themen gefragt wird, wird zuerst diese Liste konsultiert.
> - **Abschluss:** Sobald ein Thema fertig bearbeitet und veröffentlicht wurde, wird es aus den offenen Ideen entfernt (oder nach unten ins Archiv verschoben).

---

## Offene Ideen

### 1. Herstellerunabhängige CNC-Programmierung (CAD/CAM) im Holzbau & Schreinerhandwerk
- **Kernfrage:** Welche Programme gibt es zur Erstellung von CNC-Programmen, die unabhängig vom Maschinenhersteller funktionieren (sodass Maschinen flexibel ausgetauscht oder parallel angesteuert werden können)?
- **Aspekte & Schwerpunkte:**
  - **Marktübersicht Software:** Welche CAD/CAM-Lösungen und Postprozessoren gibt es (z. B. Palette CAD, Pytha, Compass, Dietrich’s, Cadwork, Imos, Vectorworks interiorcad, AlphaCAM, WoodWOP-Schnittstellen etc.)?
  - **Maschinenkompatibilität:** Welche CNC-Maschinen (Homag, SCM, Biesse, Format4/Felder, Hundegger, Weinmann etc.) lassen sich damit ansteuern?
  - **Anbindung & Datenübertragung:** Wie sind Software und Maschine verbunden (Postprozessoren, neutrale Formate wie BTL/BVX, direkte Netzwerkanbindung, Barcode/QR-Code-Scanner an der Maschine, USB/Cloud)?
  - **Informationsfluss:** Welche Möglichkeiten gibt es, zusätzliche Informationen (Etiketten, Bearbeitungsreihenfolgen, Werkzeugdaten) aufzuspielen?

### 2. Stammdaten vs. Bewegungsdaten in Schreinerei & Zimmerei
- **Kernfrage:** Welche Stamm- und Bewegungsdaten fallen in einem modernen Holzbaubetrieb (Schreinerei / Zimmerei) an und müssen kontinuierlich gepflegt, bearbeitet und aktualisiert werden?
- **Aspekte & Schwerpunkte:**
  - **Stammdaten:** Artikel- und Materialstamm (Platten, Beschläge, Massivholz, Kanten), Kunden- und Lieferantendaten, Maschinen- und Werkzeugdaten, Stundensätze, Stücklisten-Vorlagen.
  - **Bewegungsdaten:** Konkrete Kundenaufträge, Projektstücklisten, Angebote/Rechnungen, Zeiterfassung (BDE), Lagerbestände/Reservierungen, Maschinenlaufzeiten, Bestellungen.
  - **Instandhaltung & Pflege:** Warum veralten Daten so schnell (Preise, Lieferzeiten, Auslaufartikel) und welcher Aufwand steckt hinter der laufenden Aktualisierung?

### 3. Datenabgleich & Datenbeschaffung: Lösungen für die Praxis
- **Kernfrage:** Wie lässt sich die Pflege von Stamm- und Bewegungsdaten automatisieren, abgleichen oder extern einkaufen?
- **Aspekte & Schwerpunkte:**
  - **Lösungsvorschläge für den Datenabgleich:** Schnittstellen (API, CSV/XML-Import, Datanorm, EDIFACT, OCI/PunchOut-Kataloge) zwischen ERP/Branchensoftware, CAD/CAM und Lieferanten-Shops.
  - **Daten einkaufen / externe Dienste:** Wo bekommt man fertige, gepflegte Datensätze her (z. B. Beschlaghersteller-Datenbanken wie Häfele/Hettich/Blum, Großhändler-Kataloge, Datanorm-Abos, Branchen-Datenpools)?
  - **Best Practices:** Wie hält man sein System sauber, ohne jede Preisänderung manuell abtippen zu müssen?

### 4. Wie funktioniert eine API? (Anschauliches Schema)
- **Kernfrage:** Was ist eine API (Schnittstelle) eigentlich genau und wie kommunizieren darüber verschiedene Programme im Betrieb miteinander?
- **Aspekte & Schwerpunkte:**
  - **Visuelles Schema / Grafik:** Einfache, verständliche Darstellung (z. B. das klassische „Kellner im Restaurant“-Prinzip oder der direkte Datenaustausch zwischen CAD, ERP und Lieferanten-Shop: Anfrage/Request $\rightarrow$ Verarbeitung $\rightarrow$ Antwort/Response).
  - **Praxisnutzen im Handwerk:** Warum moderne APIs den alten Datei-Export/Import (CSV-Ping-Pong) ablösen und Daten in Echtzeit synchronisieren.

### 5. Warum das ERP-System die „Single Source of Truth“ (SSOT) sein muss
- **Kernfrage:** Warum braucht ein Betrieb eine einzige, verlässliche Datenquelle – und warum sollte das zwingend das ERP-System (Branchensoftware) sein?
- **Aspekte & Schwerpunkte:**
  - **Problembeschreibung:** Chaos durch Datensilos (Preise in Excel, Kundendaten im E-Mail-Postfach, Stücklisten nur im CAD, Zeiten auf Papier).
  - **Das ERP als Herzstück:** Aufzeigen, wie alle Fäden (Stammdaten, Kalkulation, Einkauf, Zeiterfassung, Nachkalkulation) im ERP zusammenlaufen und andere Systeme (CAD/CAM, Finanzbuchhaltung, Lager) sich dort bedienen bzw. dorthin zurückmelden.

### 6. KI-Tools im Überblick: Was gibt es und was macht wirklich Sinn?
- **Kernfrage:** Welche KI-Werkzeuge sind aktuell auf dem Markt und wo bringen sie im Arbeitsalltag (Büro, Arbeitsvorbereitung, Kundenkommunikation) echten Mehrwert statt nur Spielerei zu sein?
- **Aspekte & Schwerpunkte:**
  - **Kategorien & Tools:** Text- & Wissens-KIs (ChatGPT, Claude, Copilot), Recherche-Assistenten (Perplexity), Automatisierung & Workflows, branchenspezifische KI-Helfer.
  - **Sinnvolle Anwendungsfälle:** E-Mails & Angebote schneller formulieren, komplexe PDFs/Ausschreibungen zusammenfassen, Protokolle erstellen, Ideenfindung, Unterstützung bei Programmierung/Skripten.
  - **Kosten-Nutzen-Check:** Worauf man sich fokussieren sollte (und was man getrost ignorieren kann).

### 7. Digitalisierung & KI-Bildgenerierung in der Praxis
- **Kernfrage:** Wie verändert KI-gestützte Bildgenerierung und Visualisierung die Kundenberatung, Entwurfsphase und das Marketing?
- **Aspekte & Schwerpunkte:**
  - **Vom Entwurf zum Fotorealismus:** Schnelle Visualisierung von Raumkonzepten, Möbeln oder Holzbauten (z. B. aus einfachen CAD-Screenshots oder Skizzen ein fotorealistisches Rendering generieren).
  - **Tools & Möglichkeiten:** Midjourney, Flux, Stable Diffusion, Adobe Firefly oder spezialisierte Architektur-/Interior-KIs.
  - **Einsatzgebiete:** Kundenbegeisterung im Verkaufsgespräch (Varianten live zeigen), Content für die eigene Webseite und Social Media, digitale Bemusterung.

### 8. Zu langes Sitzen im Büro-/Planungsalltag: Folgen & praktische Gegenmaßnahmen
- **Kernfrage:** Welche gesundheitlichen Folgen hat stundenlanges Sitzen (z. B. in der Arbeitsvorbereitung, am CAD oder im Büro) und wie kann man im Alltag effektiv gegensteuern?
- **Aspekte & Schwerpunkte:**
  - **Die Folgen:** Rückenschmerzen, Verspannungen im Nacken-/Schulterbereich, nachlassende Konzentration, langfristige Risiken für Herz-Kreislauf und Stoffwechsel.
  - **Wie man sich helfen kann (Lösungen):** Ergonomie am Arbeitsplatz (höhenverstellbarer Schreibtisch, dynamisches Sitzen), feste Bewegungsroutinen (z. B. 40-15-5-Regel: 40 Min. sitzen, 15 Min. stehen, 5 Min. bewegen), kurze Ausgleichsübungen/Stretching direkt am Platz, Alltags-Hacks (Telefonate im Stehen/Gehen, Wege in die Werkstatt bewusst nutzen).

### 11. Gesundheit am digitalen Arbeitsplatz (Ganzheitlicher Blick für Büro & AV)
- **Kernfrage:** Wie gestaltet man einen modernen, gesunden Bildschirmarbeitsplatz in der Arbeitsvorbereitung (CAD/CAM) und im Büro – über das reine Sitzen hinaus?
- **Aspekte & Schwerpunkte:**
  - **Ergonomie & Hardware:** Richtige Monitor-Aufstellung (Gerade bei 2–3 Bildschirmen am CAD-Arbeitsplatz), Eingabegeräte (vertikale Maus, 3D-Maus/SpaceMouse zur Entlastung von Handgelenk und Sehnen), Blendfreiheit und Tageslicht vs. künstliche Beleuchtung.
  - **Augengesundheit:** 20-20-20-Regel (alle 20 Min. für 20 Sek. auf 20 Fuß/6 Meter Entfernung schauen), Blaulichtfilter, richtige Kontrast- und Schriftgrößeneinstellungen.
  - **Mentale Gesundheit & „Digital Detox“ im Alltag:** Reizüberflutung durch ständige E-Mail-Popups, Telefonate und parallele CAD-Konstruktion vermeiden; Fokuszeiten schaffen; klare Trennung von Erreichbarkeit und konzentrierter Projektarbeit.

### 12. KI im Handwerk: Wo steht die Branche und wie gelingt der praxisnahe Einstieg?
- **Kernfrage:** Wie kann Künstliche Intelligenz konkret im Handwerksbetrieb (Schreinerei, Zimmerei, Innenausbau) eingesetzt werden, um Fachkräftemangel abzufedern und Zeit für das eigentliche Handwerk zu gewinnen?
- **Aspekte & Schwerpunkte:**
  - **Einsatzfelder entlang der Wertschöpfungskette:**
    - *Kundenkontakt & Vertrieb:* Automatische Vorqualifizierung von Anfragen, Sprach-Assistenten/Telefon-Bots, schnelle Entwurfsvisualisierung.
    - *Büro & AV:* Leistungsverzeichnisse (LVs) auf Knopfdruck analysieren und Risiken/Unklarheiten markieren, Angebots- und E-Mail-Entwürfe, Unterstützung bei Kalkulation und Stücklistenprüfung.
    - *Werkstatt & Baustelle:* Wissensdatenbank für Mitarbeiter (z. B. Montageanleitungen, Beschlag-Details oder interne Standards per Sprachbefehl abfragen), Sprach-zu-Text für Regieberichte und Baustellendokumentation.
  - **Hürden & Datenschutz:** Worauf Betriebe achten müssen (DSGVO, keine sensiblen Kundendaten in offene Gratis-Tools, Akzeptanz im Team schaffen).
  - **Fahrplan für den Start:** Klein anfangen („Low Hanging Fruits“) statt riesiger IT-Projekte.

### 13. Checkliste für ein erfolgreiches Schreinerprojekt (Von der Anfrage bis zur Abnahme)
- **Kernfrage:** Welche Prüfpunkte stellen sicher, dass ein Schreiner- oder Innenausbauprojekt ohne Informationsverlust, teure Nacharbeiten oder Überraschungen durch den Betrieb läuft?
- **Aspekte & Schwerpunkte:**
  - **Phase 1 – Anfrage & Beratung:** Budgetrahmen geklärt? Kundenwünsche (Material, Oberfläche, Funktion, Termine) schriftlich fixiert? Machbarkeit grob geprüft?
  - **Phase 2 – Aufmaß & Planung (AV/CAD):** Baustellenbedingungen geprüft (Zugangswege/Treppenhaus, Strom, Feuchtigkeit, unebene Wände/Böden, Leitungen)? Freigabezeichnung vom Kunden unterschrieben?
  - **Phase 3 – Material & Einkauf:** Alle Sonderbeschläge, Platten und Kanten rechtzeitig bestellt? Liefertermine mit dem Produktionsstart abgeglichen?
  - **Phase 4 – Fertigung & Qualitätskontrolle:** Vollständige Stücklisten und CNC-Programme übergeben? Vorab-Zusammenbau / Funktionsprüfung in der Werkstatt erfolgt? Kommissionsweise gepackt (inkl. Montagematerial & Ersatzkanten/Pflegeset)?
  - **Phase 5 – Montage, Abnahme & Nachkalkulation:** Saubere Baustellenübergabe, gemeinsames Abnahmeprotokoll mit dem Kunden, Erfassung eventueller Regiearbeiten, zeitnahe Schlussrechnung und ehrliche Nachkalkulation (Soll/Ist-Stunden).

### 16. Organisation am digitalen Arbeitsplatz: Schluss mit Suchzeiten, Datei-Chaos und Zettelwirtschaft
- **Kernfrage:** Wie organisiert man seinen digitalen Arbeitsplatz in Büro und AV so, dass jeder Mitarbeiter jede Information (Pläne, E-Mails, Fotos, Stücklisten) in Sekunden findet – selbst wenn der Kollege im Urlaub oder krank ist?
- **Aspekte & Schwerpunkte:**
  - **Einheitliche Ordner- & Projektstruktur:** Warum jedes Projekt exakt gleich aufgebaut sein muss (Standard-Ordnervorlage für Anfrage, CAD-Daten, Kundenfreigabe, Baustellenfotos, Lieferanten-ABs) und klare Dateinamen (`JJJJ-MM-TT_Projektnummer_Dokumenttyp`) Gold wert sind.
  - **E-Mail-Flut bändigen:** Warum das persönliche E-Mail-Postfach kein Projektarchiv ist! Wie man Projekt-Mails sauber dem Auftrag zuordnet (ERP/DMS oder zentrale Projektablage), damit kein Wissen in Einzelpostfächern verschwindet.
  - **Digitale Notizen & Aufgaben statt Post-it-Friedhof:** Wie man Anrufe, Rückfragen und To-dos strukturiert erfasst (z. B. OneNote, Kanban-Board/Planner, ERP-Aufgaben), statt sie auf lose Zettel am Monitorrand zu kleben.
  - **Werkzeuge am PC beherrschen (Alltags-Hacks):** Fenster-Management auf 2–3 Bildschirmen, Textbausteine/Shortcuts für wiederkehrende Antworten, Vorlagen (Templates) im CAD und Office sauber pflegen.
  - **Der „Urlaubs-Test“:** Ist der digitale Arbeitsplatz so aufgeräumt, dass ein Kollege ein laufendes Projekt in 5 Minuten übernehmen kann, ohne dreimal im Urlaub anzurufen?

### 18. Was kostet es, NICHT zu entscheiden? (Der unsichtbare Preis des Aufschiebens)
- **Kernfrage:** Warum ist „Wir warten erst mal ab“ oder „Das entscheide ich später“ im Betriebsalltag oft die allerteuerste Entscheidung überhaupt?
- **Aspekte & Schwerpunkte:**
  - **Flaschenhals Chef / Projektleiter im Tagesgeschäft:**
    - Wenn die AV oder Werkstatt auf eine Freigabe, eine Materialentscheidung oder eine Klärung wartet: Projekte liegen halbfertig herum, Mitarbeiter müssen sich in denselben Auftrag dreimal neu eindenken (*Rüstzeit im Kopf!*), Material wird zu spät bestellt (Eilzuschläge oder Baustellen-Verzug).
  - **Aufgeschobene Grundsatz-Entscheidungen (Investitionen, Prozesse, Personal):**
    - *Software / Abläufe:* Man ärgert sich 3 Jahre lang über doppelte Datenpflege oder fehlende Schnittstellen, weil man die Entscheidung scheut – und verbrennt in dieser Zeit das Dreifache dessen, was die Lösung gekostet hätte.
    - *Unpassende Aufträge / schwierige Kunden oder Mitarbeiter:* Zu spät „Nein“ zu sagen kostet Nerven, Stimmung im Team und bares Geld.
  - **Psychologie dahinter:** Aus Angst vor einer *falschen* Entscheidung trifft man *gar keine* – und übersieht, dass der Status quo jeden einzelnen Tag Geld kostet (*Cost of Inaction*).
  - **Praxis-Regel für mehr Tempo:** Eine 80-%-Entscheidung *heute* (die man im Lauf korrigieren kann) ist im Handwerk fast immer wirtschaftlicher als eine 100-%-Entscheidung in sechs Monaten.

### 19. Vom Fachkräftemangel zum Verdrängungswettbewerb: Wenn KI Akademiker ins Handwerk treibt
- **Kernfrage:** Was passiert mit dem Schreiner- und Handwerksmarkt, wenn junge Menschen wegen KI vermehrt auf ein klassisches Büro-/Akademiker-Studium verzichten, ins Handwerk strömen und dort nicht nur als Mitarbeiter arbeiten, sondern neue, digital-affine Betriebe gründen?
- **Aspekte & Schwerpunkte:**
  - **Die Trendwende am Arbeitsmarkt:** KI übernimmt immer mehr klassische Einstiegs- und Wissensjobs (Büro, Verwaltung, Junior-Analysten, Programmierer, Recht, Marketing). Das Handwerk gilt plötzlich als „KI-sicherer Hafen“ mit echtem, sichtbarem Ergebnis.
  - **Folge 1 – Entspannung am Personalmarkt, aber neue Ansprüche:** Es kommen wieder mehr (und oft sehr gut gebildete, digital-affine) junge Leute und Quereinsteiger ins Handwerk. Diese erwarten aber moderne Prozesse, saubere digitale Werkzeuge und keine Zettelwirtschaft aus den 90ern.
  - **Folge 2 – Mehr Neugründungen & schärferer Wettbewerb um denselben Topf:** Ehemalige Studenten oder Quereinsteiger bleiben nicht alle Gesellen. Viele bringen BWL-, IT-, Marketing- und KI-Wissen mit, gründen eigene Betriebe (oder übernehmen bestehende) und kämpfen extrem professionell um denselben regionalen Kunden-Topf.
  - **Das Ende des „Selbstläufer-Marktes“:** Jahrelang hatten Handwerksbetriebe volle Auftragsbücher, einfach weil es zu wenig Betriebe gab („Kunde muss froh sein, wenn überhaupt jemand Zeit hat“). Wenn mehr Betriebe um das gleiche Marktvolumen konkurrieren, gewinnen nicht mehr alle automatisch.
  - **Was etablierte Betriebe jetzt tun müssen:**
    - *Effizienz & Durchlaufzeit:* Wer durch unklare Prozesse, hohe Fehlerquoten oder veraltete AV zu teuer oder zu langsam produziert, wird von schlank organisierten neuen Mitbewerbern überholt.
    - *Positionierung & Außenwirkung:* Professioneller Auftritt, schnelle Angebotserstellung, verlässliche Kommunikation.
    - *Kombination aus Tradition & Moderne:* Jahrzehntelange handwerkliche Erfahrung ist ein riesiger Vorsprung – aber nur, wenn sie mit modernen Prozessen und digitaler Klarheit kombiniert wird.

### 20. Warum Digitalisierung mit dem Software-Kauf erst beginnt (und der eigentliche Kostenblock ungeschulte Mitarbeiter sind)
- **Kernfrage:** Warum glauben viele Betriebe, mit der Unterschrift unter dem Kaufvertrag für ein ERP- oder CAD-System sei die Digitalisierung erledigt – und warum ist nicht die Lizenz das Teure, sondern Mitarbeiter, die das Werkzeug im Alltag nicht richtig bedienen können?
- **Aspekte & Schwerpunkte:**
  - **Der Irrglaube beim Einkauf:** Bei der Anschaffung wird um jeden Franken/Euro Lizenzgebühr verhandelt, aber bei Schulung, Einführung und Prozessanpassung wird gespart. Dabei ist der Kauf nur der Startschuss (wie wenn man eine CNC kauft und niemanden hat, der sie programmieren kann).
  - **Was wirklich teuer ist (Die versteckten Kosten ungeschulter Mitarbeiter):**
    - *Zeitverlust & Frust:* Mitarbeiter klicken sich unsicher durch Menüs, brauchen dreimal so lange oder bauen sich aus Hilflosigkeit wieder eigene Excel-Listen und Schatten-Abläufe drumherum.
    - *Folgefehler im System:* Wer das Programm nicht versteht, pflegt Daten falsch ein, legt Artikel doppelt an oder überspringt Pflichtfelder – was die gesamte Nachkalkulation und Übergabe in die Werkstatt zerschießt.
    - *Ungenutztes Potenzial:* Man bezahlt 100 % einer mächtigen Software, nutzt aber im Alltag nur 15 % davon wie eine teure Schreibmaschine.
  - **Wie es richtig geht:** Schulung ist kein einmaliger Tag bei der Installation, sondern ein laufender Prozess (Nachschulungen nach 3–6 Monaten, interne Key-User aufbauen, kurze Video-/Klickanleitungen für wiederkehrende Abläufe im Betrieb festhalten).

### 21. Das „Interne Kunden-Prinzip“ (Kaizen / Lean Management): Warum jeder für seinen nächsten Schnittstellen-Partner arbeiten sollte
- **Fachbegriffe (Deutsch & Japanisch):**
  - **Deutscher Fachbegriff:** **Internes Kunden-Lieferanten-Prinzip** (oder **Prinzip des internen Kunden**: *„Der nächste Prozessschritt ist dein Kunde“*) aus dem **Lean Management / Kaizen**. Ergänzend dazu: **Vorausschauende Arbeitsvorbereitung / Rüstoptimierung** (*Dandori*) und **vorausschauendes Mitdenken für den Nächsten** (*Kikubari*).
  - **Japanischer Ursprung:** *Ato-kōtei wa o-kyaku-sama* (後工程はお客様 – geprägt im Toyota-Produktionssystem) sowie *Jidoka* (keinen Fehler an die nächste Station weitergeben).
- **Kernfrage:** Wie verändert sich der Alltag in einer Schreinerei, wenn jede Abteilung (Verkauf $\rightarrow$ AV $\rightarrow$ Zuschnitt/CNC $\rightarrow$ Bankraum $\rightarrow$ Montage) den jeweils nächsten Kollegen als ihren wichtigsten „Kunden“ betrachtet und alles so übergibt, dass dieser es maximal einfach hat?
- **Aspekte & Schwerpunkte:**
  - **Schluss mit dem „Über-den-Zaun-Werfen“:** Oft denkt jeder nur bis zu seiner eigenen Tischkante (*„Hauptsache mein CAD-Plan ist fertig, den Rest soll die Werkstatt schauen“* oder *„Hauptsache die Teile liegen auf der Palette, wie der Monteur das einbaut, ist sein Problem“*).
  - **Praxis-Beispiele an den Schnittstellen der Schreinerei:**
    - *Verkauf an AV:* Alle Kundenwünsche, Maße und Sonderdetails sind sauber dokumentiert – die AV muss nicht erst fünfmal nachfragen.
    - *AV an Werkstatt:* Zeichnungen, Stücklisten und CNC-Programme sind so klar und vollständig aufbereitet, dass an der Maschine und im Bankraum null Such- oder Rückfragezeit entsteht.
    - *Werkstatt an Montage:* Kommissionswagen und Lieferwagen sind in exakt der Reihenfolge gepackt, wie auf der Baustelle abgeladen und montiert wird – inklusive aller Beschläge, Schrauben, Pläne und Kleinteile.
    - *Montage an Büro (Abrechnung):* Abnahmeprotokoll, Fotos und eventuelle Regiearbeiten/Nachträge kommen sauber zurück, damit die Rechnung in 5 Minuten rausgehen kann.
  - **Der wirtschaftliche Hebel:** Wenn jeder an seiner Schnittstelle 10 Minuten mehr in eine perfekte Übergabe investiert, spart der nachfolgende Kollege 60 Minuten Such-, Rückfrage- und Nacharbeitszeit.

### 22. Was kostet eine Unterbrechung? (Der „Sägeblatt-Effekt“ im Kopf)
- **Kernfrage:** Warum dauert eine „kurze Frage von 2 Minuten“ in der Arbeitsvorbereitung, am CAD oder in der Werkstatt in Wahrheit 15 bis 20 Minuten – und wie schützt man seinen Betrieb vor dem permanenten Rüstzeit-Verlust im Kopf?
- **Aspekte & Schwerpunkte:**
  - **Die Wissenschaft & Realität dahinter (Rüstzeit im Kopf):** Wenn ein Schreiner an der Maschine für 2 Minuten ein anderes Profil fräsen soll, weiß jeder: Maschine umrüsten dauert 20 Minuten, das macht man nicht zwischendurch! Aber beim Denken (in der AV, Kalkulation oder komplexen Konstruktion) glauben alle, man könne jederzeit kurz reinrufen: *„Hast du mal kurz 2 Minuten?“*
  - **Die Rechnung einer einzigen Unterbrechung:**
    - 2 Minuten das eigentliche Gespräch / Telefonat / E-Mail-Popup.
    - 10–15 Minuten mentale Wiedereinarbeitungszeit (*„Wo war ich gerade in der Stückliste? Welches Maß hatte ich im Kopf? Welchen Beschlag wollte ich prüfen?“*).
    - **Höhere Fehlerquote:** Die meisten Maß-, Bestell- und Konstruktionsfehler passieren exakt in dem Moment, in dem man nach einer Unterbrechung wieder ansetzt und einen gedanklichen Schritt überspringt.
  - **Hochrechnung auf den Betrieb:** 5 Mitarbeiter in Büro/AV $\times$ nur 6 Unterbrechungen am Tag $\times$ 10 Minuten Rüstzeitverlust = **5 Stunden verlorene hochbezahlte Facharbeitszeit pro Tag** (über 1.000 Stunden im Jahr!), ohne dass ein einziges Möbelstück mehr gezeichnet wurde.
  - **Praktische Lösungen für den Schreineralltag:**
    - *Feste Fokus- & Rückfragezeiten:* Statt wegen jeder Kleinigkeit sofort ins Büro zu laufen oder anzurufen, werden Fragen gesammelt und zu festen Zeiten geklärt (außer bei echtem Maschinenstillstand).
    - *Bessere Vorbereitung (Schnittstellen-Prinzip):* Die meisten Unterbrechungen in der AV kommen aus der Werkstatt oder von der Baustelle, weil auf den Plänen Infos fehlen – saubere Pläne halbieren die Rückfragen automatisch.
    - *Benachrichtigungen ausschalten:* E-Mail-Programm und WhatsApp während der konzentrierten CAD-/Kalkulationsarbeit schließen statt bei jedem „Pling“ aus dem Konzept gerissen zu werden.

### 23. Passwort-Manager im Betrieb: Schluss mit Post-its am Monitor und „Wer hat den Login für den Lieferanten-Shop?“
- **Kernfrage:** Warum kosten Zettelwirtschaft bei Passwörtern, im Browser gespeicherte Logins und „Passwort vergessen“-Klicks im Betriebsalltag jeden Tag Zeit und Nerven – und wie löst ein Passwort-Manager für Teams das Problem in einer Stunde?
- **Aspekte & Schwerpunkte:**
  - **Die Realität in vielen Büros & Werkstätten:**
    - Das Passwort für den Beschlaghändler-Shop (Häfele, OPO Oeschger, Koch, Würth etc.) klebt als Post-it unter der Tastatur oder steht in einer ungeschützten `Passwörter.xlsx` auf dem Server.
    - Ein Mitarbeiter ist im Urlaub und der Kollege kommt nicht ins Portal, weil der Login nur lokal im Chrome-Browser gespeichert war (oder der 2-Faktor-Code aufs private Handy des Kollegen geht).
    - Überall wird dasselbe unsichere Standard-Passwort (`Schreinerei2024!`) verwendet – ein riesiges Sicherheitsrisiko.
  - **Was ein Team-Passwort-Manager (z. B. Bitwarden, 1Password, Keeper, Proton Pass) im Alltag verändert:**
    - *Geteilte Tresore (Vaults):* Ein Tresor für „Einkauf & Lieferanten-Shops“ (für AV und Büro), einer für „Werkstatt/Maschinen-Portale“ und ein streng geschützter für „Geschäftsleitung / Finanzen / Verwaltung“.
    - *Null Suchzeit:* 1-Klick-Login am PC und auf dem Tablet/Smartphone auf der Baustelle – inklusive integrierter 2-Faktor-Codes (TOTP), sodass niemand mehr aufs Handy des Chefs warten muss.
    - *Sauberes Onboarding & Offboarding:* Neuer Mitarbeiter startet $\rightarrow$ in 2 Minuten hat er Zugriff auf alle relevanten Shops. Mitarbeiter verlässt den Betrieb $\rightarrow$ 1 Klick entzieht die Zugriffe, ohne dass man 40 Passwörter manuell kennen oder weitergeben musste.

---

## Erledigte Themen (Archiv)

- **2026-12-14:** *Was kostet ein eigener Server wirklich? Eine ehrliche 5-Jahres-Rechnung für Schreinereien* (`src/content/blog/was-kostet-ein-server-schreinerei.md` – ehem. Idee 10)
- **2026-12-07:** *Kostenblock oder echte Investition? Wann sich Digitalisierung in der Schreinerei rechnet* (`src/content/blog/investitionsrechnung-digitalisierung-schreinerei.md` – ehem. Idee 9)
- **2026-11-30:** *Was ein Fehler wirklich kostet: Die 1-10-100-Regel in der Schreinerei* (`src/content/blog/was-kostet-ein-fehler-schreinerei.md` – ehem. Idee 17)
- **2026-11-23:** *Volle Auftragsbücher, magerer Gewinn: 5 versteckte Geldfresser im Schreineralltag* (`src/content/blog/versteckte-geldfresser-schreinerei.md` – ehem. Idee 15)
- **2026-11-16:** *Von der Datenpflege zur echten Kennzahl: Warum Zahlen kein Holz hobeln, aber zeigen, wo das Geld bleibt* (`src/content/blog/kennzahlen-schreinerei.md`, ehem. Idee 14)
