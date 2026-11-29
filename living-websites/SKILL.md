---
name: living-websites
description: Munirs Maßstab für Websites, Landingpages und Web-Oberflächen, entwickelt am Projekt Antritt (Azubi-Workshops). Lebendig statt statisch, drückbare Knöpfe, Bewegung mit Sinn, Logo mit Bedeutung, psychologisch geprüfte Texte, harter Prüfablauf. Verwenden, sobald Munir eine Website oder Seite baut, umgestaltet, verbessert oder prüfen lässt. Die Regeln des jeweiligen Projekts (CLAUDE.md) gehen immer vor.
---

# Lebendige Webseiten nach dem Antritt-Maßstab

*Abgeschlossen am 25.11.2026. Der Skill gibt anderen Projekten Ideen und Struktur mit. Nur auf Munirs ausdrücklichen Wunsch ändern.*

Dieser Skill beschreibt, **wie** Munir Websites gebaut haben möchte. Er stammt aus dem Projekt
Antritt (Azubi-Workshops), das Munir als gelungen
bezeichnet hat („viel viel besser, sehr sehr gut“). Übernommen wird die **Methode und der
Qualitätsmaßstab**, nicht das Aussehen von Antritt.

## 0. Vorrang: zuerst die Projektregeln lesen

1. Die `CLAUDE.md` und `NAECHSTER-SCHRITT.md` des aktuellen Projekts lesen. **Sie gewinnen bei jedem Widerspruch.**
2. Farben, Logo, Schrift und Texte von Antritt **nicht** übernehmen. Jedes Projekt hat seine eigene Marke.
3. Die Bewegungsstärke an das Produkt anpassen und vorher sagen, wie stark:
   - Verkaufsseite, Angebot, junge Zielgruppe: viel Bewegung (Stufe wie Antritt).
   - Sensible Inhalte, Berichte, Vertrauensprodukte (zum Beispiel Chat-Befund): ruhig, wenig Bewegung. Dort steht das ausdrücklich in der CLAUDE.md.
   - Lernwerkzeuge (zum Beispiel Jura-Lernakte): Bedienung zuerst, Bewegung nur als Rückmeldung.
4. Widerspricht etwas aus diesem Skill einer Projektregel: die Projektregel befolgen und den Widerspruch **vorher** in einem Satz nennen.

## 1. Arbeitsweise mit Munir

- **Bedenken vor der Ausführung nennen**, nicht hinterher. Bleibt er bei seinem Auftrag, vollständig ausführen.
- Fokus statt Überforderung: **immer genau einen nächsten Schritt** nennen, Erledigtes sichtbar abhaken, keine langen gleichrangigen Listen.
- Gestaltung entscheidet er nach Augenschein: **Varianten zum Umschalten zeigen** (ein kleiner Umschalter auf der echten Seite), nicht beschreiben. Nach der Wahl den Umschalter entfernen.
- Nach jeder Runde: **alles neu prüfen** (Abschnitt 8) und eine kurze **Liste mit weiterem Verbesserungspotenzial**, nach Wirkung sortiert.
- Übergabe für neue Fenster pflegen: `CLAUDE.md` (für Claude) und `NAECHSTER-SCHRITT.md` (für Munir) im Projektordner, nach jeder Runde aktualisieren.
- Nichts veröffentlichen, kaufen oder versenden ohne sein ausdrückliches Ja.
- **Fertiges sortiert ablegen.** Munir will einen Geschäftsordner auf dem Desktop, in dem alles extrem sortiert ist
  (nummerierte Hauptordner, `00 START HIER.md` mit Ordnerplan, Namensregeln und Protokoll). Gebaut wird in der
  Werkstatt, ein Skript kopiert die fertigen Fassungen an ihren Platz (Antritt: `werkzeug/ablage.mjs` →
  `Desktop\Antritt`). Eine Datei, ein Ort; nichts lose auf dem Desktop; nie löschen, nur ins Archiv.

