# CLAUDE.md – Bomben-Volleyball 3D

## Kurzbeschreibung
- 3D-Handyspiel: Volleyball auf einer Tropeninsel, gespielt wird mit einer Bombe statt mit einem Ball. Gegen den Computer oder zu zweit auf einem Handy.
- Zielgerät: iPhone, als Homescreen-App (PWA); läuft auch in Safari und im Desktop-Browser (Tastatur).
- Hosting: GitHub Pages, öffentliches Repo `MOTDF2/Volleyball`, alle Dateien im Hauptordner. URL: https://motdf2.github.io/Volleyball/
- Weiterentwicklung nur noch über Claude Code in diesem Repository (die frühere claude.ai-Kopie wird nicht mehr gepflegt).
- Daten: nur lokal im Browser (`localStorage`), kein Login, kein Server, offline nutzbar (Service Worker).
- Zielgruppe: Familie, auch Kinder (11 und 13 Jahre). Gewalt nur im Cartoon-Stil (K.O. = Figur fliegt ins Meer, keine Darstellung von Verletzungen).
- Eigene 3D-Engine in reinem WebGL 1 (keine Bibliothek). Grund: Three.js liess sich in der Claude-Umgebung nicht laden und testen; so ist alles offline und testbar.

## Sprache und Stil
- Deutsch, Schweizer Schreibweise (ss statt ß), CHF und metrische Einheiten.
- Sachlich und direkt, Antworten in Stichpunkten.
- Bei Unsicherheit nachfragen statt raten.
- Logikfehler oder Widersprüche in einer Anforderung zuerst melden und Optionen zeigen, erst dann umsetzen.
- Nach jeder Änderung kurz: was geändert, wie getestet, was ich tun muss (welche Dateien auf GitHub hochladen).
- Bei Updates nur die geänderten Dateien liefern (kein ZIP, keine unveränderten Dateien).

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Markup, gesamtes CSS, HUD, Menüs (Tabs), Steuerelemente, Fehlerkasten `#errBox`; lädt die 4 Skripte in dieser Reihenfolge |
| `engine.js` | Hilfsfunktionen (`$`, `rand`, `clamp` …), Shader, Matrizen, Geometrie, Szenengraph (`Nd`), `renderScene`, `proj`, `fitApp`/`resize` |
| `world.js` | Spielfeld-Konstanten, Tageszeiten (`ARENAS`), Insel und Deko, Zuschauer, Regen, Welle, Möwe, Inselfarben, `setEnv`, `updateWorld` |
| `game.js` | Speicher/Profile, Ton und Musik, Figuren, Bomben, Partikel, Schwierigkeiten, Modi, Regeln, KI, Missionen, Tutorial, Power-ups, Wiederholung, Kamera, HUD-Overlay |
| `ui.js` | `APP_VERSION`, Joysticks, Knöpfe, Tastatur, Menü-Tabs (Spielen, Figur, Shop, Missionen, Bestenliste, Optionen), Hauptschleife, Service-Worker-Registrierung |
| `sw.js` | Service Worker (Offline-Cache) |
| `manifest.json` | PWA-Manifest (Name, Icons, `display: standalone`) |
| `icon-192.png`, `icon-512.png` | App-Symbol (Bombe auf Insel) |

- Skripte sind klassische `<script>`-Tags ohne Module; globale `const`/`let` werden über Dateien hinweg geteilt. Reihenfolge `engine → world → game → ui` nicht ändern.

## Pflicht bei jeder Änderung
- Version bei **jeder** Auslieferung um 1 erhöhen, an zwei Stellen gleich: `const APP_VERSION` oben in `ui.js` (aktuell 5, sichtbar unter Optionen) und `CACHE_NAME` in `sw.js` (aktuell `bombenvb-v5`).
- Syntaxprüfung: `cat engine.js world.js game.js ui.js > /tmp/all.js && node --check /tmp/all.js`
- Browsertest wenn möglich: Headless-Chrome (Playwright, `--use-angle=swiftshader`), iPhone-Grösse 390 × 844 hoch und 844 × 390 quer, `has_touch`. Für den Homescreen-Fall `navigator.standalone=true` per Init-Skript simulieren. Über lokalen Server testen (`python3 -m http.server`), damit der Service Worker läuft.
- Testhilfe: `window.__dbg` (Zustand, `startMode`, `prepareMatch`, `spawnPU` …). Keine Cheat-Funktionen dauerhaft drin lassen.
- Offen sagen, was nicht getestet werden konnte (echtes iPhone, Ton, Vibration, Bildrate).
- Nur nötige Dateien ändern.
- Nach dem Entfernen einer Funktion alle Reste aufräumen: HTML-IDs, CSS, `$('…')`-Zugriffe, Menütexte, Anleitung, Missionen, Speicherfelder. Ein fehlendes Element bei `$('id').addEventListener` bricht das ganze Spiel.
- Neue Dateien in `FILES` in `sw.js` eintragen.

