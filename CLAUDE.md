# KI-Impact Group – Projektregeln

> Letzte Review: 2026-10-13 · Bei jedem "deploy" prüfen, ob der Block **Aktuelle Events** noch stimmt.

## Workflow
- Änderungen immer direkt in `index.html` im Projektordner speichern
- **Aktiver Branch: `dev`** — Pushes gehen nach `dev`, NICHT nach `main`
- `dev`-Branch ist privat / nicht live — GitHub Pages deployed nur von `main`
- **Iterieren:** Claude editiert → `git commit + push → dev` (kein Live-Update)
- **Vorschau:** Mark macht `git pull` im Terminal, dann `file:///Users/finnern/Documents/ki-impact/index.html` (Clone liegt seit Okt 2026 unter `~/Documents/ki-impact`)
- **Live schalten:** Mark sagt "deploy" → Claude merged `dev` → `main` → Seite geht live
- **Nie nach `main` pushen ohne explizites "deploy"** von Mark

## Seitenstruktur (Reihenfolge einhalten!)
1. **KI-Impact Highlight #1** – das nächste eigene KI-Impact-Event (siehe Aktuelle Events)
2. **KI-Impact Highlight #2** – optional: das übernächste eigene Event, sobald bestätigt
3. **Make it in Schramberg** – lokale Schramberg-Events
4. **Mario Herger** – direkt nach Make it in Schramberg
5. **Eigene Angebote & Training** – n8n / IHK Kurs
6. **Nächste Veranstaltungen** – zeitnah bevorstehende regionale Events
7. **Innovation in der Region & BW** – BW-weite Events und Jahresformate

## Aktuelle Events (einziger Block, der sich laufend ändert — Stand: 2026-11-19)
- **Aktueller Modus: Herbst 2026** — Highlight #1 above the fold ist die **KI-Werkstatt** (IFC Tuttlingen × KI-Impact, Start Frühjahr 2027, Termin folgt; mailto mark@finnern.com, Subject "KI-Werkstatt: mein Thema"). Danach folgt direkt das **Make-it-in-Schramberg-Highlight „KI außer Kontrolle?“**. Quantencomputing steht ausschließlich in „The Future’s Past“; kein Rückblick-Highlight mehr auf der Startseite.
- KI-Werkstatt hat eine eigene Seite `/werkstatt/` (werkstatt/index.html); Startseite verlinkt dorthin. Keine Nennung von Make it in Schramberg / Wirtschaftsförderung auf der Werkstatt-Seite, solange deren Zusage fehlt.
- Werkstatt-Ablauf (Stand 10.11., Meeting mit IFC): Vorlesungsbeginn HFU SoSe 2027 am 15.03.; Studierende wählen in den ersten zwei Wochen ihre Kurse und bekommen für die Werkstatt Leistungspunkte → Vorstellung bei den Studierenden Ende März (Karfreitag 26.03.!) → Halbtag 1 im April → dazwischen 1–2 Wochen gemeinsames Weiterbauen → Halbtag 2 (Ergebnisse teilen). Mindestens zwei Betriebe nötig. Keine Themen mit personenbezogenen Daten (z. B. HR). Abschlussarbeit nur Bonus, nicht Ziel. Konkrete Termine noch offen.
- Make-it-in-Schramberg-Highlight: „KI außer Kontrolle?“ am **3. Dezember 2026, 18:30 Uhr, online**, mit **Clemens Ackerl (ITAS/KIT)**. Anmeldung https://eveeno.com/134192641, Quelle https://www.makeitinschramberg.de/templateva2. Highlight-Anker `#ki-kontrolle`, Kalenderkarte `#ki-kontrolle-termin`, Kurzlink /ki-kontrolle. Offizieller Flyer `ki-ausser-kontrolle-dezember-2026.jpg`. Alternative Anmeldung per E-Mail an wirtschaftsfoerderung@schramberg.de.
- Timeline: KI-Werkstatt (Frühjahr 2027, Termin folgt) → laufendes Innovation Lab SBH #13 (bis 3.12., Kick-off vorbei) → KI außer Kontrolle? 3.12. (FRENI, Hightech Summit, CyberChampions vorbei und entfernt) Vergangene Novembertermine entfernt. 2027: LEARNTEC 2.–4.2. → IoT Community 16.3. → LogiMAT 16.–18.3. → KI-READY Summit 9.–10.6. → Käpsele 1.7.
- Make it in Schramberg „Cybersecurity in Unternehmen“: **16. Dezember 2026, 18:30–20:30**, Schramberg, Ort noch offen, Speaker Andreas Behncke (Dürr). Anmeldung https://eveeno.com/324294571 (aus lnkd.in/et3_JdcY aufgelöst). Kalenderkarte `#cybersecurity-termin`, Flyer `cybersecurity-dezember-2026.jpg`. Nach dem 3.12. wird das MiiS-Highlight von „KI außer Kontrolle?“ auf dieses Event umgestellt; Ort nachtragen, sobald bekannt.
- Quantencomputing (30.09.) ist in history.html (`#quantencomputing`, mit SB-Artikel + 2 LinkedIn-Posts); Kurzlink /quant zeigt dorthin.
- Sommerpause-Karte und sommerpause.png sind raus (Datei bleibt im Repo, nicht verlinkt). og:image vorerst ki-impact-logo-banner.png — durch Werkstatt-Motiv ersetzen, sobald vorhanden.
- IHK n8n-Kurs (DIGIPAG): Start 22.09. hat nicht stattgefunden — Karte ist raus. Erst wieder eintragen, wenn Mark einen bestätigten neuen Starttermin nennt.
- Zusatzquelle für Event-Recherche: KI-READY Event-Radar von Thomas Link, https://events.kiready.eu/events/region/baden-wuerttemberg/ — Einträge immer auf der Veranstalterseite gegenprüfen (z. B. IPA-Datum war dort richtig, Flyer falsch).
- Neue Highlights: Mark nennt Event + Datum + Anmeldelink — nie selbst recherchieren und ungeprüft eintragen