## 2. Sprache

- Deutsch immer mit ä ö ü ß, nie ae oe ue ss.
- **Keine Gedankenstriche** (– oder — als Satzzeichen). Munir erkennt daran KI-Text. Komma, Doppelpunkt oder Punkt.
- Geschützte Leerzeichen zwischen Zahl und Einheit (`890 €`, `29,7 %`, `20 Minuten`, `§ 19`).
- Kurze Sätze, aktive Verben, ein Begriff pro Absicht (ein Knopf heißt überall gleich).

## 3. Was „lebendig“ heißt (und was Munir abgelehnt hat)

Abgelehnt als „extrem schlecht, gezoomt, nicht lebendig“: ein riesiger Schriftzug über den
ganzen ersten Bildschirm, harte Kanten, schwere Schrift überall, fast keine Bewegung,
keine Figuren, nichts reagiert. Ebenfalls abgelehnt: gedeckte, „unmoderne“ Paletten.

Lebendig heißt:
- **Eine Bühne im ersten Bildschirm**: links Überschrift, ein Satz, zwei Knöpfe. Rechts eine bewegte Szene aus dem Alltag der Zielgruppe (bei Antritt: Chat-Blasen mit typischen Azubi-Sätzen, die nacheinander eintippen), darum schwebende Karten mit Eckdaten, ein drehender runder Stempel.
- **Runde, weiche Formen** mit einem einheitlichen Radius-System (Pillen für Knöpfe, 22 bis 32 px für Karten).
- **Eine kräftige Akzentfarbe** zusätzlich zur Grundpalette, als Rollen-Token, nicht verstreut.
- **Verschiedene Abschnittsformen** statt dreimal drei gleicher Kästen: Zeitleiste, gestapelte Karten, ungleiche Kacheln (eine groß, zwei klein), Zeitstrahl, Pillen, Fragen zum Aufklappen.
- **Kein Laufband mit Schlagworten** („Feedback geben ✦ Konflikte klären ✦ …“). Munir: „nicht authentisch“. Stattdessen
  **konkrete Momente** aus dem Alltag der Zielgruppe, mit Monat, Situation in einem Satz und dem passenden Angebot.
  Die Person steuert die Bewegung selbst (Zeitleiste gleitet beim Scrollen seitwärts, auf dem Handy wischen; oder
  Karten zum Umdrehen). Vorlage `momente.astro`.
- Echte Fotos sind das Stärkste. Keine erfundenen. Bis eigene da sind: illustrative Szenen statt Stockfotos.

## 4. Gestaltungssystem

- **Farben als Rollen**, nicht als Namen: `--bg`, `--ink`, `--flaeche`, `--betont`, `--leit`/`--auf-leit`, `--akzent`/`--auf-akzent`, `--knopf`… Varianten lassen sich dann per Attribut am `<html>` umschalten.
- **Eine Schriftfamilie mit variabler Breite** (Antritt: Archivo), selbst gehostet, vorgeladen. Breit und fett für Überschriften, normal für Text. Keine Schriften von fremden Servern.
- **Skalen als Tokens** für Schrift (`--fs-0` bis `--fs-6`, mit `clamp`) und Abstände (`--sp-1` bis `--sp-6`). Keine festen px-Werte im Fließtext.
- Raster mit `minmax(0, 1fr)`, jede Mehrspalten-Anordnung hat eine Handy-Fassung. Überschriften mit `text-wrap: balance`.
- Schriftgrößen, die an der Breite einer Karte hängen, über Container-Abfragen (`cqi`) **auf dem Element, in dem der Text steht**, nicht auf der ganzen Karte.

## 5. Bausteine (Vorlagen liegen in `vorlagen/`)

