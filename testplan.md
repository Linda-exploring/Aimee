# Testplan Radwerk-Website (1. Ausbaustufe)

Quelle: Akzeptanzkriterien in [PRD.md](PRD.md) (Entwurf, von Merle freizugeben).

**Ergebnis:** ☐ offen · ✅ bestanden · ❌ nicht bestanden (mit Notiz)

**Vorbereitung:** `index.html` im Browser öffnen. Für „Handy" entweder das echte Smartphone nehmen (Datei per Link/Server erreichbar machen) oder im Desktop-Browser mit F12 → Gerätesymbol (Responsive-Modus, z. B. 375 px Breite).

## Gestaltung

| Nr. | Kriterium | So prüfe ich es (Desktop) | So prüfe ich es (Handy) | Ergebnis |
|---|---|---|---|---|
| G1 | Website wirkt modern und frisch; Merle hat das Design freigegeben | Startseite ansehen, Eindruck notieren. Merle zeigen und ihre Freigabe festhalten (Datum, Name). | Gleiche Ansicht auf dem Handy zeigen; wirkt sie auch dort modern, ohne abgeschnittene oder überlappende Elemente? | ☐ |
| G2 | Marke „Das nette Radwerk" mit lokalem Bezug erkennbar | Logo und Name in der Kopfzeile prüfen. Lokale Texte (z. B. „Viele haben hier schon als Kinder ihr Rad aufgepumpt"), Team- und Standortangaben suchen. | Logo und Name oben sichtbar und lesbar; lokaler Abschnitt ohne Scrollen nach rechts erreichbar. | ☐ |
| G3 | Nutzbar auf Smartphone, Tablet und Desktop | Fenster auf ca. 1280 px, 768 px und 375 px ziehen. Kein horizontales Scrollen, Text lesbar, Bilder verzerrungsfrei. | Echtes Handy im Hoch- und Querformat: Menü-Knopf (Hamburger) öffnet/schließt die Navigation, Knöpfe mit dem Daumen gut treffbar, Text ohne Zoomen lesbar. Tablet: Responsive-Modus 768 px oder echtes Tablet. | ✅ Notiz: Bei 400 px war das offene Menü schlecht ausgerichtet (ungleiche Zeilen, Shop-Button nicht volle Breite). Korrektur in index.html eingebaut und nachgeprüft. |

## Inhalte und Umfang

| Nr. | Kriterium | So prüfe ich es (Desktop) | So prüfe ich es (Handy) | Ergebnis |
|---|---|---|---|---|
| I1 | Eigene B2B-Unterseite, von der Startseite erreichbar | Auf der Startseite „Für Unternehmen" in der Navigation und den Teaser „Dienstradleasing für Ihr Team" anklicken; B2B-Bereich öffnet sich. Über „Start" zurück. | Menü-Knopf antippen → „Für Unternehmen" antippen; Teaser auf der Startseite antippen. Zurück zur Startseite funktioniert. | ☐ |
| I2 | B2B behandelt Dienstradleasing, Kostenrahmen, Wartung | B2B-Bereich lesen; alle drei Themen müssen jeweils einen eigenen erkennbaren Abschnitt haben. | Alle drei Abschnitte scrollen und lesen; Tabellen/Karten sind nicht abgeschnitten. | ☐ |
| I3 | Keine festen Preise, nur Kostenrahmen | B2B-Text nach „€", Zahlen und „ab …" durchsuchen (Strg+F). Es dürfen nur Spannen/Rahmen stehen. | Gleiche Sichtprüfung auf dem Handy. | ☐ |
| I4 | Spricht Firmen, Kliniken, Kommunen an | Alle drei Gruppen werden namentlich angesprochen (Strg+F: „Firmen", „Klinik", „Kommun"). | Gleiche Sichtprüfung. | ☐ |
| I5 | Kontaktweg für B2B-Anfragen (Formular oder E-Mail) | Formular mit Testdaten ausfüllen und absenden. Leer absenden: Fehlermeldungen erscheinen. Ungültige E-Mail: Fehlermeldung. E-Mail-Link öffnet das Mailprogramm. | Formularfelder öffnen die passende Tastatur (E-Mail, Telefon), Felder werden nicht von der Tastatur verdeckt, Absenden-Knopf erreichbar, Fehlermeldungen sichtbar. | ☐ |
| I6 | Spricht auch Privatkundschaft an | Startseite: Angebote für Privatkunden (Räder, Werkstatt, Beratung) und Shop-Knopf vorhanden. | Gleiche Sichtprüfung; Shop-Knopf auch im Handy-Menü erreichbar. | ☐ |

## Bestehendes bleibt erhalten

| Nr. | Kriterium | So prüfe ich es (Desktop) | So prüfe ich es (Handy) | Ergebnis |
|---|---|---|---|---|
| B1 | B2C-Shop erreichbar und funktioniert wie bisher | Alle Shop-Knöpfe (Kopfzeile, Startseite) anklicken: richtiges Ziel öffnet sich. Im Shop eine Bestellung bis vor dem Bezahlen durchspielen. (Hinweis: Link zeigt derzeit auf eine Beispiel-Adresse `shop.radwerk-mitte.example`; echte URL vor Abnahme eintragen.) | Shop-Link mobil antippen; Shop lädt und lässt sich bedienen. | ☐<br>ist nicht  da |
| B2 | Bisherige Funktionen/Inhalte weiterhin vorhanden | Altseite und neue Seite nebeneinander legen, Liste der Inhalte (Öffnungszeiten, Adresse, Telefon, Leistungen …) abhaken. Fehlendes bewusst entfallen? Dann notieren. | Telefonnummer antippen startet Anruf, Adresse/Karte öffnet Karten-App, Öffnungszeiten lesbar. | ☐<br<br>ok |
|    |                                                  |                                                                                                                                                                      |                                                                                               |     |

## Projektrahmen

| Nr. | Kriterium | So prüfe ich es | Ergebnis |
|---|---|---|---|
| P1 | Kosten überschreiten 6.000 € nicht | Abgerechnete Stunden und Auslagen summieren und mit dem Budget vergleichen. | ☐ |
| P2 | Website bis Ende Q1 abgeschlossen | Datum der Fertigstellung mit 31.03. vergleichen. | ✅ |
| P3 | Merle hat Abnahme (mit ihrem Vater) schriftlich bestätigt | Schriftliche Bestätigung (E-Mail/Unterschrift) liegt vor und wird abgelegt. | ☐ |

## Zusätzliche Prüfungen (Qualität, nicht im PRD)

Diese Punkte sind Vorschläge, damit die Handy-Tests aussagekräftig sind.

| Nr. | Prüfung | So prüfe ich es | Ergebnis |
|---|---|---|---|
| Z1 | Browser | Aktuelle Versionen von Chrome, Firefox, Edge testen; mobil Safari (iPhone) und Chrome (Android). | ☐ |
| Z2 | Tastatur | Mit Tab durch die Seite gehen: Fokus sichtbar, „Zum Inhalt springen" funktioniert, Menü per Tastatur bedienbar. | ☐ |
| Z3 | Ladezeit mobil | Im Responsive-Modus (F12 → Netzwerk → „Schnelles 4G") neu laden; Seite ist in wenigen Sekunden nutzbar. | ☐ |
| Z4 | Bilder | Alle Bilder laden, haben einen Alternativtext und sind mobil nicht zu groß. | ☐ |

## Nicht Teil der Abnahme

Erfolgsmessung (B2B-Anfragen, Neukunden, Bestellungen) erfolgt 6 Monate nach Abschluss und wird hier nicht getestet.
