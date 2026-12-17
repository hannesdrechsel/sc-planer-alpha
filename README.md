# S&C Planer Alpha (v2.0-alpha.1) — GitHub Pages Deploy

Dieser Ordner (`alpha_pwa/`) enthält **ausschließlich** die fertige, öffentliche PWA-Version ohne interne Skripte und ohne Testdaten.

## 1. Einmaliges Deployment auf GitHub Pages (ca. 2 Minuten)

1. Erstelle auf GitHub ein neues **öffentliches** Repository (z. B. `sc-planer-alpha`, ohne README/License).
2. Führe im Terminal innerhalb dieses `alpha_pwa/` Ordners aus:

```bash
cd "/Users/hannesdrechsel/Documents/AGY_Projekte/Trainingsplanung/alpha_pwa"
git init
git branch -M main
git add .
git commit -m "Release v2.0-alpha.1"
git remote add origin https://github.com/<DEIN-USERNAME>/sc-planer-alpha.git
git push -u origin main
```

3. Öffne auf GitHub **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` · **Folder:** `/ (root)` → **Save**
4. Nach ca. 30–60 Sekunden ist deine Alpha-App live unter:
   `https://<DEIN-USERNAME>.github.io/sc-planer-alpha/`

## 2. Zukünftige Alpha-Updates ausrollen

Jedes Mal, wenn du Änderungen gemacht hast:

```bash
python3 scripts/build_alpha_pwa.py --version v2.0-alpha.2
cd "/Users/hannesdrechsel/Documents/AGY_Projekte/Trainingsplanung/alpha_pwa"
git add .
git commit -m "Release v2.0-alpha.2"
git push
```

Alle Tester erhalten beim nächsten Öffnen (sobald sie online sind) automatisch den Hinweis **„Neue Version verfügbar → Jetzt aktualisieren“** — ihre lokal in IndexedDB gespeicherten Teams, Athleten und Pläne bleiben dabei vollständig erhalten.

## 3. Kurze Nachricht für deine Alpha-Tester (Copy & Paste)

> **S&C Planer Alpha — Testzugang**
> Link: `https://<DEIN-USERNAME>.github.io/sc-planer-alpha/`
>
> **Installation als App:**
> - **Mac / Windows (Chrome / Edge):** Link öffnen und rechts in der Adressleiste auf das **Installieren-Symbol** klicken.
> - **iPad / iPhone / Mac Safari:** Über **Teilen → Zum Home-Bildschirm / Zum Dock hinzufügen**.
>
> **Datenschutz & Offline-Betrieb:** Alle Daten bleiben zu 100% lokal auf deinem Gerät (IndexedDB) und funktionieren komplett offline in der Halle/im Kraftraum. Updates kommen automatisch. Für die Alpha-Phase empfiehlt sich ab und zu ein kurzes Backup über **Backup ▾ → JSON Backup exportieren**.
