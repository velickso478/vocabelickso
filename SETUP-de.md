# Vocabelickso: Einrichtung

Die App ist eine einzige Datei `index.html` (plus `sw.js`, `manifest.webmanifest` und Icons für Offline und Installieren).
Kein Server, kein Konto bei mir, kein Claude nötig. Deine Vokabeln liegen im Browser jedes Geräts.

## 1. Laptop: einfach öffnen
`index.html` doppelklicken. Lernen, Abfrage, KI-Import und Sync funktionieren so.

## 2. Handy: dafür braucht es eine Adresse im Netz
Eine lokale HTML-Datei lässt sich auf iPhone und Android nicht sinnvoll als App nutzen.
Am einfachsten mit **GitHub Pages** (kostenlos, und das GitHub-Konto brauchst du ohnehin für den Sync):
1. Auf github.com neues Repository anlegen, z. B. `vocabelickso`, Sichtbarkeit "Public" (dort liegt nur der App-Code, keine Vokabeln).
2. "Add file" → "Upload files": alle Dateien aus dem Ordner `vokabel-app` hochladen.
3. Settings → Pages → Source "Deploy from a branch", Branch `main`, Ordner `/ (root)`, Save.
4. Nach ca. 1 Minute: `https://<dein-name>.github.io/vocabelickso/` am Handy öffnen.
   iPhone: Safari → Teilen → "Zum Home-Bildschirm". Android: Chrome → Menü → "App installieren".
Alternative: https://app.netlify.com/drop und den Ordner hineinziehen.

## 3. Sync zwischen Laptop und Handy
Die App speichert eine Kopie in einem geheimen Gist in deinem GitHub-Konto.
1. Token erstellen: https://github.com/settings/tokens/new?scopes=gist&description=Vocabelickso%20sync
   (nur das Häkchen "gist", Ablaufdatum nach Wunsch, "Generate token", kopieren).
2. In der App unter Data (Personen-Symbol oben rechts) → "Sync between devices" einfügen → "Connect and sync". Auf jedem Gerät denselben Token.
Danach synchronisiert die App automatisch beim Öffnen, nach Änderungen und beim Schließen.
Offline gemachte Änderungen werden nachgeholt. Bei gleichzeitiger Änderung derselben Vokabel gewinnt die neuere.
Hinweis: Ein geheimes Gist ist nicht öffentlich gelistet, aber jeder mit dem genauen Link könnte es lesen. Für Vokabeln unkritisch.

## 4. KI-Import (Text, Fotos, Screenshots)
**Kostet nur der KI-Import.** Lernen, Abfrage, Sync, Aussprache und der Import von JSON- oder CSV-Dateien sind kostenlos.
Standard ist das günstigste Modell (Haiku 5.5); unter Data lässt sich ein größeres wählen.
Braucht einen eigenen Claude API-Schlüssel: https://platform.claude.com/settings/keys
Die API wird pro Nutzung abgerechnet, getrennt von einem Claude-Abo (Max- und Team-Pläne enthalten monatliches API-Guthaben).
Grobe Kosten pro Import (ein Foto oder eine Seite Text): mit Haiku 5.5 deutlich unter einem Cent, mit Opus 5.5 wenige Cent.
Schlüssel unter Data (Personen-Symbol oben rechts) → "AI import" eintragen. Er bleibt auf dem Gerät und wird nicht synchronisiert oder exportiert,
also auf Laptop und Handy je einmal eintragen.

## Aussprache
"Play" und "Read words aloud" nutzen die Stimmen des Geräts. Online-Stimmen (in der Auswahl mit "online" markiert) klingen
am natürlichsten; offline nimmt die App automatisch eine Stimme vom Gerät.
iPhone: bessere Stimmen unter Einstellungen → Bedienungshilfen → Gesprochene Inhalte → Stimmen → Englisch laden.

## Neue Version veröffentlichen
Dateien ersetzen und in `sw.js` die Zeile `VERSION = 'vk-5'` hochzählen.

## Für Entwickler
Quelle: `vokabel-app-src/app.html`. `python3 build.py` fügt das Anthropic SDK (1.12.0, MIT) ein und schreibt `vokabel-app/index.html`.

## Übersetzung beim Hinzufügen
Unter Add → "By hand" Englisch oder Deutsch tippen, das andere Feld wird automatisch übersetzt (kostenloser Dienst MyMemory, braucht Internet, etwa 5000 Zeichen pro Tag). Der Pfeil neben der Übersetzung klappt weitere Bedeutungen nach Wortart und Beispielsätze aus Wiktionary auf (kostenlos). Antippen übernimmt eine Alternative bzw. einen Beispielsatz als Notiz.
Beim API-Key in der Anthropic Console "Somewhere else" (API key) wählen.

Auch kurze Sätze (bis etwa drei) gehen, die Felder wachsen mit. Der Reiter "With AI" unter Add übersetzt mit Claude Haiku und dem eigenen API-Key: besser bei Sätzen, kostet etwa 0,01 Cent pro Übersetzung. Der KI-Import aus Text und Fotos steht unter "Import". DeepL geht nicht direkt aus der App (DeepL erlaubt keine Browser-Aufrufe, bräuchte einen eigenen Server).

## Nachtmodus
Data (Personen-Symbol) → Display → Night mode: schwarz/dunkelgrau, warme weiße Schrift, kaum Blaulicht. Gilt pro Gerät.

## Sprachen
Das Flaggen-Symbol oben rechts zeigt das aktive Sprachpaar (z. B. Deutsch–Englisch). Antippen: Paar wechseln oder neues Paar anlegen. Jedes Paar hat eigene Wörter und Listen. Deutsch steht immer oben; Paare ohne Deutsch bekommen Englisch oben. Neue Listen fragen nach dem Sprachpaar. Hinweis: Das aktive Paar wird nicht zwischen Geräten synchronisiert, die Wörter schon.

## Special (Fachbegriffe)
Im Flaggen-Menü gibt es "Special · German" und "Special · English" (Doktorhut-Symbol): Begriff oben, Erklärung darunter. By hand holt eine kostenlose Erklärung aus Wiktionary, With AI lässt Claude Haiku erklären (ca. 0,01 Cent). Import findet Fachbegriffe in Text oder Fotos.