| Baustein | Was er tut | Vorlage |
|---|---|---|
| **Drückbarer Knopf** | farbige Unterkante, hebt sich bei Maus, Farben tauschen, Lichtstreifen, sinkt beim Drücken ein und federt zurück, Klick-Welle ab der Klickstelle, leichter Magnet zur Maus | `knoepfe.css`, Welle und Magnet in `bewegung.ts` |
| **Reiter mit Pillen** | weiße Pille markiert die aktuelle Seite, zweite Pille gleitet federnd zur Maus; Handy: Menüknopf wird zum X, Einträge fliegen gestaffelt ein, Escape schließt | `header.astro`, `kopf.css` |
| **Logo mit Bedeutung** | ein Zeichen, das eine Geschichte erzählt und sich bewegt (Antritt: Treppe mit drei Stufen, Punkt springt hinauf, „der springende Punkt“). Beim Laden, bei Berührung, ab und zu ein kleiner Hüpfer | `logo.astro`, `logo.css` |
| **Erscheinen beim Scrollen** | Elemente gleiten gestaffelt herein (IntersectionObserver, nur `transform` und `opacity`) | `bewegung.ts` |
| **Zähler** | Zahlen zählen hoch, wenn sie ins Bild kommen, Format über `Intl.NumberFormat('de-DE')` | `bewegung.ts` |
| **Wortwechsel** | ein Wort in der Bühne wechselt alle 2,8 s | `bewegung.ts` |
| **Wort für Wort** | ein Leitsatz füllt sich beim Scrollen Wort für Wort | `bewegung.ts` |
| **Gestapelte Karten** | Karten schieben sich beim Scrollen übereinander (sticky), die verdeckte schrumpft leicht | `bewegung.ts` |
| **Zeitstrahl** | Linie füllt sich beim Scrollen, Schritte werden markiert | `bewegung.ts` |
| **Finder / Quiz** | drei Fragen, Empfehlung mit Preis, füllt danach das Kontaktformular vor | `paket-finder.astro` |
| **Pause-Knopf** | hält alle Dauerbewegung an, merkt sich die Wahl (WCAG 2.2.2) | `bewegung.ts` |
| **Fortschrittsbalken, Seitenübergänge** | Lesefortschritt unter der Kopfzeile, weiche Übergänge zwischen Seiten, nur CSS | `kopf.css` |
| **Springender Punkt (Physik)** | echter Sprung: Schwung holen (stauchen), Wurfparabel mit 15 Stützpunkten, strecken im Flug, Landung stauchen, kurz ausfedern. Stufe für Stufe, auch rückwärts, Sprünge in einer Kette (nie zwei gleichzeitig) | `sprung.ts` |
| **Momente statt Laufband** | Zeitleiste mit echten Situationen, gleitet beim Scrollen seitwärts | `momente.astro` |
| **Preise zum Anklicken** | Format als Karten, Pakete als Häkchen-Karten mit Regel (Halbtag 1, Tag 2, Jahr alle), Gruppengröße mit Zähler; rechts Preis, der weich umzählt, Preis pro Person, ein einziger Knopf nimmt alles ins Formular mit. Ohne Skript ein normales GET-Formular | `preiswahl.astro` |
| **Anfrageformular** | zwei Teile mit Nummer, Auswahl als große Chips statt Aufklapplisten, Beschriftung oben, Häkchen bei richtigen Angaben, Fehler erst nach Verlassen oder Senden, übernommene Auswahl wird angesagt | `anfrage.astro` |
| **Handy-Leiste** | nach dem ersten Bildschirm unten „Ab 890 € · Anfragen“, verschwindet, wo schon ein Anfrageweg sichtbar ist | `bewegung.ts`, `antritt-global.css` |

