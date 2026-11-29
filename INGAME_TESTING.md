# Ingame Testing – PaTiAggro (früher PaTiTank)

World of Warcraft: Forever
Interface: 16001

Diese Datei dokumentiert ausschließlich Tests im echten WoW-Client.

Automatisierte Tests, CI und Code Review zählen NICHT als Ingame-Verifikation.
Regeln und Eintragen von Ergebnissen: [PaTiAdmin/docs/TESTING.md](https://github.com/patpaskoch/PaTiAdmin/blob/main/docs/TESTING.md#in-game-test-files).

## Legende

- [ ] offen / noch nicht bestätigt
- [x] vom Owner im echten Client bestätigt
- ❌ FAIL = im echten Client fehlgeschlagen
- 🔧 FIX IMPLEMENTED = Codefix vorhanden, Retest noch offen
- ✅ VERIFIED = erfolgreich im echten Client bestätigt
- MANUAL RETEST REQUIRED = erneuter Test notwendig

> Umbenannt 2026-10-14: Die Tests `PT-TANK-…` behalten ihre IDs (IDs werden nie umnummeriert) und gelten für PaTiAggro
> in der Tank-Ansicht; `/pt` funktioniert weiter, `/paggro` ist der neue Befehl. Neue Tests heißen `PT-AGGRO-…`.

## Installation / Laden

- [x] PT-TANK-001 Fresh Install aus dem Release-ZIP: genau ein Ordner `PaTiTank/`, Addon lädt allein
  - ✅ VERIFIED 2026-11-17
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-11-17), nachgetragen 2026-11-18.
- [x] PT-TANK-002 PaTiTank erscheint in der AddOn-Liste mit Beschreibung
  - ✅ VERIFIED 2026-11-17
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-11-17), nachgetragen 2026-11-18.
- [x] PT-TANK-003 Icon in der AddOn-Liste korrekt, keine weiße oder fehlende Textur
  - ✅ VERIFIED 2026-10-02
  - Owner: die Icons erscheinen im Spiel in der AddOn-Liste korrekt.
- [x] PT-TANK-004 Login ohne Lua-Fehler
  - ✅ VERIFIED 2026-10-18
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-10-18), nachgetragen 2026-11-07.
- [x] PT-TANK-005 `/reload` ohne Lua-Fehler
  - ✅ VERIFIED 2026-10-18
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-10-18), nachgetragen 2026-11-07.
- [x] PT-TANK-006 `/pt debug` nennt die vorhandenen Threat-APIs und eine Aggro-Zeile
  - ✅ VERIFIED 2026-11-18
  - Owner (Screenshot `/pt debug`, 2026-11-18): „Threat API yes · issecretvalue yes“,
    Aggro-Zeile „UnitThreatSituation yes · nameplate events yes · party target events yes“, keine gefangenen Fehler.

## Fenster

- [x] PT-TANK-010 `/pt` bzw. `/patitank` blendet das Fenster ein und aus; `/pt show`, `/pt hide`
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-TANK-011 Fenster am Header verschieben (entsperrt)
  - ✅ VERIFIED 2026-11-10
  - Owner: Testseite „Geht“
- [x] PT-TANK-012 Position bleibt nach `/reload`
  - ✅ VERIFIED 2026-11-08
  - Owner: /patitest 2× grün in-game (vor und nach /reload, 42 ok, 0 Fehler; 7 PaTi-Addons installiert)
- [x] PT-TANK-013 Lock/Unlock (••• und `/pt lock` / `unlock`): gesperrt nicht verschiebbar
  - ✅ VERIFIED 2026-11-10
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-TANK-014 Größe (Scale) wirkt
  - ✅ VERIFIED 2026-11-10
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- [x] PT-TANK-015 Einstellungen öffnen (`/pt settings` und •••) und speichern
  - ✅ VERIFIED 2026-11-10
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
- ~~PT-TANK-016 Collapse/Expand über •••, Zustand bleibt nach `/reload`~~
  - ✅ VERIFIED 2026-11-10
  - Owner: auf der Ingame-Testseite als „Geht“ abgehakt.
  - RETIRED 2026-11-29 – Owner: Einklappen/Ausklappen nicht mehr im •••-Menü, nur über den Pfeil oben rechts (seit 2026-11-25); geprüft durch PT-SUITE-170
