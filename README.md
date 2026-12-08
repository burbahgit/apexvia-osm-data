# Apexvia OSM data — Turkey points of interest and road grid

Fuel stations, lodging and cafés in Turkey, and a road-class grid with mountain passes, extracted
from [OpenStreetMap](https://www.openstreetmap.org/). These are the exact datasets bundled in the
Apexvia Android app, published here as required by the Open Database License.

[Türkçe açıklama aşağıda.](#türkçe)

## Contents

| File | What it is |
|---|---|
| `assets/poi/tr-poi.json` | The dataset: 36,572 places (11,949 fuel stations, 10,909 places to stay, 13,714 cafés) |
| `scripts/build-poi-dataset.mjs` | The script that produces the dataset |
| `assets/roads/tr-roads.json` | Road grid: 1,709,887 cells of about 250 m with road class and poor surface, 133,346 built-up cells, 37,596 coastal cells (within 1 km of the sea) and 249 mountain passes (missing pass elevations filled from SRTM, public domain, NASA/USGS) (OSM data as of 2026-11-24T21:21:23Z) |
| `scripts/roads/build_road_grid.py` | The script that produces the road grid |
| `assets/roads/tr-border.json` | Turkey's border including territorial waters (OSM relation 174737), simplified to about 100 m; the app checks that a route does not cross into another country |
| `scripts/roads/build_border.py` | The script that produces the border file |
| `assets/rider/tr-rider-points.json` | Rider points: places motorcyclists know (must-ride roads, passes, lakes, parks, viewpoints), chosen by hand; position, type and elevation from OSM, each linked to its OSM element |
| `LICENSE-DATA.md` | Data licence (ODbL 1.0) |
| `LICENSE` | Script licence (MIT) |

- Generated: 2026-11-25T09:26:47.023Z
- OpenStreetMap data as of: 2026-11-25T09:22:51Z

## Source

Three queries to the public [Overpass API](https://overpass-api.de/), each limited to the area
`["ISO3166-1"="TR"][admin_level=2]`, returning `out center tags`:

| Category | Overpass selector |
|---|---|
| Fuel stations | `nwr[amenity=fuel]` |
| Lodging | `nwr[tourism~"^(hotel\|motel\|guest_house\|hostel\|apartment)$"]` |
| Cafés | `nwr[amenity=cafe]` |

## Processing

- Places with a `disused:`, `abandoned:` or `was:` tag prefix are removed.
- Fuel stations that sell only LPG or CNG are removed, because a motorcycle cannot refuel there:
  either their `fuel:*=yes` tags list only `fuel:lpg`/`fuel:cng`, or they have no `fuel:*` tags and
  their name, brand or operator is an autogas brand (Aygaz, Milangaz, İpragaz, Mogaz, Likitgaz,
  "otogaz", "autogas", "LPG") with no sign of petrol ("petrol", "akaryakıt", or a petrol brand such
  as GO, Opet, Shell, BP, Total, Aytemiz). When `fuel:*` tags exist, the name rule is not used.
- Ways and relations are reduced to their centre point.
- When the same place appears twice in one category with the same name (ignoring case and the
  Turkish dotted and dotless i) and at most 40 m apart, usually as a point and as its building or
  area, only one record is kept: the point if there is one. A missing brand or phone number is
  taken from the removed record. Places without a name are never merged.
- Coordinates are rounded to 5 decimal places (about 1 m).
- Only these tags are kept: name (`name:tr`, else `name`), brand (`brand`, else `operator`; fuel
  stations only) and phone (`phone`, else `contact:phone`).

## Format

```json
{
  "generatedAt": "ISO 8601 time of the run",
  "osmBase": "ISO 8601 time of the OpenStreetMap data",
  "attribution": "© OpenStreetMap contributors, ODbL",
  "counts": { "gasStation": 0, "lodging": 0, "restStop": 0 },
  "places": [["n123", "g", 39.92077, 32.85411, "Name", "Brand", "+90 …"]]
}
```

Each place is `[id, category, latitude, longitude, name, brand, phone]`. `id` is the OpenStreetMap
element type (`n` node, `w` way, `r` relation) followed by its id, so `n123` is
<https://www.openstreetmap.org/node/123>. `category` is `g` fuel station, `l` lodging or `r` café.
Missing values are `null`. Older files have no `osmBase`.

## Regenerating

Requires Node.js 18 or newer; there are no dependencies. The script also needs
`scripts/poi-dedupe.cjs` next to it.

```sh
node scripts/build-poi-dataset.mjs
```

The script overwrites `assets/poi/tr-poi.json`. It tries several public Overpass servers in turn
and refuses to write a file if a category comes back with far fewer places than expected (a
server that does not know the Turkey area answers with an empty list).

## Road grid

Source: the Geofabrik extract of Turkey (`turkey-latest.osm.pbf`, MD5-checked), processed with
[pyosmium](https://osmcode.org/pyosmium/).

- Roads tagged `highway=motorway|trunk|primary|secondary|tertiary|unclassified` (and their
  `_link` variants) are drawn onto a grid of 0.00225° latitude × 0.003° longitude (about 250 m).
- Each cell holds 6 bits: which classes pass through it (bit 0 motorway, 1 trunk, 2 primary,
  3 secondary, 4 tertiary/unclassified) and whether any of those roads has a poor surface
  (bit 5: `surface` or `smoothness` in unpaved, gravel, fine_gravel, dirt, ground, earth, mud, sand,
  compacted, bad, very_bad, horrible, very_horrible, impassable).
- `passes` lists nodes tagged `mountain_pass=yes` as `[latitude, longitude]` (5 decimals).
- `grid` is base64: rows in increasing latitude; each row is `varint(latitude index − previous)`,
  `varint(cell count)`, then for each cell `varint((longitude index − previous) × 64 + value)` (the
  first cell of a row stores its longitude index itself). Indices are `floor(coordinate / cell size)`.
- `urban` lists built-up cells in the same row layout, without a value (each cell is
  `varint(longitude index − previous)`). A cell is built-up when a junction road passes through it
  (`highway=*_link` or `junction=roundabout|circular`) or when it holds at least 750 m of
  `highway=residential|living_street` (each segment counted in the cell of its midpoint). The app
  does not count bends in these cells as curves (ramps, roundabouts and street corners).

Regenerate with Python 3.10+ and `pip install osmium`: `python scripts/roads/build_road_grid.py`
(downloads the extract, about 650 MB, into `.cache/osm/`).

## Licence

**Data:** © OpenStreetMap contributors. The dataset is made available under the
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL); its individual
contents are under the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
See `LICENSE-DATA.md` and <https://www.openstreetmap.org/copyright>. If you use it, credit
"© OpenStreetMap contributors", and share any database you derive from it under the ODbL.

**Script:** MIT, see `LICENSE`.

This project is not affiliated with or endorsed by the OpenStreetMap Foundation.

---

## Türkçe

Türkiye'deki benzin istasyonları, konaklama yerleri ve kafeler;
[OpenStreetMap](https://www.openstreetmap.org/)'ten çıkarılmıştır. Apexvia Android uygulamasının
içinde gelen verinin birebir aynısıdır ve Açık Veritabanı Lisansı (ODbL) gereği burada yayınlanır.

**İçerik**

- `assets/poi/tr-poi.json`: veri dosyası. 36.572 yer (11.949 benzin istasyonu,
  10.909 konaklama, 13.714 kafe).
- `scripts/build-poi-dataset.mjs`: dosyayı üreten betik.
- `assets/roads/tr-roads.json`: yol ızgarası. Yaklaşık 250 m'lik 1.709.887 hücrede yol sınıfı ve
  kötü yüzey, 133.346 yerleşim hücresi, 37.596 sahil hücresi (denize 1 km içinde), ayrıca 249 dağ geçidi (OSM'de yüksekliği olmayan geçitlere SRTM yüksekliği; kamu malı, NASA/USGS) (OpenStreetMap
  verisinin tarihi: 2026-11-24T21:21:23Z).
- `scripts/roads/build_road_grid.py`: ızgarayı üreten betik.
- `assets/roads/tr-border.json`: Türkiye sınırı, karasuları dahil (OSM ilişkisi 174737), ~100 m'ye sadeleştirilmiş; uygulama
  rotanın başka bir ülkeye geçmediğini buradan denetler.
- `scripts/roads/build_border.py`: sınır dosyasını üreten betik.
- `assets/rider/tr-rider-points.json`: sürücü noktaları, motorcuların bildiği yerler (motorcu yolu, geçit, göl, park, manzara); elle seçilir,
  konum, tür ve yükseklik OSM'den, her biri OSM öğesine bağlı.
- `LICENSE-DATA.md`: veri lisansı (ODbL 1.0). `LICENSE`: betik lisansı (MIT).
- Üretim zamanı: 2026-11-25T09:26:47.023Z. OpenStreetMap verisinin tarihi: 2026-11-25T09:22:51Z.

**Kaynak ve işleme**

Veri, herkese açık Overpass API'den Türkiye alanıyla sınırlı üç sorguyla alınır (sorgular yukarıdaki
tabloda). Kapanmış yerler (`disused:`, `abandoned:`, `was:` önekli etiketler) ve yalnız LPG/CNG
satan istasyonlar çıkarılır; motosiklet bu istasyonlarda yakıt alamaz. Yalnız LPG/CNG satan
istasyon şöyle belirlenir: yakıt etiketlerinde `yes` olanlar yalnız `fuel:lpg`/`fuel:cng` ise ya
da hiç yakıt etiketi yokken adı, markası veya işletmecisi bir otogaz markasıysa ve benzin işareti
("petrol", "akaryakıt", GO, Opet, Shell gibi bir akaryakıt markası) taşımıyorsa. Koordinatlar
virgülden sonra 5 basamağa (yaklaşık 1 m) yuvarlanır. Aynı kategoride, aynı adla (büyük/küçük harf
ve noktalı/noktasız i farkı gözetilmeden) ve en fazla 40 m arayla iki kez geçen yerler (çoğunlukla
bir nokta ve onun binası ya da alanı) teke indirilir; varsa nokta kaydı tutulur, eksik marka veya
telefon silinen kayıttan alınır. Adsız yerler birleştirilmez. Yalnız ad, marka (yalnız benzin istasyonları)
ve telefon tutulur.

**Yeniden üretme**

Node.js 18 veya üstü yeterlidir, bağımlılık yoktur: `node scripts/build-poi-dataset.mjs`
(`scripts/poi-dedupe.cjs` aynı klasörde olmalı). Betik
`assets/poi/tr-poi.json` dosyasının üzerine yazar. Bir kategori beklenenden çok az yerle dönerse
dosyayı yazmaz.

**Yol ızgarası**

Kaynak: Geofabrik'in Türkiye özeti (`turkey-latest.osm.pbf`, MD5 doğrulanır), pyosmium ile işlenir.
`highway=motorway|trunk|primary|secondary|tertiary|unclassified` (ve `_link` türleri) etiketli yollar
0,00225° enlem × 0,003° boylamlık (yaklaşık 250 m) ızgaraya işlenir. Her hücrede 6 bit bulunur:
hücreden geçen yol sınıfları (bit 0 otoyol, 1 trunk, 2 primary, 3 secondary, 4 tertiary/unclassified)
ve bu yollardan birinin yüzeyinin kötü olup olmadığı (bit 5). `passes`, `mountain_pass=yes` etiketli
noktaları `[enlem, boylam]` olarak listeler. `urban`, yerleşim hücrelerini listeler: hücreden kavşak
bağlantı yolu (`highway=*_link`) ya da göbek (`junction=roundabout|circular`) geçiyorsa ya da hücrede
en az 750 m `highway=residential|living_street` varsa (her bölüm orta noktasının hücresine sayılır).
Uygulama bu hücrelerdeki dönüşleri viraj saymaz (rampa, göbek, sokak köşesi). Kodlama İngilizce bölümde. Yeniden üretmek için Python
3.10+ ve `pip install osmium`: `python scripts/roads/build_road_grid.py` (kaynak dosyayı, yaklaşık
650 MB, `.cache/osm/` altına indirir).

**Lisans**

Veri: © OpenStreetMap katkıda bulunanlar. Veritabanı
[Açık Veritabanı Lisansı 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (ODbL), tek tek
içerikler [Veritabanı İçerik Lisansı 1.0](https://opendatacommons.org/licenses/dbcl/1-0/) (DbCL)
altındadır. Kullanırsanız "© OpenStreetMap katkıda bulunanlar" atfını verin; bu veriden
türettiğiniz veritabanlarını da ODbL ile paylaşın. Ayrıntı: <https://www.openstreetmap.org/copyright>.

Betik: MIT (`LICENSE`).

Bu proje OpenStreetMap Vakfı ile bağlantılı değildir ve vakıf tarafından onaylanmamıştır.
