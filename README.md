# Rechner & Vergleiche

Eine kleine, statische Sammlung interaktiver Rechner – gehostet über **GitHub Pages**.
Keine Build-Tools, kein Framework: nur HTML + JS, direkt im Browser lauffähig.

## Struktur

```
.
├── index.html                     # Startseite mit Links zu allen Rechnern
├── rechner/
│   └── auto-vergleich.html        # Auto: Kauf vs. Leasing vs. Mietwagen
└── Auto_Kauf_Leasing_Mietwagen_Vergleich.xlsx   # Quelldaten (optional)
```

## Lokal ansehen

Einfach `index.html` im Browser öffnen – oder ein kleiner lokaler Server:

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Neuen Rechner hinzufügen

1. Lege die HTML-Datei unter `rechner/` ab, z. B. `rechner/mein-rechner.html`.
2. Ergänze in `index.html` eine neue Karte im `.grid`-Block:

   ```html
   <a class="card" href="rechner/mein-rechner.html">
     <div class="emoji">📈</div>
     <h2>Titel des Rechners</h2>
     <p>Kurze Beschreibung.</p>
     <div class="go">Öffnen →</div>
   </a>
   ```

3. Committen & pushen – GitHub Pages aktualisiert sich automatisch.

## Auf GitHub Pages veröffentlichen

1. Repo auf GitHub anlegen und pushen (siehe Befehle unten).
2. Im Repo: **Settings → Pages → Build and deployment**
   - Source: *Deploy from a branch*
   - Branch: `main` / `/ (root)` → Speichern.
3. Nach ~1 Minute ist die Seite unter
   `https://<dein-user>.github.io/<repo-name>/` erreichbar.