- [x] PT-TANK-017 Test Mode `/pt test`: 6 Gegner, „5 / 6“, Ghul → Heiler, Zombie knapp; Zeilen `1 Ghul`, `2 Zombie`
  ohne Namensschild-Nummern
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-11-18), nachgetragen 2026-11-18.
- [x] PT-TANK-018 Panel-Deckkraft 30–100 %: nur der Hintergrund ändert sich
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-11-18), nachgetragen 2026-11-18.
- [x] PT-TANK-019 Keine Einrast-Einstellung mehr, Fenster frei verschiebbar
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-11-18), nachgetragen 2026-11-18.
- [x] PT-TANK-020 `/pt reset` setzt die Position zurück
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-11-18), nachgetragen 2026-11-18.

## SavedVariables

- [x] PT-TANK-030 Einstellungen bleiben nach `/reload`
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-TANK-031 Einstellungen bleiben nach Relog
  - ✅ VERIFIED 2026-11-10
  - Owner: 5 Spielsitzungen mit wiederholtem Einloggen, keine Auffälligkeiten
- [x] PT-TANK-032 Update mit alten Einstellungen: Position und Werte bleiben
  - ✅ VERIFIED 2026-11-17
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-11-17), nachgetragen 2026-11-18.
- [x] PT-TANK-033 „Standard wiederherstellen“ setzt die Einstellungen zurück
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Sprachen

- [x] PT-TANK-040 deDE: alle Texte deutsch
  - ✅ VERIFIED 2026-11-17
  - Owner: auf der Ingame-Test-Seite „Geht“ (2026-11-17), nachgetragen 2026-11-18.
- [x] PT-TANK-041 Sprache enUS in den Einstellungen: nach `/reload` englisch
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-TANK-042 zhCN/zhTW/koKR: Englisch als Rückfall, keine Schlüsselnamen oder Kästchen
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-TANK-043 Keine abgeschnittenen wichtigen Texte (deDE), auch lange Gegnernamen
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Basic HUD

- ~~PT-TANK-050 Eigene Gesundheit aktualisiert sich~~
  - RETIRED 2026-10-10 – eigener Lebensbalken entfernt (Owner: PaTiTank nur Bedrohung und Aggro)
- [x] PT-TANK-113 Kein eigener Lebensbalken mehr: oben Ziel, darunter Bedrohung, dann Aggro-Block; keine Lücke, Fenster passt
  sich an; `/pt test` ebenso
  - 🔧 FIX IMPLEMENTED 2026-10-10 (Owner: kein Lebensbalken im Tank-Addon)
  - MANUAL RETEST REQUIRED
  - Owner 2026-10-14: Anzeige zu voll („Ziel: kein Ziel ausgewählt“ doppelt) → Ziel-Zeile entfernt, siehe PT-AGGRO-017
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-18
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-TANK-051 Aktuelles Ziel wird angezeigt und wechselt mit
  - ✅ VERIFIED 2026-11-20
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-TANK-052 Eigene Bedrohung auf dem Ziel wird angezeigt
  - ✅ VERIFIED 2026-11-20
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- ~~PT-TANK-114 Zeile „Nächster:“ in der Gruppe: wer am nächsten am Aggro-Ziehen ist (Rolle oder Name) mit Prozent;~~
  erscheint nur ab 70 % (gelb), rot ab 90 %; unter 70 % keine Zeile; bei 100 % zieht dieser Spieler wirklich
  - 🔧 FIX IMPLEMENTED 2026-10-11 (Owner-Wunsch: vorher sehen, wer gleich Aggro zieht)
  - MANUAL RETEST REQUIRED
  - 🔧 FIX IMPLEMENTED 2026-10-14 (Owner: Zeile nur, wenn es wichtig ist)
  - MANUAL RETEST REQUIRED
  - RETIRED 2026-10-14 – „Nächster“ entfällt (Owner), ersetzt durch AGGRO ZIEL: PT-AGGRO-025
