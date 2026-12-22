# DailyMind

Ein minimalistisches, accountbasiertes Tagebuch im Stil des 6-Minuten-Tagebuchs:
morgens Dankbarkeit, Tagesfokus und Affirmation, abends kleine Erfolge, Gelerntes
sowie Stimmung und Energie. Mit Archiv (Liste, Kalender, Suche), Rückblick und Dark Mode.

## Aufbau

| Datei | Inhalt |
| --- | --- |
| `index.html` | Die komplette App: HTML, eigenes CSS (Apple-Designsprache wie „Zuhause“), Alpine.js, supabase-js. Läuft direkt auf GitHub Pages. |
| `sprueche.js` | Je 100 Sprüche für Morgen und Abend (plus kurze Überschriften). |
| `push.js` | Push-Erinnerungen auf einem Gerät ein-/ausschalten. Wird auch von `/konto.html` geladen. |
| `sw.js`, `manifest.json` | App zum Installieren + Offline-Modus, zeigt Push-Erinnerungen. |
| `docs/` | Screenshots der Oberfläche (Handy und Rechner, hell und dunkel). |
| `icons/` | App-Icons (Startbildschirm, maskable, Favicon). |
| Datenbank, Edge Function | Liegen im Repo `supabase-core`: Migrationen `…_dailymind_core`, `…_dailymind_push`, `…_dailymind_push_vapid` und `supabase/functions/dailymind-push/`. |

## Datenmodell

Ein Eintrag pro User und Tag (`unique (user_id, entry_date)`):

- **Morgen:** `gratitude text[]` (max. 3), `great_day text[]` (max. 3), `affirmation text`, `morning_done_at`
- **Tag:** `note text` (freie Notiz), `is_favorite` (Lieblingstag)
- **Abend:** `went_well text[]` (max. 3), `learned text`, `mood 1–5`, `energy 1–5`, `evening_done_at`

## Sicherheit

- RLS ist aktiv (und erzwungen). Jede Policy prüft `user_id = auth.uid()`.
- Einträge sind **strikt privat**: Auch Admins sehen keine fremden Tagebücher.
- Zugriff nur mit Freischaltung für die App `dailymind` (mindestens Rolle `member`
  in `overall_app_access`), wie bei den anderen Apps in „core“.
- Die Rolle `anon` hat keinerlei Rechte auf die Tabelle.

## Konten und Profilmenü

- Es gibt keine Registrierung in der App. Konten legt ein Admin in den Admin-Einstellungen
  im Dashboard an (`/admin.html`) und gibt dort den Zugang für DailyMind frei.
- Rechts oben sitzt wie in den anderen Apps der runde Profilknopf (Profilbild oder Personen-Symbol). Er öffnet ein Menü mit
  Kontoeinstellungen (`/konto.html`), Admin-Einstellungen (nur für Admins) und Abmelden.
- Anzeigename und Profilbild kommen aus dem gemeinsamen Profil `overall_profiles`, Hell/Dunkel aus
  dem gemeinsamen Schlüssel `overall-theme`.

## Tagesablauf

- Oben läuft die aktuelle Uhrzeit (mit Sekunden) und das Datum mit Wochentag.
- Ab 15 Uhr öffnet die App direkt mit der Abendroutine, davor mit der Morgenroutine
  (`EVENING_FROM_HOUR` in `index.html`). Das gilt beim Öffnen, nach dem Login und wenn man
  später zur offenen App zurückkehrt.
- Sind alle Felder einer Routine ausgefüllt, erscheint darunter ein Spruch aus `sprueche.js`.
  Pro Kalendertag rückt die Liste um einen weiter: Innerhalb von 100 Tagen wiederholt sich kein Spruch,
  und beim Tippen bleibt er gleich. Neue Sprüche einfach in die Liste schreiben.

## Archiv

- Das Archiv öffnet immer in der Kalenderansicht. Die Listenansicht ist einen Klick entfernt.
- In der Liste hat jeder Eintrag rechts einen Papierkorb. Nach einer kurzen Sicherheitsabfrage wird
  genau dieser eine Tag gelöscht (nur eigene Einträge, abgesichert über RLS).

- Die Suche findet Tage, an denen alle eingegebenen Wörter vorkommen, und hebt die Treffer hervor.
- Ein Tipp auf einen Tag öffnet ihn zum Lesen (am Rechner in der Vorschau). „Bearbeiten“ führt ins Tagebuch.

## Rückblick