Regeln für jede Bewegung:
- Nur `transform`, `opacity`, selten `clip-path`. Nie `transition: all`.
- Hover nur mit `@media (hover: hover) and (pointer: fine)`.
- Beim Laden **ein** abgestimmter Auftritt, keine Einzeleffekte überall.
- `prefers-reduced-motion`: alles still und sichtbar. Ohne Skript: alles sichtbar (Inhalte nie nur per Skript einblenden).
- Was angehalten wird und eine Einstiegsanimation hat (zum Beispiel ein Logo-Punkt), bekommt beim Anhalten `animation: none`, nicht `paused`, sonst friert es unsichtbar ein.
- **Bälle und Sprünge** nie als CSS-Keyframes mit wenigen Stützpunkten: das sieht aus, als „springe der Ball komisch hoch“.
  Mit der Web Animations API eine echte Parabel abtasten (`sprung.ts`), Squash and Stretch, nach dem Ende
  `style.transform` festschreiben und die Animation verwerfen. Nachmessen: Bahn per `requestAnimationFrame`
  aufzeichnen, Steigen und Fallen müssen gleichmäßig sein.
- **Rhythmus:** Mehrere Sprünge hintereinander als EINE Animation auf einem Taktraster bauen (`takt()` in `sprung.ts`),
  nicht als Kette einzelner Animationen, sonst schwankt das Timing. Antritt: 4/4 bei 125 Schlägen pro Minute,
  Auftakt von der Seite mit Auftippen auf „und“, Landungen genau auf 1, 2, 3, 4. Bodenkontakt und Flugzeit
  bei jedem Sprung gleich. Nachmessen: Abstände der Landungen müssen gleich sein (gemessen 476 bis 483 ms).
- Elemente, die per Skript erscheinen, brauchen ein CSS-Sicherheitsnetz (nach 2,5 s sichtbar, falls das Skript fehlt).

## 5a. Formulare und Auswahl

Munir: Aufklapplisten (`<select>`) für „Wie viele Azubis?“ sehen „sehr sehr billig“ aus. Leitlinien nach Baymard und web.dev:

- **Wenige feste Möglichkeiten (bis etwa 6) als große Chips oder Karten**, nicht als Aufklappliste. Echte `radio`/`checkbox`
  bleiben darunter (unsichtbar, aber fokussierbar), Fokusring über `:focus-visible + span` oder `:has()`.
- **Beschriftung über dem Feld**, nie Platzhalter als Beschriftung. Beispiele als Hinweiszeile unter der Beschriftung.
- **Prüfen erst beim Verlassen** eines Felds (leer verlassen ist kein Fehler) oder beim Senden; danach bei jeder Eingabe.
  Fehler verschwinden sofort nach der Korrektur, richtige Angaben bekommen ein kleines Häkchen.
- Felder mindestens 48 px hoch, Schrift mindestens 16 px (sonst zoomt iOS), `autocomplete`, `inputmode`, `spellcheck=false` bei E-Mail.
- In Teile gliedern (1 Ihr Anliegen, 2 Ihre Kontaktdaten), Zusagen direkt am Knopf („Antwort in zwei Werktagen“).
- Was vorher gewählt wurde (Preisauswahl, Finder), über die Adresszeile mitnehmen und **ansagen**: „Ihre Auswahl ist schon eingetragen. Sie können alles noch ändern.“
- Preise: **alles anklickbar**, ein Ergebnisfeld, ein Knopf. Nicht drei Preiskästen, aus denen man nichts mitnehmen kann.
- Globale Regel `[hidden] { display: none !important; }` setzen. Sonst überschreibt `display: flex` das Attribut und
  Fehlermeldungen stehen von Anfang an da (bei Antritt passiert).

## 6. Psychologische Prüfung der Texte

Jede Seite zweimal lesen: als **Entscheider, der bezahlt**, und als **Nutzer**.