- ~~PT-TANK-115 „Nächster: —“ ohne Ziel, solo, oder wenn du das Ziel nicht tankst; `/pt test` zeigt „Schaden 84 %“ gelb~~
  - RETIRED 2026-10-14 – die Zeile „Nächster“ erscheint nur noch ab 70 % (Owner), ersetzt durch PT-AGGRO-018
- [ ] PT-TANK-116 Begleiter (Jägerpet/Wichtel) wird als „Begleiter“ berücksichtigt; im Kampf kein Lua-Fehler, Werte
  aktualisieren sich laufend (nicht „unklar“ hängen bleiben)
  - MANUAL RETEST REQUIRED
  - Owner 2026-11-20: nicht testbar — spielt weder Jäger noch Hexenmeister (bleibt offen für einen Tester mit Begleiter).

## Aggro Control

- [ ] PT-TANK-060 Pull mit 3+ Gegnern: „x / y unter Kontrolle“ stimmt
  - Owner 2026-10-14 (Gruppe): unsicher, ob die Anzahl bei AGGRO GESAMT gestimmt hat — bitte gezielt erneut prüfen
  - Owner 2026-10-14 (Instanz, als Heiler): „0 / 5“ hat nicht funktioniert → als Heiler lief die Tank-Ansicht (vermutlich Auto
    ohne eigene WoW-Rolle); Korrektur siehe PT-AGGRO-029
- [ ] PT-TANK-061 Verlorener Gegner (LOST): rote Zeile mit Halter
- [ ] PT-TANK-062 Knapp gehaltener Gegner (DANGER): gelbe Zeile
- [ ] PT-TANK-063 Nicht lesbare Daten (UNKNOWN): graue Zeile „unklar“, nie „unter Kontrolle“
- [ ] PT-TANK-064 Mob auf dem Heiler: „→ Heiler“ innerhalb von ~1 s
- [ ] PT-TANK-065 Mob auf einem DD: „→ DD“ (bzw. Name oder „anderer Spieler“ ohne Rolle)
  - 🔧 FIX IMPLEMENTED 2026-11-08 (Audit: ohne Rolle/Namen stand der rohe Schlüssel „OTHER“ statt „anderer Spieler“) – MANUAL RETEST REQUIRED
- [ ] PT-TANK-066 Tote Gegner verschwinden aus Zählung und Zeilen

## Nummerierung

- [ ] PT-TANK-070 Jede Problemzeile hat eine Nummer (1–4) im Panel
- [ ] PT-TANK-071 Dieselbe Nummer steht über dem Namensschild des Gegners, Farbe = Zustand
- [ ] PT-TANK-072 Gleiche Nummer = gleicher Mob
- [ ] PT-TANK-073 Zwei gleichnamige Gegner: Nummern trotzdem richtig zugeordnet
- [ ] PT-TANK-074 Aggro zurück → Nummer am Namensschild weg
- [ ] PT-TANK-075 Mob tot → Nummer weg
- [ ] PT-TANK-076 Namensschild verschwindet und wird wiederverwendet → keine alte Nummer
- [ ] PT-TANK-077 Zeile ohne sicheres Namensschild (z. B. außerhalb des Bildschirms) hat keine Nummer
- [ ] PT-TANK-078 Einstellung „Nummern an Namensschildern“ aus → keine Nummern

## Targeting

- [ ] PT-TANK-080 Klick auf das normale Namensschild mit Nummer wählt genau diesen Mob als Ziel
- [ ] PT-TANK-081 Kein automatisches Targeting
- [ ] PT-TANK-082 Kein automatischer Taunt

Panel-Zeilen sind nicht klickbar (technisch blockiert, F17) und werden nicht getestet.