## Datenmodell
- Speicherort: `localStorage`, Schlüssel `bombVB3d_v2`, ein JSON-Objekt `{settings, profiles}`.
- Altdaten: Schlüssel `bombVB3d` (Version 1: `{w,l,best,trophy,tourBest}`) wird beim ersten Laden ins erste Profil übernommen.
- `loadData()` ergänzt fehlende Felder mit Standardwerten → neue Felder immer in `defProfile()`/`defLook()` mit Standardwert anlegen, bestehende nie umbenennen.
- Backup/Export gibt es nicht und ist bewusst nicht gewünscht.

| Objekt | Felder |
|---|---|
| `settings` | `eco` (Sparmodus), `vib`, `music`, `sound` – alle Boolean |
| `profiles` | `cur` (Index aktives Profil), `list` (Array von Profilen) |
| Profil | `name` (max. 16 Zeichen), `w`/`l` (Siege/Niederlagen), `best` (längster Ballwechsel, Würfe), `trophy` (Turniersiege), `tourBest` (höchste gewonnene Turnierrunde 0–4), `survBest` (besiegte Gegner im Überleben), `shells` (Muscheln), `owned` (gekaufte Shop-IDs), `look`, `missions` (`{id: true}`), `cnt` (`dive`, `pups`, `kracher`), `tut` (Tutorial gesehen) |
| `look` | `skin`, `hairCol`, `shirt` (Farbe als Zahl 0xRRGGBB), `hair` (`kurz`/`zopf`/`stachel`/`locken`/`glatze`), `hat` (`none`/`band`/`cap`/`stroh`/`wikinger`/`krone`), `glasses` (`none`/`sonne`), `bomb` (`classic`/`kokos`/`melone`/`disko`), `island` (`classic`/`pink`/`lava`) |

- Masse im Spiel: Meter, Sekunden. Spielfeld 14 × 7 m (`CX=7`, `CZ=3.5`), Netz bei x = 0, Netzoberkante 2,43 m, Insel-Ellipse 13 × 8,5 m.

## Fachregeln (Spielregeln)
**Grundablauf**
- Jeder hat 3 Leben (Boss 5, Überleben 1–2 je Gegner). Wer auf 0 fällt, verliert das Match.
- Leben verliert, wer: die Bombe im eigenen Feld landen lässt; sie ins Netz wirft (prallt zurück); ins Aus wirft (ausserhalb der Linien, Toleranz 0,1 m); sie zu lange hält (Lunte abgelaufen).
- Fangen: automatisch, wenn die Bombe fällt und waagrecht nahe genug ist (Fangradius je Stufe) und in der Fanghöhe liegt. Eigene Würfe kann man nicht fangen. Wer schon eine Bombe hält, fängt keine zweite.
- Werfen: «Werfen» halten, Kraft pendelt (Periode je Stufe), loslassen. Weite = Kraft (2,5–11 m/s waagrecht), Abwurf senkrecht 11 m/s, Schwerkraft 20 m/s². Joystick vor/zurück beim Loslassen = schräger Wurf (2,4 m/s seitlich pro voller Auslenkung).
- Tempo: steigt je Wurf im Ballwechsel um `tempoStep` bis `tempoMax`; wirkt nur auf die fliegende Bombe.
- Aufschlag hat, wer den letzten Punkt verloren hat (Spielstart: Spieler 1).

**Schwierigkeiten** (`DIFF` in `game.js`): Leicht, Mittel, Schwer, Boss, Tutorial; Überleben über `survDiff(n)`.
- Leicht: langsamer Gegner, grosser Fangbereich 1,15 m, Lunte 5 s, grüner Zielring und gelber Landering.
- Mittel: Gegner 5,4 m/s, wirft weit weg, hechtet, Lunte 2,6 s.
- Schwer: Gegner 6,4 m/s, zielt auf Ecken, Lunte 2,0 s.
- Spieler läuft 5,2 m/s. Alle Stufen sollen schwer, aber nie unmöglich sein (Gegner wirft auch ins Aus, verpasst bei hohem Tempo).

**Aktionen**
- Hechtsprung: 0,3 s mit 12 m/s, danach 1,6 s Abklingzeit (die ersten 0,4 s davon langsamer). Ohne Richtung: dorthin, wo die Bombe landet. Fangradius beim Hechten +0,3 m. Boss hechtet nicht.
- Kracher: 3 Fänge in Folge → nächster Wurf fliegt mit 1,5-fachem Tempo. Zähler wird nach jedem Punkt zurückgesetzt.
- Mega-Sprung (nur menschliche Spieler, nie die KI): nach 10 Fängen im Match (Zähler bleibt über Punkte hinweg). Bombe halten und «Mega» drücken → Sprung 4,2 m hoch, Schuss schräg nach unten auf die erwartete Position des Gegners (0,15 s vorausberechnet) mit 13 m/s (bewusst nur etwas schneller als ein normaler Wurf, auf Wunsch reduziert von 24 m/s). Nicht fangbar.
  - Treffer (Abstand < Trefferradius) = K.O.: Gegner fliegt ins Meer, Match sofort gewonnen. Schild verhindert den K.O.
  - Kein Treffer, Landung auf Gegnerseite = Gegner verliert 1 Leben.

