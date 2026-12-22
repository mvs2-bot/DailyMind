# CLAUDE.md – DailyMind

Accountbasiertes Tagebuch (6-Minuten-Tagebuch: Morgen-/Abendroutine, Archiv mit Suche, Rückblick, Tschick-/Getränke-Tracking, Streak).
Läuft auf GitHub Pages unter `/DailyMind/`. Kein Build, kein npm: reines HTML/CSS/JS, Alpine.js + supabase-js per CDN.
Sprache in UI, Kommentaren, Doku und Commits: Deutsch. Ausführliche Nutzer-Doku: `README.md`.

## Arbeitsweise (Token-Effizienz, verbindlich für jeden Worker)
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push. Hängt Code von einer noch nicht eingespielten Migration ab: erst nach Stefans „eingespielt“ pushen.
- Nicht das ganze Repo einlesen. Nur diese Datei + per `grep -n` gezielt die betroffenen Stellen öffnen.
  `index.html` (~2850 Zeilen) nie komplett lesen, sondern über die Abschnitte unten anspringen.
- Vor dem Push selbst prüfen (kein separater Test-Thread): Syntax (z. B. `node --check` für .js,
  Inline-Skripte), kaputte Referenzen/IDs/`x-ref`, Design-Konsistenz mit den Tokens unten, Hell + Dunkel.
- Ändern sich Architektur, Dateistruktur oder Supabase-Schema dauerhaft: diese Datei im selben Commit anpassen
  (strikt unter 150 Zeilen).
- Rückmeldung kurz: geänderte Dateien, Commit-Link, ggf. nötige SQL-Migrationen.
- Keine Secrets. Erlaubt sind nur öffentliche Werte (Supabase-URL, Publishable/Anon Key). Niemals
  `service_role`, VAPID-Private-Key o. Ä.

## Dateien
| Datei | Inhalt |
| --- | --- |
| `index.html` | Komplette App: CSS (`<style>`), Markup, Alpine-Komponente `dailyMind()` |
| `sprueche.js` | `SPRUECHE.morning/evening` mit `titles` + `texts` (je 100), täglich rotierend; `IDEEN` = Schreibanstöße als Platzhalter (`idea()`) |
| `push.js` | `DailyMindPush` (Web-Push-Abo je Gerät). Wird auch von `/konto.html` (Dashboard-Repo) geladen! |
| `sw.js` | Service Worker: eigene Dateien network-first (4 s), CDN cache-first, Supabase nie gecacht, Push-Anzeige |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `/shared/streak.js`, `/shared/streak.css` | Streak-Client, zentral aus `mvs2-bot.github.io/shared/` geladen (Doku dort `docs/STREAK.md`) |
| `manifest.json`, `icon.svg`, `icon.png`, `apple-touch-icon.png`, `icons/` | PWA |
| `docs/` | Screenshots (Handy/Rechner) |

## Aufbau `index.html` (Stellen per `grep -n` anspringen)
- Kopf: Theme-Init vor dem Rendern (`localStorage['overall-theme']`, Fallback `dailymind-theme`), dann `<style>`: `:root`-Tokens,
  Dunkel über Klasse `.dark` an `<html>`, Komponenten, Media-Blöcke (768 / 1024 / 1600 px, `pointer: coarse`, `< 768 px`).
- Skripte: supabase-js `2.45.4`, Alpine `3.14.1` (jsDelivr), `ios-nav.js`, `sprueche.js`, `push.js`, `streak.js`. Danach Konfiguration
  (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `APP_ID = 'dailymind'`) und Symbole `IC`.
- Markup: Views über `view`: `loading`, `config`, `auth`, `offline` (Start ohne Netz), `noaccess`, `app`. Im App-View Tabs über `tab`:
  `today`, `archive`, `review`, `profile` (nur Handy). Mobile Leiste `nav.tabbar`, Lesefenster `dialog.read`, Tastenkürzel `.keys`.