## PaTiAlerts

- [ ] PT-TANK-090 LOST erscheint in PaTiAlerts (rot, kritisch)
- [ ] PT-TANK-091 DANGER erscheint in PaTiAlerts (gelb, Warnung)
- [ ] PT-TANK-092 Gleiche Nummer wie im Panel und am Namensschild
- [ ] PT-TANK-093 Aggro zurück / Mob tot → Alert verschwindet
- [ ] PT-TANK-094 Ohne PaTiAlerts: unverändert, kein Lua-Fehler

## Combat / Sicherheit

- [x] PT-TANK-100 Kein Lua-Fehler im Kampf
  - ✅ VERIFIED 2026-11-10
  - Owner: 3 Stunden gespielt inkl. Kampf, kein Lua-Fehler (PaTiTest sessionErrors 2026-11-10 19:40–23:01 leer)
- [ ] PT-TANK-101 Keine `ADDON_ACTION_BLOCKED` / `ADDON_ACTION_FORBIDDEN`
- [ ] PT-TANK-102 `taint.log` (`/console taintLog 1`) ohne PaTiTank-Eintrag
- [ ] PT-TANK-103 Menü und Slash-Befehle im Kampf ohne Fehler

## Combined

- [ ] PT-TANK-110 Zusammen mit allen PaTi-Addons geladen: kein Lua-Fehler
- [x] PT-TANK-111 Keine Slash-Command-Kollision: `/pt` und `/patitank` antworten nur PaTiTank
  - ✅ VERIFIED 2026-11-08
  - Owner: /patitest 2× grün in-game (vor und nach /reload, 42 ok, 0 Fehler; 7 PaTi-Addons installiert)
  - Hinweis: Befehle heißen heute `/paggro` `/patiaggro` `/pt` (`/patitank` gibt es nicht mehr); keine Kollision gemeldet.
- [ ] PT-TANK-112 Eigene Einstellungen speichern nur PaTiTank-Werte; Fenster erscheint in PaTiSuite

## Umbenennung (PaTiAggro)

- [ ] PT-AGGRO-001 Alter Ordner `PaTiTank` gelöscht, `PaTiAggro` installiert: Addon heißt in der AddOn-Liste PaTiAggro,
  mit Beschreibung und Icon; Login ohne Lua-Fehler
  - Owner 2026-10-14: „heißt PaTiAggro … sonst funktioniert es eigentlich“ (Name bestätigt; Beschreibung, Icon,
    Lua-Fehler nicht einzeln genannt)
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-002 `/paggro`, `/patiaggro` und `/pt` öffnen/schließen das Fenster; `/paggro debug` zeigt die Zeile „Role:“
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-003 Einstellungen starten einmal neu (Position, Größe …), danach bleiben sie nach `/reload`
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-004 PaTiAlerts zeigt Aggro-Meldungen unter der Quelle „PaTiAggro“; PaTiSuite listet „Aggro“ statt „Tank“
  - MANUAL RETEST REQUIRED

## Rollen

> Seit 2026-10-14 (drei Bereiche): Die Tank-Farbe steht am Balken „hat Aggro“ in AGGRO ZIEL; die Bedrohung von
> Heiler/Schaden steht rechts bei AGGRO GESAMT; der dritte Bereich (AGGRO TEAM) nur beim
> Tank; seit 2026-10-21 kein Bereich „AUF DIR“ mehr (Owner: Aggro auf dir stand dreimal da).

- [ ] PT-AGGRO-010 Einstellung „Meine Rolle“: Auto / Tank / Heiler / Schaden; Wechsel sofort sichtbar (Beschriftungen;
  Block AGGRO TEAM nur beim Tank), bleibt nach `/reload`
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-011 Auto in der Gruppe mit zugewiesener Rolle (Heiler/Schaden) zeigt die passende Ansicht; ohne Rolle die
  Tank-Ansicht
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-012 Tank: Balken grün, solange du das Ziel sicher hältst; gelb, wenn jemand mehr Bedrohung hat; rot, wenn
  ein anderer es hat
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-013 Heiler/Schaden: „Deine Bedrohung (höchste)“ steigt beim Heilen/Schaden; „Du: ruhig“ unter 70 %,
  „steigt“ ab 70 %, „ziehst gleich“ ab 90 % (Farbe passend)
  - MANUAL RETEST REQUIRED
