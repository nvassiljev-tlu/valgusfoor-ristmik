# Valgusfoor - Paldiski mnt / Endla tn / Mustamäe tee ristmik

Kursuse kokkuvõttev liiklusprojekt (2 osalejat).

Veebileht näitab kogu ristmikku reaalajas: 8 autode foori (F1-F8, fotol punased kastid) ja 9
ülekäiguraja jalakäijate foorid (Ü1-Ü9, fotol kollased kastid). Iga USB-ga ühendatud ESP8266 plaat on
füüsiline foor, mis näitab üht ristmiku foori. Füüsilisi foore on kaks, üks kummagi osaleja kohta.

![Ristmik: kollased = ülekäigurajad, punased = autode foorid](photo_2026-11-09_13-01-32.jpg)

## Käivitamine

1. Ava `index.html` **Chrome'is või Edge'is** (USB-ühendus ehk Web Serial töötab ainult neis).
2. Ühenda plaat USB-kaabliga, vajuta **„+ Ühenda ESP“** ja vali port.
3. Vali seadme juures, millist autode foori ja ülekäiku plaat näitab. Plaat jätab valiku meelde.

Lehe võib avada mitmes arvutis, igaühe küljes oma plaadid. Arvutid on samas taktis, sest foorid
arvutatakse internetist võetud kellaaja järgi. Kui arvutid on samas **ruumis** („Uus ruum“ /
„Ühenda“), jõuab ka käsitsi valitud režiim kõigisse samal hetkel.

Täielik juhend: [docs/installijuhend.md](docs/installijuhend.md).

## Režiimid

| Režiim | Aeg (automaatrežiimis) | Faasi A / B / C roheline |
|---|---|---|
| Hommik | 06:00-10:00 | 28 / 22 / 10 s - kesklinna poole sõitjad eelisjärjekorras |
| Päev | 10:00-16:00 | 20 / 14 / 14 s |
| Õhtu | 16:00-23:00 | 26 / 18 / 18 s - kesklinnast välja sõitjad eelisjärjekorras |
| Öö | 23:00-06:00 | autodele vilkuv kollane, jalakäijate foorid kustu |

„Automaatne“ valib režiimi kellaaja järgi, režiimi saab valida ka käsitsi. Vahetus on alati ohutu:
praegune faas lõpetatakse läbi vilkuva rohelise, kollase ja kõik-punaste.

| Faas | Autode foorid | Jalakäijad saavad rohelise |
|---|---|---|
| A - Paldiski mnt otse | F1, F5, F6 | Ü4, Ü5, Ü7, Ü8, Ü9 |
| B - Mustamäe tee ja vasakpööre Mustamäe teele | F2, F7, F8 | Ü1, Ü2, Ü3, Ü6, Ü7, Ü8, Ü9 |
| C - Endla tn | F3, F4, F6, F8 | Ü2, Ü6 |

## Mida iga foor juhib

Oletus foto põhjal. Kui päriselus on teisiti, muuda `js/junction.js` ja käivita ohutustest.

| Foor | Suund |
|---|---|
| F1 | Paldiski mnt kesklinna poolt - otse Haabersti poole |
| F2 | Paldiski mnt kesklinna poolt - vasakule Mustamäe teele |
| F3 | Endla tn - paremale Paldiski mnt-le kesklinna poole |
| F4 | Endla tn - otse Haabersti poole ja vasakule Mustamäe teele |
| F5 | Paldiski mnt Haabersti poolt - kesklinna poole ja Endlale |
| F6 | Paldiski mnt Haabersti poolt - paremale Mustamäe teele |
| F7 | Mustamäe tee - otse Paldiski mnt-le kesklinna poole |
| F8 | Mustamäe tee - Endlale (kaarjas ühendustee) |

## Dokumentatsioon

- [Elektriskeem](docs/elektriskeem.md) - komponendid, ühendused, korpus
- [Andmete liikumine](docs/andmevoog.md) - üksused, mis andmed ja millal liiguvad, pakettide näited
- [Installijuhend](docs/installijuhend.md) - kuidas lahendus uues kohas tööle panna

## Failid

- `index.html`, `css/style.css` - leht
- `js/junction.js` - ristmiku andmed: foorid, ülekäigud, vastuolulised suunad, faasid, režiimid, ajakava
- `js/controller.js` - foorikontroller; `js/map.js` - kaart; `js/timeline.js` - tsükli ajajoon
- `js/devices.js` - USB-side plaatidega; `js/sync.js` - mitu arvutit; `js/app.js` - lehe loogika
- `server/relay.js` - oma sõnumirelee, kui internetti pole
- `sketch_valgusfoor/` - ESP8266 püsivara
- `test/` - ohutustest (vastuolulised suunad ei saa kunagi korraga rohelist), USB-side, mitu arvutit, relee
