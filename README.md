# Fun Palace — Architecture in Motion

Interaktive Studienprojekt-Webseite zum **Fun Palace** von **Cedric Price und Joan Littlewood** (1960er-Jahre).

## Tech Stack

- Vite + React
- Three.js via React Three Fiber
- @react-three/drei (OrbitControls, Bounds, Grid, useGLTF)
- Vanilla CSS (responsive)

## Lokal starten

Node.js 20.19+ oder 22.12+ verwenden.

```bash
git clone https://github.com/majakka07/fun-palace.git
cd fun-palace
npm install
npm run dev
```

Danach die von Vite angezeigte lokale URL öffnen (normalerweise http://localhost:5173).

```bash
npm run build
npm run preview
```

## 3D-Modell integrieren

Euer GLB unter `public/models/fun-palace.glb` ablegen. Ohne Datei wird ein **schematischer, frei entworfener Demo-Platzhalter** angezeigt. Dieser ist kein historisch akkurates Fun-Palace-Modell. Siehe `public/models/README.md`.

## Struktur

- `src/App.jsx` – Seiteninhalt und Abschnitte
- `src/ModelExplorer.jsx` – 3D-Szene und Kamerasteuerung
- `src/styles.css` – Design, Layout und responsive Styles
- `public/models/` – GLB-Modelle und Hinweise

## Quellen

- [Canadian Centre for Architecture – Fun Palace Project](https://www.cca.qc.ca/en/archives/380477/cedric-price-fonds/396839/projects/399301/fun-palace-project)
- [MoMA – Cedric Price](https://www.moma.org/collection/works/846)

Die Texte sind als didaktischer Startpunkt geschrieben und sollten im Studienprojekt mit eigener Analyse, Quellen und Bildnachweisen ergänzt werden. Bilder aus Archiven sind nicht automatisch frei nutzbar.
# fun-palace
# fun-palace