- ~~PT-AGGRO-014 Heiler/Schaden: Ein Gegner greift dich an → „AGGRO auf dir!“, voller roter Balken, Zeile im Block~~
  „AUF DIR“ mit „→ dich“ und Nummer am Namensschild; Aggro weg → Zeile und Nummer verschwinden
  - MANUAL RETEST REQUIRED
  - RETIRED 2026-10-21 – Aggro auf dir nur noch als roter Balken (Owner), ersetzt durch PT-AGGRO-031
- [ ] PT-AGGRO-015 Heiler ohne Ziel: Bedrohung wird trotzdem angezeigt (Feind-Namensschilder an, Taste V)
  - MANUAL RETEST REQUIRED
- ~~PT-AGGRO-016 `/paggro test` mit Rolle Heiler oder Schaden: „AGGRO auf dir!“ und eine Zeile Ghul → dich;~~
  mit Rolle Tank die bisherige Testansicht (Balken grün 100 %, „Nächster: Schaden 84 %“)
  - MANUAL RETEST REQUIRED
  - RETIRED 2026-10-21 – kein Bereich „AUF DIR“ mehr (Owner), ersetzt durch PT-AGGRO-032

## Anzeige (vereinfacht 2026-10-14)

- ~~PT-AGGRO-017 Keine Zeile „Ziel:“ mehr; ganz oben der Balken: links der Name des Gegners, rechts deine Prozent;~~~~
  ohne Ziel (Tank) ist der Balken leer, ohne Text; Farbe Tank: grün/gelb/rot nach Status
  - MANUAL RETEST REQUIRED
  - RETIRED 2026-10-14 – Anzeige in drei Bereiche umgebaut (Owner), ersetzt durch PT-AGGRO-024–026
- ~~PT-AGGRO-018 Die Warnzeile unter dem Balken erscheint nur, wenn es wichtig ist (Tank: „Nächster“ ab 70 %;~~
  Heiler/Schaden: „ziehst gleich“ ab 90 % oder „AGGRO auf dir!“); sonst rückt der Aggro-Block nach oben, keine Lücke
  - MANUAL RETEST REQUIRED
  - RETIRED 2026-10-14 – Anzeige in drei Bereiche umgebaut (Owner), ersetzt durch PT-AGGRO-024–026
- [ ] PT-AGGRO-019 Aggro-Block kurz: links „AGGRO“, rechts nur „2 / 2“ (ohne „unter Kontrolle“); Heiler/Schaden:
  kein solcher Block (seit 2026-10-21)
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-020 Gegner im Ziel, noch nicht angegriffen: Balken zeigt Namen und „0 %“; freundliches Ziel: keine Zahl
  - Owner 2026-10-14: bei nicht angegriffenem Ziel stand keine Zahl statt „0 %“ → ❌ FAIL 2026-10-14
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
- ~~PT-AGGRO-021 Tank „Nächster“ als kleiner Balken unter dem Bedrohungsbalken: Spielername links, Prozent rechts,~~
  gelb ab 70 %, rot ab 90 %; `/paggro test` zeigt „Lyra 84 %“ gelb
  - Owner 2026-10-14: Zeile „Nächster: Schaden 84 %“ unklar (Rolle statt Name, eigene 100 % daneben) → Balken mit Namen
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
  - RETIRED 2026-10-14 – „Nächster“-Balken entfällt (Owner), ersetzt durch PT-AGGRO-025
