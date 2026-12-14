# Interaktivní webová mapa hradu Stražiště a kostela sv. Andělů strážných
Semestrální práce v rámci předmětu KGI/VYGEO, Univerzita Palackého v Olomouci.
Interaktivní webová mapa je publikovaná přes GitHub Pages.

## Github pages URL:
https://vmachota.github.io/VYGEO_semestralka/

## Technologické řešení
- **Technologie:** HTML, CSS, JavaScript a knihovna [Leaflet](https://leafletjs.com/)
- **Data:** tematické vrstvy ve formátu GeoJSON, fotografie ve formátu WebP
- **Podkladové mapy:** OpenStreetMap a satelitní snímky Esri
- **Ortofoto:** vlastní dlaždice, připravené z formátu MBTiles skriptem v Pythonu
- **Funkce:** zapínání vrstev, vyskakovací okna s fotografiemi a zobrazení přizpůsobené mobilům

### Struktura projektu

```
├── index.html      # kostra stránky a tematický text
├── css/style.css   # vzhled a responzivní rozložení
├── js/             # aplikační logika
├── data/
│   ├── *.geojson   # vektorové vrstvy
│   ├── tiles/      # dlaždice ortofota {z}/{x}/{y}.webp
│   ├── foto/       # fotografie do vyskakovacích oken
│   └── ikony/      # mapové znaky
└── tools/          # pomocný skript pro dlaždice
```

| Skript | Funkce |
|---|---|
| `config.js` | nastavení mapy, podkladů, vrstev a znaků |
| `main.js` | inicializace mapy a omezení pohybu na zájmové území |
| `basemaps.js` | podkladové mapy a ortofoto |
| `layers.js` | načtení GeoJSON a vytvoření vrstev |
| `symbols.js` | generování mapových znaků |
| `toc.js` | obsah mapy s legendou a přepínači |
| `popup.js` | vyskakovací okna s názvem a fotografií |
| `lightbox.js` | zvětšení fotografie |
| `panels.js` | boční panely a spodní panel na telefonu |

### Mapové vrstvy
- **Podklady:** OpenStreetMap, satelitní snímky Esri
- **Snímky:** vlastní ortofoto
- **Tematické vrstvy:** zastavení křížové cesty, kříže, jeskyně, stezka, kostel, hrobka, hřbitov

### Zpracování ortofota
Ortofoto je uloženo ve formátu MBTiles. Skript `tools/mbtiles_to_tiles.py` ho rozbalí do složek, které lze načítat ze statického hostingu. Dlaždice nepřekódovává a převádí osu Y ze schématu TMS na XYZ.

### Úprava obsahu
Novou vrstvu přidáte uložením GeoJSON do `data/` a zápisem do pole `layers` v `js/config.js`. Atribut `nazev` určuje popisek prvku, atribut `foto` cestu k fotografii.

## Autoři
V. Machota, N. Boháčová, S. Chromá, A. Till