- Helfer: Datum (`toISO`/`fromISO`, immer lokale Zeit, nie UTC), `emptyEntry()`, `EVENING_FROM_HOUR = 15`, `pickSpruch`, `withTimeout`,
  `esc`/`markHits` (Text sicher in HTML, Suchtreffer), `nouns` (Worte für den Rückblick).
- `dailyMind()`: Login, Profil, Zugriff, Push-Hinweis, Streak, Laden (erst aus `archive`-Cache, dann frisch; sonst Skelett)/Speichern
  (Tab-/Tageswechsel warten nie auf `save()`)/Löschen, Archiv, Tastenkürzel (`onKey`), Rückblick (`rb…`), Export (`exportDiary`).
- Start: Gibt es eine lokale Kopie (`localCopy`, IndexedDB `dailymind`, je Konto), öffnet `openCopy()` sofort, `connect()` bestätigt
  danach den Zugriff (`live`). Ohne Netz läuft die App mit der Kopie weiter (`offNote`). Kopie wird bei Abmelden, abgelaufener
  Sitzung und entzogenem Zugang gelöscht (`dropCopy()`).
- `loadArchive()` holt alle Einträge seitenweise (je 1000), auch beim Start im Hintergrund; Suche (`q`, `hits()`), Erinnerungen
  (`memories()`) und Rückblick (`rb()`, gemerkt in `rbMemo`) rechnen nur lokal damit, ohne eigene Abfragen.
- `dayHtml(row)` baut den Tag zum Lesen (Archiv-Vorschau ab 1024 px, sonst `dialog.read`) per `x-html`: Texte **nur** über `esc()`/`markHits()`.
- Ende: Boot-Fehler-Hinweis (`#bootFail`), Service-Worker-Registrierung.

## Speichern (Regeln, nicht aufweichen)
- `base` = Stand des Servers für den offenen Tag, `drafts` = Datum → nur geänderte Felder (Kopie in `localStorage dailymind-draft:<uid>`,
  gelöscht nach Bestätigung oder beim Abmelden). Upsert schickt nur `drafts[tag]`, nie den ganzen Tag (zwei Geräte).
- `sendDrafts()` sendet nacheinander, bei Fehler Hinweis `unsent` im Kopf und neuer Versuch (5–60 s, `online`, Rückkehr zur App).
- `origins` = Stand, auf dem Änderungen an einem nicht frisch gelesenen Tag (`confirmed`) beruhen. Dann liest `sendDrafts()` den Tag
  erst und führt mit `reconcile()` zusammen: Texte, die beide Seiten geändert haben, bleiben beide erhalten.
- Tag nicht geladen und Archiv unbekannt → `loadError`: keine Felder zeigen. `mergeEntry()` übernimmt Serverstand ohne laufende Eingaben.
- `today()` = `todayIso`; `checkDay()` wechselt nach Mitternacht, aber erst 30 min nach der letzten Eingabe (`IDLE_MS`).
- Neues Eintragsfeld: in `emptyEntry`, `toEntry`, `norm` und `FIELDS` (ggf. `PARTS`) ergänzen.

## Breiten (Handy bleibt unverändert)
- `< 768 px` Handy: Tab-Leiste unten, Profil-Tab. `768–1023 px` (iPad hoch): 800 px, Morgen und Abend nebeneinander (`cols`, `colsMq`), Segmente oben.
- `≥ 1600 px` (QHD): 1440 px, Seitenleiste 320 px, Schrift 15 px. Touch (`pointer: coarse`): Tippflächen ≥ 44 px; Hover nur bei Maus.
- `≥ 1024 px` Rechner (auch iPad quer) (`wide`, `wideMq`): `.desk` = Tagebuch + Seitenleiste `.side` (Kalender, Monat, Serie),
  `.routines` zeigt Morgen und Abend nebeneinander (Umschalter `.parts` aus), Archiv `.arch-grid` mit Vorschau.
- Neue Rechner-Styles nur in diesem Media-Block; Elemente dafür sind darunter per CSS ausgeblendet.