- ~~PT-AGGRO-022 Reihenfolge: oben „AGGRO GESAMT 5 / 6“, darunter Ziel-Balken, dann „Nächster“-Balken (nur ab 70 %),~~~~
  dann die Gegnerzeilen; keine Lücke
  - Owner 2026-10-14: Gesamtzahl gehört nach oben → umgestellt
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
  - RETIRED 2026-10-14 – Anzeige in drei Bereiche umgebaut (Owner), ersetzt durch PT-AGGRO-024–026
- [ ] PT-AGGRO-023 Gelbe Zeile (du hältst den Gegner noch knapp): rechts steht, wer ihn gleich übernimmt (Rolle oder
  Name), sonst „fast weg“; `/paggro test` zeigt „Zombie → Schaden“ gelb
  - Owner 2026-10-14: „Zombie knapp“ unverständlich → zeigt jetzt, wer gleich übernimmt
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-024 Drei Bereiche mit deutlichem Abstand: AGGRO GESAMT (5 / 6), AGGRO ZIEL (Gegnername rechts),
  AGGRO TEAM; kein „Nächster“ und kein einzelner Bedrohungsbalken mehr
  - Owner 2026-10-14: „Nächster“ unverständlich, drei Bereiche gewünscht → umgebaut
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-025 AGGRO ZIEL: du und jeder Mitspieler (und Begleiter) auf deinem Ziel als Balken „Name (Rolle)“,
  ohne Rolle „Name (Klasse)“; wer die Aggro hat, steht oben mit „hat Aggro“ (grün, wenn richtig; rot, wenn falsch),
  die anderen sortiert nach Prozent (gelb ab 70 %, rot ab 90 %); `/paggro test`: Brom (Tank) hat Aggro, Lyra
  (Schaden) 84 %, Mira (Heiler) 35 %
  - MANUAL RETEST REQUIRED
  - Owner 2026-10-14 (Gruppe): „man hat die Balken gesehen von den anderen und der Tank oben … sonst hat es gut
    funktioniert“ (Teilbestätigung: Anzeige und Tank oben; Farben und Prozent nicht einzeln genannt)
- [ ] PT-AGGRO-026 AGGRO TEAM: rechts „Name (Rolle)“ statt nur Rolle — rot: wer den Gegner hat, gelb: wer ihn gleich
  übernimmt; `/paggro test`: Ghul → Mira (Heiler), Zombie → Lyra (Schaden)
  - MANUAL RETEST REQUIRED
- [x] PT-AGGRO-027 Bereichsnamen klein in Akzentfarbe wie „ZIEL“ bei PaTiHeal: oben groß „5 / 6“, daneben klein
  „AGGRO GESAMT“; unter den Ziel-Balken klein „AGGRO ZIEL“ mit Gegnernamen; „AGGRO TEAM“ klein über der Liste
  - Owner 2026-10-14: Design passt nicht zu PaTiHeal, Bereichsnamen zu groß → umgestellt
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-20
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [ ] PT-AGGRO-028 Nur Bereiche mit Inhalt: ohne Gegner kein AGGRO GESAMT, ohne feindliches Ziel kein AGGRO ZIEL, ohne
  Problem-Gegner kein AGGRO TEAM; Fenster schrumpft ohne Lücke. „AGGRO ZIEL“ steht über den Balken; Bereichsnamen
  etwas kleiner; über AGGRO TEAM mehr Abstand, unten weniger. „(Tank)“, „(Heiler)“ usw. und der Gegnername hellgrau
  wie „PaTiAggro“ oben links
  - Owner 2026-10-14: nur Aktives anzeigen, kleiner, Abstände, hellere Schrift → umgesetzt
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
- [ ] PT-AGGRO-029 Als Heiler oder DD mit „Meine Rolle: Auto“ in einer Gruppe, in der nur der Tank eine WoW-Rolle hat:
  keine „x / y“-Anzeige, sondern dein eigener Wert (z. B. „35 %“); `/paggro debug` zeigt „other tank
  true · view DAMAGER“. Ganz ohne Rollen: Tank-Ansicht, mit „Meine Rolle: Heiler“ dein eigener Wert
  - Owner 2026-10-14: „0 / 5“ als Heiler → Korrektur