**Spezialbomben** (nur wenn eingeschaltet): je Wurf 6 % Gold (kostet 2 Leben), 7 % Eis (Fänger 2,5 s halb so schnell), 7 % Teilbombe (teilt sich am höchsten Punkt, ±2,3 m/s seitlich). Nach dem Fangen wird die Bombe wieder normal.

**Power-ups** (alle 8–13 s, max. 1 pro Seite, 12 s liegen, Gegner sammelt ab Mittel auch): Schild (rettet 1 Leben bzw. verhindert K.O.), Turbo (8 s, ×1,4), Zeitlupe (8 s, Bomben auf mich ×0,6), Extra-Leben (nur wenn Leben fehlt, sonst Schild).

**Wetter und Hindernisse**: Wind = seitliche Beschleunigung 2,2–3,6 m/s²; Regen = Rutschen (träge Beschleunigung) und dunkleres Licht. Möwe lenkt Bomben ab; Welle halbiert die Geschwindigkeit vorne im Feld.

**Modi**
- Turnier: 4 Runden – Kokos-Kalle (Leicht, Mittag, Sonne), Surf-Sina (Mittel, Abend, Wind), Captain Kaboom (Schwer, Nacht, Regen), Krake Kraki (Boss, Nacht, Wind; 5 Leben, Fangradius 1,5 m, 35 % Doppelbombe).
- Überleben: Spieler behält seine 3 Leben über alle Gegner, Gegner werden stärker.
- 2 Spieler: zwei Joysticks und Knopfsätze; keine Missionen ausser «Zu zweit», kein Muschel-Gewinn, Kamera fest auf Seitenansicht.
- Freies Spiel: Stufe, Tageszeit, Wetter, Extras wählbar. Tutorial: 6 Schritte, keine Lebensverluste.

**Belohnungen**: Muscheln – Freies Spiel Sieg 3/6/10 (Leicht/Mittel/Schwer), Turnier-Runde 5/8/12/25, Überleben 2 pro Gegner, Mission 10, Niederlage 1. 12 Missionen (`MISSIONS`), Shop-Preise in `SHOP`.

## Technische Grundregeln
- Keine externen Abhängigkeiten über CDN, keine Webfonts (Offline-Betrieb). Bibliotheken nur lokal im Repository. Aktuell gibt es keine.
- Keine Schlüssel oder Passwörter im öffentlichen Repository.
- Teilen auf iOS mit `navigator.share({ files })` ohne `title`/`text` (wird aktuell nicht verwendet).
- Service Worker: network-first mit `cache: 'no-store'` für alle Spieldateien (HTML, JS, Manifest), damit nie eine alte Datei aus dem HTTP-Cache kommt; Icons cache-first. Registrierung nur unter https oder localhost.
- Menüs (`#menu`, `#over`) scrollen als normale Seite (`body.inmenu`), nicht als feste, scrollende Ebene. Grund: Auf dem iPhone landeten Tipps auf festen Ebenen daneben.
- Fehler werden in `#errBox` oben angezeigt (auch fehlende Skriptdateien).

## iOS-Erkenntnisse
- `apple-mobile-web-app-status-bar-style` = `default` (black-translucent ist seit iOS 26.1 fehlerhaft).
- Höhen per JS statt `100vh`/`100dvh`/`innerHeight`: `#app` ist `position:fixed` (top/bottom 0), `fitApp()` misst dessen Höhe, setzt die `#stage`-Breite und die CSS-Variable `--appH`. Menüs rechnen mit `var(--appH)`. Keine `vh`-Einheiten verwenden.
- Eingabefelder mindestens 16 px (Bestenliste: erfüllt).
- Kein Zoom: `maximum-scale=1`, `user-scalable=no`, `touch-action: manipulation`; Spielbereich und Steuerelemente `touch-action: none`.
- Fokus synchron im Tipp-Handler setzen.
- Bei Layoutproblemen nach Screenshot und iOS-Version fragen statt blind zu korrigieren.
- Safari und Homescreen-App haben getrennte Speicher (eigene Spielstände).
- Nach Änderungen an `index.html`-Metadaten (Statusleiste, Manifest) muss die App vom Home-Bildschirm gelöscht und neu hinzugefügt werden.
- Pointer Events für Joystick/Knöpfe (`setPointerCapture`), Mehrfinger-Bedienung für 2 Spieler.

## Offene Punkte und Einschränkungen
- iPhone-Problem (Knöpfe nicht antippbar, Bild zu weit oben) ist gelöst (Menüs als normale Seite). Statusleiste `default` und Höhenmessung (Version 5) auf dem echten iPhone bestätigt (Statusleiste, Bildlage, Menüs ok).
- Kein Backup/Export der Spielstände; Löschen der App löscht alles.
- Vibration nur auf Android (iPhone unterstützt `navigator.vibrate` nicht).
- Leistung auf älteren Handys ungetestet; Sparmodus vorhanden (Auflösung 1×, weniger Partikel, halb so viele Zuschauer).
- Ton und Musik (Web Audio) nur im Code geprüft, nicht gehört.