## Supabase-Anbindung
- Gemeinsames Core-Projekt; Client: `supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY)`.
- **Schema liegt ausschließlich im Repo `supabase-core`** (Präfix `dailymind_`). Schemaänderung = dort neue
  Migration + Test, eigener Commit dort. Migrationen bisher: `…_dailymind_core`, `…_dailymind_push`,
  `…_dailymind_push_vapid`, `…_dailymind_tschick`, `…_dailymind_drinks`, `…_dailymind_push_streak`, `…_dailymind_note`
  (dazu `…_streak_repair`). Edge Function `dailymind-push`.
- Tabellen/RPCs im Client:
  - `dailymind_entries` – ein Eintrag je User und Tag (`unique (user_id, entry_date)`). Felder:
    `gratitude[]`, `great_day[]`, `affirmation`, `morning_done_at`, `went_well[]`, `learned`, `mood 1–5`,
    `energy 1–5`, `evening_done_at`, `tschick`, `tschick_tags[]`, `drank_enough`, `drank_alcohol`, `note` (max. 5000), `is_favorite`.
  - `dailymind_push_settings` – Erinnerungen (`morning_/evening_/streak_enabled` + Zeiten, `tschick_enabled`, `drinks_enabled`).
  - `dailymind_push_subscriptions` – Push-Abo je Gerät (über `push.js`).
  - `overall_profiles` (Name, `avatar_path` → Storage-Bucket `avatars`), RPC `overall_app_role(p_app)`,
    RPC `dailymind_is_member`, Streak über `Streak.status(sb, 'dailymind')`; `streak.days`
    markiert die Kalender (aktiv/Freeze/repariert), `streak.repair` zeigt den Reparatur-Hinweis im Tagebuch.
- Sicherheit: RLS erzwungen, jede Policy `user_id = auth.uid()`; Einträge strikt privat (auch nicht für Admins).
  Zugang ab Rolle `member` in `overall_app_access`. Konten legt nur ein Admin im Dashboard an (keine Registrierung).

## Design-Tokens (`:root` in `index.html`)
- Flächen: `--bg #f2f2f7`, `--card #fff`, `--well`, `--hover`, `--line`, `--sep`.
- Text: `--ink #1c1c1e`, `--text #3a3a3c`, `--mute #6c6c70`.
- Akzent Salbeigrün: `--p1 #4a7356` (dunkel `#8fc49c`), `--p1-soft`, `--on-p1`.
- Morgen: `--sun #b25000` / `--sun-soft` (dunkel `#ffb340`); Abend: `--moon` = `--p1`; Streak-Flamme `--star` = `--sun`,
  Freeze `--streak-ice`, Reparatur `--streak-repair`.
- Status: `--ok`, `--danger`, `--danger-soft`.
- `--radius 18px`, `--radius-s 12px`, `--shadow`, `--pop`, `--font` (Systemschrift/SF),
  `--serif` (New York/Georgia – Überschriften und Affirmation).
- Aliasse für `ios-nav.js`: `--border`, `--accent`, `--card-hover`, `--muted`.
- Dark Mode: Klasse `.dark` an `<html>` (gesetzt vor dem Rendern), Karten `#1c1c1e` auf Schwarz.
- Apple-Designsprache wie Dashboard: Typo 12–22 px (Basis 14), weiße Karten auf Grau, Linien-Symbole statt Emojis.

## Konventionen
- Neue Farben als Variable in `:root` **und** im Dark-Theme, nie hart im Markup.
- **Bei jeder Änderung an gecachten Dateien `V` in `sw.js` hochzählen** (`dailymind-vNN`);
  neue Datei zusätzlich in `CORE` von `sw.js` aufnehmen.
- `push.js` bleibt abwärtskompatibel, da `/konto.html` es mitlädt (Scope fest `/DailyMind/`).
- Geteilte Dateien (`ios-nav.js`, `streak.*`) kommen zentral aus `/shared/` (Dashboard-Repo); dort ändern, hier nichts kopieren.
- Datumslogik immer lokal (`toISO`), nie `toISOString()`.
- Neue Sprüche einfach in `sprueche.js` ergänzen.

## Anzeigearten (Handy · Tablet · Desktop)
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