- [ ] PT-AGGRO-030 Als Heiler/DD (anderer Spieler mit WoW-Rolle Tank): anderen Gegner anvisieren als der Tank → rechts
  neben „AGGRO ZIEL“ gelb „nicht das Ziel des Tanks“; denselben Gegner → Hinweis weg; Tank wechselt das Ziel → Hinweis
  folgt sofort; ohne Tank, ohne Ziel oder freundliches Ziel → kein Hinweis; als Tank nie; langer Gegnername überlappt nicht
  - Owner 2026-10-17: Hinweis statt Tankziel in PaTiAggro
  - 🔧 FIX IMPLEMENTED 2026-10-14
  - MANUAL RETEST REQUIRED
  - ❌ FAIL 2026-10-18
  - Owner: in der Abhak-Liste „Geht nicht“, ohne Notiz → Nachfrage
- [ ] PT-AGGRO-031 Heiler/Schaden (Owner 2026-10-21: „Aggro auf dir“ stand an drei Stellen): Dein Ziel greift dich an →
  nur der rote Balken „hat Aggro“ bei dir in AGGRO ZIEL; oben bei AGGRO GESAMT nur die Prozentzahl (rot), kein
  „AGGRO auf dir!“; kein Bereich „AUF DIR“, keine Nummer am Namensschild. Als Tank alles wie bisher
- [ ] PT-AGGRO-032 `/paggro test` mit Rolle Heiler oder Schaden: oben „78 %“ (gelb), AGGRO ZIEL mit den Balken, kein
  Bereich „AUF DIR“; mit Rolle Tank die bisherige Testansicht
  - Owner 2026-11-11: statt „78 %“ Gegnerkarten mit Bild und Namen → neu in PT-AGGRO-033…037
  - MANUAL RETEST REQUIRED

## Gegnerkarten (Heiler/Schaden, 2026-11-11)

- [ ] PT-AGGRO-033 `/paggro test` als Heiler oder Schaden: unter „AGGRO GESAMT“ groß das Bild des Zombies mit Namen und
  „78 %“ (gelber Rahmen), daneben halb so groß Ghul (40 %) und Pestratte (12 %, Fragezeichen-Bild); nichts überlappt,
  lange Namen werden abgeschnitten
- [ ] PT-AGGRO-034 Echter Kampf: dein anvisierter Gegner ist groß mit seinem Porträt, die anderen Gegner der Gruppe
  klein daneben; Ziel wechseln → der neue Gegner wird groß, der alte rückt klein daneben
- [ ] PT-AGGRO-035 Nur ein Gegner: das große Bild nimmt die ganze Breite, Name und Prozent stehen groß rechts daneben
- [ ] PT-AGGRO-036 Rahmenfarbe: unter 70 % grau, ab 70 % gelb, ab 90 % oder wenn er dich angreift rot; die Prozentzahl
  ab 70 % in derselben Farbe
- [ ] PT-AGGRO-037 Mehr als fünf Gegner: vier kleine Karten, rechts oben „+N“ für den Rest; Gegner anvisieren, den noch
  niemand angegriffen hat: groß mit „0 %“; ein Gegner, der dich angreift, zeigt „auf dir“ (rot) statt „unklar“
- [ ] PT-AGGRO-038 Als Tank und bei „Meine Rolle: Auto“ ebenfalls Gegnerkarten; rechts oben „x / y“ (gelb, wenn dir einer
  fehlt); Gegner, die du verloren hast, zuerst und rot; `/paggro test` als Tank: sechs Gegner, Ghul rot (45 %)