## URLs – nur diese verwenden (nie abändern!)
- IHK n8n Kurs: `https://ihkakademie.de/DIGIPAG`
- IPAI Heilbronn: `https://ip.ai/en/`
- Innovationspark Horb: `https://innovationsparkhorb.de/`
- St. Georgen: `https://www.st-georgen.de/wirtschaft-bauen-und-wohnen/wirtschaftsstandort`

## Regeln für Events
- **Nur verifizierte Events** mit bestätigten Daten eintragen
- Keine URLs erfinden oder aus dem Gedächtnis ergänzen — immer suchen und bestätigen
- Bei unklaren Terminen: "Termin 2026 noch offen" schreiben, Link zur Eventseite setzen
- Vergangene Events entfernen sobald das Datum überschritten ist (gilt auch für Highlights und Checklisten-Einträge)
- **Kalender-Button**: Jede Karte mit festem Datum bekommt am `<div class="tline …">` die Attribute `data-cal-start` (`2026-11-12T17:00` oder ganztägig `2026-11-12`), optional `data-cal-end`, `data-cal-loc` (volle Adresse von der Veranstalterseite), `data-cal-org` (Veranstalter) und `data-cal-title`. Das JS baut daraus „In meinen Kalender (.ics)“ und einen Google-Kalender-Link. Ohne Ende wird mit 3 h gerechnet. Bei „Termin folgt“ keine Attribute setzen.
- **Make it in Schramberg-Events**: immer Logo `make-it-in-schramberg-logo.png` mit `tline-img-flex` einbinden (Pattern siehe bestehende MiiS-Karten)

## Design
- Farbschema: `#2c3e50` (dunkel), `#ffd700` (gold), `#e67e22` (orange), `#fffef7` (hintergrund)
- Tag-Farben: `.tag-red` = sofort/diese Woche, `.tag-blue` = bestätigter Termin, `.tag-green` = bestätigt Sommer+, `.tag-orange` = KI-Impact eigene Events
- Keine externen CSS-Frameworks — alles inline im `<style>`-Block

## Checkliste vor jedem Commit (nie weglassen!)
- [ ] Alle Anmelde-mailto-Links für **aktuelle** Events vorhanden (Liste siehe Aktuelle Events)
- [ ] Jeder mailto-Link hat `subject=` UND `body=` mit Name/Unternehmen/Telefon-Felder
- [ ] Highlight #1 und #2 entsprechen dem Block Aktuelle Events
- [ ] Falls n8n-Karte drin: IHK-Link zeigt auf https://ihkakademie.de/DIGIPAG
- [ ] Keine erfundenen URLs — alle geprüft
- [ ] Kein Event mit überschrittenem Datum mehr auf der Seite
- [ ] `git diff HEAD` vor dem Commit lesen und prüfen
