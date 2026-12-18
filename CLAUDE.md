# Dart-Zähler – Kontext für Claude Code

Steeldarts-Zähler als **eine einzige Datei**: `index.html` (HTML, CSS, JS inline, kein Build, keine Abhängigkeiten außer Google Fonts „Unbounded“). Daneben nur App-Icons und Manifest: `apple-touch-icon.png` (180 px, iOS-Home-Bildschirm, ohne Transparenz), `icon-512.png`, `favicon.svg`, `manifest.webmanifest` (Name „Darts“, standalone). Das Icon ist die Header-Scheibe mit Pfeil auf ultramarine; Quelle ist das SVG, PNGs per Chromium daraus gerendert. Veröffentlicht über GitHub Pages aus `main` / root. Zuvor in claude.ai entstanden und dort zusätzlich als Artefakt gehostet.

## Arbeitsweise mit dem Nutzer
- Antworten auf Deutsch. Rolle: Berater, nicht Assistent. Schwächen und Risiken zuerst nennen, keine Floskeln oder Lob.
- Kernaussagen mit [Certain] / [Likely] / [Guessing] markieren.
- Bei Widerspruch nur mit neuen Fakten umschwenken.

## Funktionen
- Spielmodi: X01 (301/501/701, Single/Double/Master In und Out, Legs „First to“, Bust nach Steeldarts-Regeln, Checkout-Vorschläge), Cricket (Standard, Cut-Throat), Around the Clock (optional mit Bull, D/T springen), Shanghai, Killer, Highscore, Split Score (Start 40 oder Einwurfrunde, Halbieren abgerundet).
- Eingabe Dart für Dart: Double/Triple antippen, dann Zahl. Unbegrenztes Rückgängig (Snapshot-Stack).
- Spielerprofile mit Farbe und Foto. Das Foto wird nur als 20×20-Helligkeitsraster (Base36-String) gespeichert und als Halftone gezeichnet: einmal pro Foto und Farbe per Canvas als PNG gerendert, als `blob:`-URL zwischengespeichert (`halftoneSrc`, max. 40) und als `<img>` eingesetzt; SVG-Kreise (`halftoneSvg`) nur als Rückfall. Grund: Hunderte SVG-Kreise bei jedem `render()` bremsten alte Geräte. Gäste ohne Statistik.
- Statistik pro Profil: Spiele, Siege, Siegquote (nur Mehrspieler), X01-Average, bestes Spiel-Ø, höchste Aufnahme, höchstes Finish, 180er, 100+, Legs, Average-Verlauf (letzte 12), Cricket-MPR, Bestwerte anderer Modi, direkter Vergleich, letzte Spiele.
- Partie wird bei Spielende gespeichert. Wird der Siegwurf rückgängig gemacht, wird sie wieder gelöscht.

## Speicherung
- `localStorage`: `dartzaehler-v1` (Setup, laufendes Spiel, Undo-Stack), `dartzaehler-data-v1` (Profile, Partien).
- Gemeinsame Daten: Firebase Firestore (SDK 10.14.1 per dynamischem `import()` von gstatic, gekapselt in `new Function` als `dynImport`, damit alte Browser nicht am ganzen Script scheitern; das Inline-Script muss als ES5 parsebar bleiben), Projekt `darts-d796d`, Konstante `FIREBASE_CONFIG` in `index.html`. Ein offener Bereich für alle (`SHARED='dart'`, Pfad `groups/dart/profiles|matches`), kein Code, keine Anmeldung, kein Gruppen-UI (vom Nutzer so gewollt; Risiko: wer die URL kennt, kann alles löschen). Regeln in `firestore.rules` (erlauben 4- und 12-stellige Gruppen-Pfade). Status in `localStorage` `dartzaehler-group-v1` ({code, merged}). Lokale Daten werden nur beim ersten Verbinden hochgeladen, danach ist der Online-Stand maßgeblich (sonst kämen gelöschte Einträge zurück).
- Export/Import als JSON (`{app:'dartzaehler',v:1,profiles,matches}`), Import ergänzt nur neue IDs. Letzte Sicherung in `dartzaehler-backup-v1`.
- Nur auf claude.ai, wenn `FIREBASE_CONFIG` fehlt: zusätzlich `window.claude.use('db')` + `use('user')`, Pfad `data/users/<id>/dz/profiles` und `/dz/matches`. Außerhalb von claude.ai fehlt `window.claude`, die Seite fällt automatisch auf `localStorage` zurück.

