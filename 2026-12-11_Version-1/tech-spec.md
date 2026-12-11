# Tech-Spec: Website-Erneuerung Radwerk (1. Ausbaustufe)

Quelle: [PRD.md](PRD.md)

## 1. Ziel und Rahmen

Statische Website für „Das nette Radwerk" mit Startseite für Privatkundschaft (B2C) und einer B2B-Unterseite (Dienstradleasing, Kostenrahmen, Wartung). Technische Vorgabe: **reines HTML, CSS und JavaScript in genau einer Datei `index.html`. Kein Build-Schritt, kein Backend.**

Rahmen aus dem PRD: Budget 6.000 €, Abschluss Ende Q1, Abnahme durch Merle.

## 2. Technik

| Punkt | Entscheidung |
|---|---|
| Sprachen | HTML5, CSS3, Vanilla-JavaScript (ES2020, ohne Module-Bundler) |
| Build | keiner; Dateien werden direkt ausgeliefert |
| Abhängigkeiten | keine Frameworks, keine npm-Pakete, keine CDN-Skripte |
| Hosting | beliebiger statischer Webspace (offen, siehe Abschnitt 6) |
| Browser | aktuelle Versionen von Chrome, Edge, Firefox, Safari (iOS/Android inklusive) |
| Schriften | System-Schriften (kein Google-Fonts-Abruf, wegen DSGVO) |
| Bilder | Inline-SVG für Logo und Icons; Fotos sparsam, als Base64 eingebettet |
| Kontakt | `mailto:`-Link und Telefonnummer; kein Formular-Backend |
| B2C-Shop | externes Tool, wird nur verlinkt, nicht eingebunden |

## 3. Aufbau

Alles liegt in einer `index.html`. Die „B2B-Unterseite" ist ein eigener Bereich im selben Dokument und wird über den URL-Hash erreicht.

```
index.html
├─ <header>   Logo „Das nette Radwerk", Navigation, Link zum Shop
├─ <main>
│  ├─ #start   (Standardansicht)  Hero, Angebot für Privatkunden, lokaler Bezug, Kontakt/Standort
│  └─ #b2b     (Ansicht)          Dienstradleasing, Kostenrahmen, Wartung, Zielgruppen, B2B-Kontakt
└─ <footer>   Kontakt, Impressum, Datenschutz
```

### Navigation (Hash-Routing)

- `#start` oder leerer Hash zeigt die Startseite, `#b2b` die B2B-Ansicht.
- Ein kleines Skript schaltet per `hashchange` das Attribut `hidden` der beiden Ansichten um und setzt den Fokus auf die Überschrift der aktiven Ansicht.
- Ohne JavaScript sind beide Ansichten untereinander sichtbar (Fallback), die Links springen zu den Ankern.
- Der Zurück-Button des Browsers funktioniert, ohne eigene History-Verwaltung.

## 4. Dateien

Die Website besteht aus **einer einzigen Datei**:

```
Aimee/
├─ index.html     HTML, <style> und <script> in einem Dokument
├─ PRD.md
├─ tech-spec.md
└─ protokoll.md
```

- Kein `assets/`-Ordner, keine `.css`- oder `.js`-Dateien.
- Fotos nur wenige und klein; Dateigröße im Blick behalten (Richtwert < 1 MB).
- Fremdinhalte nur als einfache Links (z. B. B2C-Shop), nie als nachgeladene Skripte.

## 5. Regeln

### Inhalt und Recht (aus PRD)

- **Keine festen Preise** auf der B2B-Ansicht, nur Kostenrahmen.
- B2B-Ansicht spricht Firmen, Kliniken und Kommunen an und behandelt Dienstradleasing, Kostenrahmen, Wartungsangebote.
- Jede Ansicht bietet einen Kontaktweg; B2B hat einen eigenen Kontaktweg für Anfragen.
- Der B2C-Shop ist von Kopfzeile und Startseite aus verlinkt und bleibt unverändert.
- Keine Anbindung an interne Systeme (Bestellung, CRM), kein Backend.
- Markenauftritt „Das nette Radwerk" mit lokalem Bezug bleibt erhalten; Ton: freundlich, nahbar.
- Bestehende Inhalte und Funktionen werden vor dem Umbau erfasst und nur bewusst entfernt.

### Code