- [x] PT-AGGRO-039 „AGGRO ZIEL“ steht ohne Gegnernamen daneben (Owner 2026-11-18: der Name steht schon groß auf der
  Karte oben); als Heiler/Schaden steht „nicht das Ziel des Tanks“ weiter rechts in derselben Zeile; `/paggro test`
  und echtes Ziel, jede Rolle; kein Lua-Fehler
  - ✅ VERIFIED 2026-11-20
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-AGGRO-040 Keine Überschrift „AGGRO ZIEL“ mehr (Owner 2026-11-18): unter den Gegnerkarten gleich die Balken
  (du und die Gruppe auf deinem Ziel), ohne Lücke darüber; als Heiler/Schaden mit anderem Ziel als der Tank erscheint
  „nicht das Ziel des Tanks“ in einer eigenen Zeile über den Balken und verschwindet wieder, Fenster passt sich an;
  `/paggro test` und echtes Ziel; kein Lua-Fehler
  - ✅ VERIFIED 2026-11-20
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-AGGRO-041 Keine Überschrift „AGGRO GESAMT“ mehr (Owner 2026-11-20): als Heiler/Schaden beginnen die
  Gegnerkarten ganz oben ohne Lücke; als Tank steht nur „x / y“ klein rechts über den Karten, bei mehr als fünf Gegnern
  zusätzlich „+N“; `/paggro test` in jeder Rolle, nichts überlappt; kein Lua-Fehler
  - ✅ VERIFIED 2026-11-20
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-AGGRO-042 Lebensbalken am großen Gegnerbild (Owner 2026-11-20): Gegner anvisieren → direkt unter dem großen Gegnerbild ein
  schmaler grüner Balken mit seinem Leben; im Kampf wird er kürzer, Zielwechsel → Balken des neuen Ziels; kein Ziel und
  keine Gegner → kein Balken; `/paggro test`: Balken zu 60 % gefüllt; kein Lua-Fehler
  - ✅ VERIFIED 2026-11-20
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [ ] PT-AGGRO-043 Solo mit „Meine Rolle: Auto“ (Owner 2026-11-20: das Ziel stand in PaTiAlerts): `/paggro debug`
  zeigt „view DAMAGER“; die Gegnerkarten zeigen deine Prozent, kein „x / y“; greift dein Ziel jemand anderen an
  (anderer Spieler, Wache), erscheint nichts in PaTiAlerts; mit „Meine Rolle: Tank“ wieder die Tank-Ansicht

## Automatisch ausblenden (2026-11-29)

- [ ] PT-AGGRO-044 Einstellungen → „Automatisch ausblenden, wenn leer“ an, Fenster gesperrt, kein Ziel, kein Kampf:
  das PaTiAggro-Fenster verschwindet; ein Gegner anvisieren oder angegriffen werden: es erscheint von selbst wieder;
  wieder leer: weg
- ~~PT-AGGRO-045 Auto-Ausblenden an, aber Fenster entsperrt (oder Testmodus an): das leere Fenster bleibt sichtbar; wieder sperren: verschwindet; die Einstellung bleibt nach `/reload`; Standard bei einem neuen Charakter: aus~~
  - RETIRED 2026-11-29 – Owner: Auto-Ausblenden wirkt jetzt auch entsperrt; ersetzt durch PT-AGGRO-048
- [ ] PT-AGGRO-046 Auto-Ausblenden an und gerade ausgeblendet: in PaTiSuite gilt PaTiAggro weiter als „an“; über
  PaTiSuite oder `/paggro hide` ausgeschaltet bleibt es auch mit Gegnern weg, bis `/paggro show`
- [ ] PT-AGGRO-047 Einstellungen (Owner 2026-11-29: Häkchen fehlte): „Fenster sperren“, „Problem-Gegner am
  Namensschild nummerieren“ und „Automatisch ausblenden, wenn leer“ stehen je in einer eigenen Zeile, nichts
  abgeschnitten, darunter der kurze Hinweis ganz lesbar; auch auf Englisch
- [ ] PT-AGGRO-048 „Automatisch ausblenden, wenn leer“ an, „Fenster sperren“ AUS, nichts zu melden: das Fenster ist ganz weg (auch keine leere Kopfzeile); sobald etwas kommt, erscheint es; Testmodus an: das leere Fenster ist zum Verschieben da
