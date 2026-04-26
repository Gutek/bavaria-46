# Bavaria 46 Speed Predictor / Route Forecast

Prosta statyczna aplikacja HTML + CSS + JavaScript do pracy z polarami Bavaria 46, kalkulacji prędkości, ETA po legach trasy oraz forecastu wiatru z Open-Meteo.

Nie ma build step, bundlera ani backendu. Wystarczy odpalić lokalny serwer HTTP i otworzyć pliki w przeglądarce.

## Pliki

- `index.html` — speed predictor: TWS/TWA → target speed, VMG, polar chart.
- `route-leg.html` — kalkulator pojedynczego odcinka.
- `route.html` — multi-leg route calculator, import GPX, forecast per leg, mapa Leaflet/OpenSeaMap, export CSV.

## Dlaczego nie otwierać po prostu przez `file://`?

Część funkcji używa `fetch`, Leaflet tiles, geolocation i requestów do Open-Meteo. Przeglądarki mogą blokować albo ograniczać takie rzeczy przy otwarciu pliku bezpośrednio z dysku.

Najbezpieczniej uruchomić lokalny serwer HTTP.

---

## Opcja 0: przez `npm start`

W katalogu projektu uruchom:

```bash
npm start
```

Skrypt używa `npx http-server` i wystawia aplikację na porcie `8000`.

Potem otwórz:

```text
http://localhost:8000/route.html
```

---

## Opcja 1: przez `npx http-server`

W katalogu projektu uruchom:

```bash
npx http-server . -p 8000
```

Potem otwórz w przeglądarce:

```text
http://localhost:8000/
```

Bezpośrednie adresy:

```text
http://localhost:8000/index.html
http://localhost:8000/route-leg.html
http://localhost:8000/route.html
```

---

## Opcja 2: przez `npx serve`

```bash
npx serve . -l 8000
```

Potem otwórz:

```text
http://localhost:8000/route.html
```

---

## Opcja 3: czysty Node.js bez instalowania paczek

Jeśli nie chcesz używać `npx`, możesz odpalić mini serwer HTTP jedną komendą Node:

```bash
node -e "const http=require('http'),fs=require('fs'),path=require('path');const types={'.html':'text/html; charset=utf-8','.css':'text/css; charset=utf-8','.js':'text/javascript; charset=utf-8','.gpx':'application/gpx+xml','.xml':'application/xml','.csv':'text/csv; charset=utf-8'};http.createServer((req,res)=>{const url=decodeURIComponent(req.url.split('?')[0]);let file=path.join(process.cwd(),url==='/'?'index.html':url);if(!file.startsWith(process.cwd())){res.writeHead(403);return res.end('Forbidden')}fs.readFile(file,(err,data)=>{if(err){res.writeHead(404);return res.end('Not found')}res.writeHead(200,{'Content-Type':types[path.extname(file)]||'application/octet-stream'});res.end(data)})}).listen(8000,()=>console.log('Open http://localhost:8000/'))"
```

Potem otwórz:

```text
http://localhost:8000/
```

---

## Szybki workflow dla routingu

1. Uruchom lokalny serwer.
2. Otwórz:

   ```text
   http://localhost:8000/route.html
   ```

3. Zaimportuj plik GPX.
4. Ustaw `Route start time`.
5. Kliknij `Fetch weather per leg`.
6. Aplikacja pobierze hourly forecast z Open-Meteo, zrobi 2-pass ETA refinement i pokaże wiatr na mapie.
7. Opcjonalnie kliknij `Export CSV`, żeby zapisać tabelę legów.

## Wymagania

- Node.js z `npx` — dla opcji `http-server` albo `serve`.
- Albo sam Node.js — dla komendy z mini serwerem.
- Dostęp do internetu — dla map Leaflet/OpenStreetMap/OpenSeaMap i Open-Meteo forecast.

## Uwaga nawigacyjna

To jest narzędzie planistyczne / performance helper. Nie zastępuje oficjalnej nawigacji, map morskich, prognoz meteo ani decyzji skippera.