## Design: System „Linkedin-Niklas“ (eigenes Design-System des Nutzers)
- Farben: ultramarine #3F37FF, cobalt #023FA5, midnight #240D57, violet #592795, raspberry #EA465C, signal #ED292A, sun #FBC507, rust #CE4000, magenta #ED40B5, paper #ECEDDF, white.
- Bewusst **nur heller Modus** (Nutzerwunsch): Grund paper, Karten weiß, aktiver Spieler ultramarine mit sun-Akzent. Tastenfeld weiß, Tasten paper; Double = sun, Triple = signal, Ziel = ultramarine. Double/Triple-Knöpfe groß (72px, Tablet 80px) und immer in ihrer Farbe, aktiv mit 6px midnight-Rand. Rundensumme (`.tsum`) als ultramarine-Block, 30px.
- Schrift: Display „PP Agrandir Grand Heavy“ (lizenzpflichtig, nur lokal), Fallback Unbounded 800, Versalien, Laufweite −0,05em. Fließtext Young Serif Light (OFL, ohne Reserved Font Name; als Base64-WOFF eingebettet, mit pyftsubset auf Latin-1 plus genutzte Sonderzeichen wie – „ “ … ↑ ↶ ● ✓ reduziert, ca. 22 KB statt 145 KB). Neue Sonderzeichen im Fließtext prüfen, sonst greift die Systemschrift. Unbounded-Stylesheet lädt nicht blockierend (`media="print"` + `onload`).
- Keine Schatten, Verläufe, Rahmen um Text oder Emojis. Farbflächen eckig, Bedienelemente Radius 12px, Badges 8px, Avatare rund.
- Raster: Abstände 4/8/12/16/20/24/32px; Schriftgrößen 11/13/15/17/19/24/30/44px plus clamp-Werte für große Zahlen. Auf Nutzerwunsch („Typo kleiner“) alles eine Stufe kleiner gesetzt: Fließtext 15, Tasten 17, Namen 13, Punktzahl max. 64px (legacy 52), Siegertitel max. 56px; Icons, Avatar-Initialen und Vollbild-Effekte unverändert. Eingabefelder bleiben ≥16px (sonst zoomt iOS beim Fokus).
- Header: nur Illustration ohne sichtbaren Text; Titel als `.sr-only`-h1. Scheibe dreht (48 s pro Umdrehung), Pfeil fliegt alle 7 s ein mit Treffer-Ring. Weil `render()` den Header neu zeichnet, setzt `heroSvg()` eine negative `animation-delay` seit Seitenstart, damit nichts neu beginnt.
- Animationen: Halbieren (Split Score) und „Raus“ (Killer) als Vollbild-Effekt über `playFx()` außerhalb von `#app` (überlebt `render()`, Antippen schließt). Spielende: Konfetti, Sieger-Headline, Verlierer-Zeile „X verliert.“ schwingt, Verlierer-Zeilen sacken ab; nur beim ersten Anzeigen (`ui.endPlayed`), bei laufendem Effekt um `--late` verzögert. Alles respektiert prefers-reduced-motion (dann Toast statt Effekt).
- Spielerkarten: Grid `auto-fit` (Karten füllen die Breite); `fitScores()` verkleinert nach jedem `render()` und bei Resize die große Punktzahl (`.pscore`), falls sie breiter als die Karte ist (Tablets um 1024 px, viele Spieler). `text-size-adjust:100%` gegen Schriftaufblähung auf Android.
- Split Score: eigenes Tastenfeld je Ziel (Zahl: Single/Double/Triple als große Tasten; Doppel/Triple: 1–20 vorbelegt; Bull: 25/50; immer „Daneben“), Rundenleiste über den Karten, kein Average.
- Spielmenü (Topbar „Menü“): Weiterspielen, Zum Hauptmenü (Spiel bleibt offen), Spiel abbrechen (zweistufig, verwirft ohne Statistik).
- Alte Browser (getestet am Bild eines alten iPads, vermutlich iOS 9/10): Ein Mini-Script im `<head>` setzt `html.legacy`, wenn `CSS.supports('display','grid')` fehlt (erzwingbar mit `?legacy`). `.legacy`-Regeln am Ende des CSS ersetzen Grid durch Flexbox, Flex-`gap` durch Ränder, `clamp()`/`env()`/`inset` durch feste Werte und schalten Animationen ab (`FX_RM` gilt dann auch). Neue Layouts brauchen eine `.legacy`-Entsprechung. Firebase-SDK läuft dort nicht (braucht etwa iOS 14); stattdessen gleicht ein REST-Fallback (XHR auf `firestore.googleapis.com/v1/...`, Funktionen `startRest`/`restRefresh`/`restFlush`) ab: beim Laden, beim Tab-Wechsel, bei Rückkehr in die App und per Knopf „Jetzt abgleichen“ – nicht live. Änderungen landen in der Warteschlange `dartzaehler-rest-queue-v1` und werden nacheinander per PATCH/DELETE übertragen; offline bleiben sie lokal. Erzwingbar mit `?rest`. Jeder Abgleich liest alle Dokumente (Quote beachten).
- Markenentscheidungen im CSS sind mit `unslop-ignore` markiert.

## Offene Ideen (vom Nutzer noch nicht beauftragt)
- Summen-Eingabe pro Aufnahme (statt Dart für Dart) für schnelleres Zählen.
- Checkout-Quote (Versuche aufs Doppel erfassen).
- Optionale Rundung beim Split-Score-Halbieren.
