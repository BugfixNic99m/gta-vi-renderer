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

## Struttura del progetto

```text
.
├── index.html   # Web app completa self-contained (HTML + CSS + JS)
├── README.md    # Guida all'uso e alla pubblicazione
└── .gitignore   # File da escludere dal repository
```

## Come pubblicare su GitHub Pages

1. Crea un nuovo repository su GitHub (es. `gta-vi-renderer`).
2. Carica nella root del repository i file `index.html`, `README.md` e `.gitignore`.
3. Vai su **Settings → Pages**.
4. In **Build and deployment**, seleziona:
   - Source: **Deploy from a branch**
   - Branch: **main** / cartella **/ (root)**
5. Clicca **Save** e attendi qualche secondo: il sito sarà online all'indirizzo `https://<tuo-utente>.github.io/<nome-repo>/` in **HTTPS** (necessario per fotocamera e GPS).

## Configurazione API Key (Sicurezza)

> **Importante:** non inserire mai la tua chiave API privata direttamente dentro `index.html` su un repository pubblico.

- Apri la web app nel browser.
- Espandi la sezione **API Key (opzionale)** nel pannello di sinistra.
- Incolla la tua chiave Gemini (ottenibile da Google AI Studio): verrà salvata esclusivamente nel `localStorage` del tuo dispositivo e non lascerà mai il tuo browser se non per chiamare l'endpoint ufficiale di Google.

## Requisiti e compatibilità

- Browser moderno aggiornato (Chrome, Edge, Safari, Firefox).
- **HTTPS** o `localhost` per utilizzare la fotocamera live (`getUserMedia`) e la geolocalizzazione GPS (`navigator.geolocation`).