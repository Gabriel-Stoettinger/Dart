# Dart-Zähler auf GitHub Pages – Anleitung

So läuft der Dart-Zähler als App auf dem iPad, auch ohne Internet.
Einmalig ca. 10 Minuten. Am einfachsten geht das Hochladen am PC oder Mac.

## 1. GitHub-Konto
Auf https://github.com anmelden oder kostenlos registrieren.

## 2. Neues Repository anlegen
1. Oben rechts auf **+** → **New repository**.
2. Name: `dart-zaehler`
3. **Public** auswählen. GitHub Pages ist im Gratis-Konto nur für öffentliche Repositories verfügbar.
   Öffentlich ist nur der Programmcode. Deine Spielstände und Spielerprofile bleiben auf dem iPad.
4. **Create repository** klicken.

## 3. Dateien hochladen
1. Auf der neuen Seite auf den Link **uploading an existing file** klicken.
2. Die ZIP-Datei entpacken und den **Inhalt** des Ordners `dart-zaehler` (alle Dateien und den Ordner `fonts`) ins Fenster ziehen.
   Wichtig: `index.html` muss ganz oben liegen, nicht in einem Unterordner.
3. Unten auf **Commit changes** klicken.

## 4. GitHub Pages einschalten
1. Im Repository auf **Settings** → links **Pages**.
2. Bei *Source*: **Deploy from a branch**, Branch **main**, Ordner **/ (root)** → **Save**.
3. Nach 1–2 Minuten erscheint oben die Adresse, z. B.
   `https://DEIN-BENUTZERNAME.github.io/dart-zaehler/`

## 5. Auf dem iPad installieren
1. Die Adresse in **Safari** öffnen (mit Internet).
2. Auf **Teilen** (Quadrat mit Pfeil) → **Zum Home-Bildschirm** → **Hinzufügen**.
3. Ab jetzt über das Dartscheiben-Symbol starten. Nach dem ersten Öffnen funktioniert die App auch offline.

## Updates einspielen
1. Die neue `index.html` im Repository hochladen (wie in Schritt 3).
2. In `sw.js` die Zeile `const VERSION = 'dart-v2';` hochzählen (z. B. `dart-v3`).
3. Auf dem iPad die App mit Internet **zweimal** öffnen. Beim zweiten Mal ist die neue Version da.

## Gut zu wissen
- Spielstände und Spielerprofile werden nur auf dem jeweiligen Gerät gespeichert.
- Wenn du in den iPad-Einstellungen die Safari-Website-Daten löschst, sind auch die Profile weg.
- Die Version auf claude.ai und die GitHub-Version haben getrennte Daten.