1. **Nicht anklagen.** Kein Satz, der dem Käufer unterstellt, er mache etwas falsch („Für den Rest gibt es keinen Plan“ wurde zu „Der Rest passiert nebenbei“). Keine Beispiele, in denen der Käufer der Böse ist.
2. **Können statt Erdulden** („mit Kritik umgehen“ statt „Kritik aushalten“).
3. **Preis greifbar machen:** Preis pro Person, echte Ersparnis bei Paketen, Festpreise vor der Anfrage.
4. **Hürde senken direkt am Knopf:** „kostenlos, 20 Minuten, ohne Verpflichtung“.
5. **Einwände beantworten** in einem Fragen-Abschnitt, bevor sie die Entscheidung bremsen.
6. **Ehrliche Grenze** nach Zahlen oder Versprechen („Ein Halbtag löst das nicht allein …“).
7. **Kleine Zusage vor der großen:** ein Finder oder Quiz, das danach das Formular vorausfüllt.
8. **Verboten:** erfundene Kundenstimmen, Logos, Zahlen, Countdown-Zähler, künstliche Knappheit, „nur heute“. Jede Zahl hat eine Quelle, am Original nachgelesen.

## 7. Recht und Daten (Kurzfassung)

- Keine Tracker, keine Cookies, kein Meta-Pixel, keine Schriften oder Skripte von fremden Servern ohne Not.
- Keine unverlangten Werbe-E-Mails (§ 7 Abs. 2 UWG), auch nicht an Firmen.
- Impressum und Datenschutz vor jeder Veröffentlichung, `noindex` bis zur Freigabe.
- Fremde Websites nie 1:1 kopieren, nur Techniken übernehmen und Quellen nennen.

## 8. Prüfablauf nach jeder Änderung

1. Bauen ohne Fehler, keine Fehler in der Browser-Konsole.
2. **Kontrast** jeder Textstelle ≥ 4,5:1 (große Schrift 3:1), gemessen per Skript über alle Textknoten, halbtransparente Hintergründe gemischt. Skript: `vorlagen/pruefung.js`.
3. **Breiten 320, 390, 768, 1280, 1440**: kein Text ragt aus der Seite **und keiner aus seinem eigenen Kasten** (der zweite Fall wurde bei Antritt erst spät gefunden).
4. Alle internen Links und Sprungziele erreichbar.
5. Interaktionen durchspielen: Formular leer, falsch, richtig; Finder alle Wege; Menü mit Tastatur und Escape; Pause-Knopf.
6. **Ohne Skript** (iframe mit `sandbox="allow-same-origin"`) und **mit weniger Bewegung** (`chrome --headless --force-prefers-reduced-motion --screenshot`).
7. Selbst ansehen: Screenshots auf 1440 und 390, Animationen Bild für Bild (Animation pausieren, `animation-delay` negativ setzen).
8. Fallen beim Prüfen:
   - In **Hintergrund-Tabs hält Chrome Animationen und Übergänge an**. Vor Messungen `document.getAnimations().forEach(a => a.finish())` und Übergänge abschalten, sonst wirken Dinge unsichtbar.
   - Lange Prüfungen (viele iframes) im Hintergrund starten, Ergebnis in `window` ablegen und später abholen.
   - Unsichtbarer Vorlesetext (`.unsichtbar`) und waagerechte Wischspuren erzeugen Fehlalarme beim Überstand.
   - Das Prüfskript nur einmal pro geladener Seite einfügen, sonst bleibt das alte Ergebnis stehen.
   - Entwurfs-Umschalter (Variante A/B) mitprüfen: Bei Antritt hat genau der auf 320 px die Seite seitlich verschoben.
   - Dateien mit Windows-Zeilenenden: bei Problemen mit dem Edit-Werkzeug zeilenbasiert arbeiten.
   - Kommt das Ergebnis nicht wie erwartet, **messen statt raten**.

## 9. Vorlagen

Alle Dateien in `vorlagen/` sind echter, geprüfter Code aus Antritt. Sie zeigen **wie**, nicht
**was**: Farben, Texte und das Logo-Motiv für das neue Projekt anpassen. Das vollständige
Beispiel ist das Antritt-Projekt
(Astro-Projekt; Vorschau-Eintrag `antritt-website` in der dortigen `.claude/launch.json`).
Ein Blick auf die laufende Seite zeigt mehr als jede Beschreibung.
