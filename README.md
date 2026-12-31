# GTA VI RENDERER GITHUB

# GTA VI / RAGE Engine Renderer

Web app client-side ultra-leggera che trasforma qualsiasi foto (o scatto in tempo reale tramite **Snapmatic Live**) in uno screenshot 3D in stile **GTA VI / Vice City / RAGE Engine**, con overlay HUD esportabili in alta risoluzione.

## Funzionalità principali

- **Estetica Vice City / GTA VI:** interfaccia dark mode con gradienti tramonto neon, griglia retrò e apertura istantanea (CSS puro inline, zero CDN pesanti).
- **Upload & Snapmatic Live:** caricamento drag-and-drop o scatto diretto dalla fotocamera con mirino neon, cambio camera (frontale/posteriore) e specchiamento selfie automatico.
- **Controlli Motore RAGE:**
  - Preset grafici (*GTA VI RAGE 9*, *Vice City Neon*, *Los Santos Classic*).
  - Illuminazione configurabile (*Tramonto*, *Notte*, *Nuvoloso*, *Giorno*).
  - Slider di intensità poligonale.
  - **Gestione Sfondo:** scelta tra *Mantieni originale* (blocca layout ed edifici) e *Cambia in stile GTA*.
  - Prompt avanzato espandibile e modificabile manualmente.
- **Integrazione Gemini AI:** compressione automatica lato client (max 1024px, JPEG 0.85), campo API Key opzionale salvato in `localStorage` e banner errori/debug visibile.
- **Slider Prima/Dopo:** divisore interattivo trascinabile per confrontare foto originale e render 3D.
- **Overlay HUD esportabili in PNG HD:**
  - Minimappa Radar a 3 modalità: *Nessuna*, *Strade GTA VI* (vettoriale), *Strade Reali (GPS)* con `navigator.geolocation` e fallback vettoriale sicuro.
  - Stelle sospetto (0–5).
  - Timbri opzionali (*WASTED*, *MISSION PASSED*, *RESPECT +*).
  - Watermark **`GTA VI MN`**.
- **Export PNG affidabile:** esportazione su Canvas HD con `toBlob()`, protezione CORS/Tainted Canvas e modale di fallback per mobile o iframe sandboxati.
- **Effetti Sonori Web Audio:** feedback sonori sintetizzati stile menu GTA attivabili/disattivabili.


Web app statica e PWA Android per **GitHub Pages** con interfaccia Vice City / RAGE Engine allineata a `ONLY_GEMINI`, selettore multi-motore (**Filtro Locale Canvas**, **Pollinations AI**, **Gemini API opzionale in localStorage**), overlay HUD, radar GTA VI / GPS, stelle sospetto, timbri, watermark `GTA VI MN` ed export PNG HD.

## File inclusi
- `index.html`
- `manifest.json`
- `sw.js`
- `icon-192.png`
- `icon-512.png`
- `README.md`