- Je Monat oder Jahr: Verlauf von Stimmung und Energie, Zahlen, Stimmung nach Wochentag, wiederkehrende Worte und
  besondere Tage (Lieblingstage und strahlende Tage). Vergleiche (z. B. mit/ohne Morgenroutine) erscheinen erst ab vier Tagen auf beiden Seiten.
- Alles wird im Browser aus den eigenen Einträgen berechnet, nichts davon wird zusätzlich gespeichert.

## Kleine Helfer im Tagebuch

- „Was sonst noch war“ ist eine freie Notiz zum Tag. Der Stern daneben markiert Lieblingstage, das Archiv filtert danach.
- Leere Felder zeigen täglich wechselnde Schreibanstöße (`IDEEN` in `sprueche.js`).
- Am Handy stehen abends die Vorhaben vom Morgen oben. „Geklappt“ übernimmt sie in „Was lief heute gut?“.
- Unter dem Tagebuch (am Rechner in der Seitenleiste) erinnern bis zu zwei Einträge an denselben Tag vor Jahren,
  Monaten oder einer Woche.
- „Tagebuch exportieren“ (Profil bzw. Kontomenü) sichert alle Einträge als lesbare Textdatei.

## Ohne Netz

- Die App hält auf jedem angemeldeten Gerät eine Kopie des Tagebuchs. Damit öffnet sie sofort und lässt sich auch ohne
  Netz lesen und beschreiben. Gesendet wird, sobald wieder eine Verbindung besteht.
- Wurde derselbe Tag inzwischen auf einem anderen Gerät geändert, bleiben beide Texte erhalten.
- Beim Abmelden wird die Kopie gelöscht.

## Push-Erinnerungen

- Einstellungen in den Kontoeinstellungen (`/konto.html`, Karte DailyMind): Morgen und Abend getrennt
  an/aus, jeweils mit eigener Uhrzeit. Gespeichert in `dailymind_push_settings` (mit Zeitzone des Browsers).
- Jedes Gerät braucht ein eigenes Push-Abo (`dailymind_push_subscriptions`). Es wird beim Einschalten
  angelegt oder über „Auf diesem Gerät aktivieren“. Sind Erinnerungen an, das Gerät aber noch nicht
  angemeldet, zeigt die App oben einen Hinweis mit „Aktivieren“.
- iPhone/iPad: nur in der zum Home-Bildschirm hinzugefügten App (ab iOS 16.4). Dort in DailyMind auf
  „Aktivieren“ tippen.
- Ablauf: `pg_cron` ruft alle 5 Minuten die Edge Function `dailymind-push` auf. Die holt über
  `dailymind_push_claim()` die fälligen Erinnerungen (höchstens eine pro Tag und Routine, nur in der Stunde
  nach der gewählten Uhrzeit, nicht wenn die Routine schon begonnen ist) und verschickt sie.

### Einrichtung (einmalig)

1. Migration `…_dailymind_push.sql` aus `supabase-core` einspielen. Legt nur neue Tabellen an; das Geheimnis für
   den Cron-Aufruf erzeugt das Skript selbst im Vault.
2. Migration `…_dailymind_push_vapid.sql` aus `supabase-core` einspielen. Die VAPID-Schlüssel erzeugt die Edge Function dann beim
   ersten Aufruf selbst und speichert sie im Vault (eigene Schlüssel optional als Secrets `VAPID_PUBLIC_KEY`
   und `VAPID_PRIVATE_KEY`).
3. Edge Function `dailymind-push` aus `supabase-core` deployen, „Verify JWT“ ausschalten
   (`supabase functions deploy dailymind-push --no-verify-jwt`).

## Design

Gleiche Designsprache wie das mvs2-Dashboard und „Zuhause“: Systemschrift, 12–22 px (Basis 14 px), weiße Karten auf
`#f2f2f7`, im Dunkeln dunkelgraue Karten (`#1c1c1e`) auf Schwarz, Linien-Symbole statt Emojis. Überschriften und die Affirmation stehen in Apples Serifenschrift New York
(`ui-serif`, sonst Georgia), der übrige Text in der Systemschrift. Die Farben stehen als
CSS-Variablen oben in `index.html` (`--bg`, `--card`, `--well`, `--ink`, `--mute`, `--p1` …).

- Akzent: Salbeigrün `#4a7356` (dunkel `#8fc49c`)
- Morgen: Orange `#b25000` (dunkel `#ffb340`), Abend: Indigo `#5856d6` (dunkel `#9d9bff`)