- Semantisches HTML (`header`, `nav`, `main`, `section`, `footer`), genau ein `<h1>` pro Ansicht.
- CSS mit Custom Properties (`--farbe-…`, `--abstand-…`) für Farben, Abstände, Schriften; Klassennamen auf Deutsch oder Englisch, aber einheitlich.
- Mobile-first, Breakpoints für Tablet und Desktop; kein horizontales Scrollen ab 320 px Breite.
- JavaScript nur für Navigation und Menü auf Mobilgeräten; keine Inline-Event-Handler.
- Ein `<style>`-Block im `<head>`, ein `<script>`-Block am Ende des `<body>`.
- Kommentare im Code auf Deutsch (CLAUDE.md).

### Qualität

- Barrierefreiheit: Kontrast mindestens WCAG AA, Tastaturbedienung, sichtbarer Fokus, `alt`-Texte, `lang="de"`.
- Performance: Gesamtgröße der Datei möglichst unter 1 MB, keine Fremdskripte.
- SEO-Grundlagen: `title`, `meta description`, Open-Graph-Tags, lokale Struktur-Daten (`LocalBusiness`) optional.
- Datenschutz: keine Tracker, keine Cookies ohne Einwilligung; Erfolgsmessung (B2B-Anfragen) erfolgt nicht über Skripte, solange nichts anderes entschieden ist.

### Prozess

- Änderungen per Git, kurze aussagekräftige Commit-Nachrichten.
- `.env`, `node_modules/`, `Thumbs.db` werden nicht committet.
- Abnahme der Akzeptanzkriterien aus dem PRD durch Merle; Prüfung auf Smartphone, Tablet, Desktop.

## 6. Offene Fragen

Übernommen aus dem PRD (technisch relevante zuerst):

1. **Pflege nach dem Launch:** Wer pflegt die Website? Änderungen werden direkt im Quelltext der einen HTML-Datei gemacht; ist das für die pflegende Person machbar?
2. **Inhalt der B2B-Unterseite:** Welche konkreten Inhalte, Kostenrahmen und Wartungsangebote? Wie wird Wartung im Jobleasing dargestellt?
3. **Rolle von KI auf der Website:** Welche Erwartungen gibt es? Ohne Backend ist keine KI-Funktion (Chat, Beratung) möglich, höchstens ein statischer Hinweis.
4. **Spätere Anbindung an Bestellung und CRM:** Soll die Architektur das schon vorbereiten (z. B. Formularfelder)?
5. **Abnahmekriterien:** Müssen vor Projektabschluss schriftlich vereinbart werden; der Entwurf im PRD braucht Merles Freigabe.
6. **Umsatzziel:** 5 % oder 10–20 %? (beeinflusst Umfang weiterer Stufen, nicht die Technik der 1. Stufe)
7. **Purpose, Vision, Mission:** Werden sie gebraucht? Laut PRD nicht Teil dieses Projekts.
8. **Personengebundenes Wissen:** Wie wird es weitergegeben (Dokumentation der Website, Übergabe)?

Zusätzlich aus der Tech-Spec:

9. **Eine Datei vs. B2B-„Unterseite":** Ist es für Merle in Ordnung, dass die B2B-Unterseite ein Hash-Bereich (`/#b2b`) in der `index.html` ist und keine eigene URL-Datei? Das hat Auswirkungen auf SEO und Verlinkung.
10. **Hosting und Domain:** Wo läuft die Seite aktuell, was darf sich ändern, und wie wird die Seite veröffentlicht (FTP, Git)?
11. **Kontaktweg:** `mailto:` und Telefon sind eingeplant. Reicht das für B2B-Anfragen? Ein Formular bräuchte einen externen Dienst und hat Datenschutzfolgen.
12. **Bestehende Website:** Welche Inhalte und Funktionen gibt es heute (Bestandsaufnahme), und was entfällt bewusst?
13. **Shop-Link:** URL des B2C-Shops, und soll er im selben oder neuen Tab öffnen?
14. **Rechtstexte:** Liegen Impressum und Datenschutzerklärung vor, oder müssen sie erstellt werden?
15. **Material:** Gibt es Logo, Farben, Fotos und Texte, oder müssen sie im Budget erstellt werden?
16. **Erfolgsmessung:** Soll sie über Webanalyse laufen (Einwilligung nötig) oder nur über gezählte Anfragen?
