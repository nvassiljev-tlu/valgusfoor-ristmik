# Andmete liikumine

Kogu foorikava arvutatakse veebilehel. ESP8266 plaadid ristmikust midagi ei tea: leht ütleb igale
plaadile USB kaudu, millised tema viiest tulest põlevad.

![Andmete liikumise skeem](andmevoog.svg)

## Üksused ja andmed

| Kust → kuhu | Mis liigub | Millal |
|---|---|---|
| ajaserver → leht | kellaaeg, nt `ts=1794916800.123` | lehe avamisel ja iga 5 min tagant |
| kasutaja → leht | režiim (automaatne, hommik, päev, õhtu, öö), millist foori iga plaat näitab | nupuvajutusel |
| `junction.js` → juhtloogika | foorid, ülekäigud, vastuolulised suunad, faasid, ajakava | lehe laadimisel |
| juhtloogika → ekraan ja plaadid | iga foori olek, nt `{ F3: "110", Ü8: "10", … }` | pidevalt, plaatidele iga 50 ms |
| leht → plaat (USB) | `KES?`, `MAARA:F3,U8`, `TULED:11010` | ühendamisel, valiku muutmisel, oleku muutusel ja iga 1 s |
| plaat → leht (USB) | `READY`, `SEADE:…`, `OK …`, `VIGA …`, `RIKE` | käivitusel, vastusena või rikke korral |
| leht → relee → teised lehed | `reziim`, `tere`, `olek` (JSON) | režiimi muutusel ja ruumiga liitumisel |

## Paketid lehe ja plaadi vahel

Tekstiread üle USB jadapordi: 115200 baudi, 8N1, iga rida lõpeb `\n`-ga. Ainult ASCII, seega `Ü8`
asemel `U8`. Näiteks `TULED:11010\n` on 12 baiti ja võtab juhtmes umbes 1 ms.

| Suund | Pakett | Tähendus |
|---|---|---|
| leht → plaat | `KES?` | küsib plaadi kiibi numbrit ja meelde jäetud foori |
| leht → plaat | `MAARA:F3,U8` | plaat näitab foori F3 ja ülekäiku Ü8 ning jätab selle välkmällu meelde |
| leht → plaat | `TULED:11010` | viie tule olek, vt allpool |
| plaat → leht | `READY` | plaat käivitus; leht saadab `MAARA` ja `TULED` uuesti |
| plaat → leht | `SEADE:3F2A1C,F3,U8` | vastus `KES?`-le: kiibi number ja meelde jäetud foor (`-` = pole) |
| plaat → leht | `OK TULED:11010` | käsk täideti; sama oleku kordusele vastust ei tule |
| plaat → leht | `VIGA TULED:9` | tundmatu käsk või vale väärtus |
| plaat → leht | `RIKE` | lehelt pole 5 s midagi tulnud; plaat vilgutab autodele kollast |

`TULED:` järel on viis numbrit: autode punane (D3), kollane (D4), roheline (D5), jalakäijate punane
(D1), roheline (D2). `0` = kustus, `1` = põleb, `2` = vilgub.

| Pakett | Autode foor | Jalakäijate foor |
|---|---|---|
| `TULED:00110` | roheline | punane |
| `TULED:00210` | vilkuv roheline | punane |
| `TULED:01010` | kollane | punane |
| `TULED:10010` | punane | punane |
| `TULED:11010` | punane + kollane | punane |
| `TULED:10001` | punane | roheline |
| `TULED:10002` | punane | vilkuv roheline |
| `TULED:02000` | vilkuv kollane (öörežiim) | kustus |

## Ühendamine

```mermaid
sequenceDiagram
    actor K as Kasutaja
    participant L as Leht
    participant P as ESP8266
    K->>L: „+ Ühenda ESP“ ja pordi valik
    L->>P: KES?
    P-->>L: SEADE:3F2A1C,-,-
    Note over L: plaat ei mäleta midagi, leht annab esimese vaba foori
    L->>P: MAARA:F1,U1
    P-->>L: OK MAARA:F1,U1
    L->>P: TULED:00110
    P-->>L: OK TULED:00110
    loop iga 1 s, kuni olek on sama
        L->>P: TULED:00110
    end
    Note over L,P: lehelt ei tule 5 s ühtegi rida
    P-->>L: RIKE
```

Kui plaat ühendatakse hiljem uuesti (ka teise arvutisse), vastab ta `KES?`-le oma meelde jäetud fooriga,
nt `SEADE:3F2A1C,F3,U8`, ja leht jätkab sellega.

## Kaks plaati töö ajal

Päevarežiim: Seade 1 näitab foori F3 ja ülekäiku Ü8, Seade 2 foori F5 ja ülekäiku Ü2. Aeg on lehe
avamisest, tühi lahter tähendab, et olek ei muutunud. Iga muutuse järel vastab plaat `OK TULED:…`.

| Aeg | Ristmik | Seade 1 (F3 · Ü8) | Seade 2 (F5 · Ü2) |
|---|---|---|---|
| 0 s | foorid lähevad tööle | `TULED:01010` | `TULED:01010` |
| 3 s | | `TULED:10010` | `TULED:10010` |
| 5 s | | | `TULED:11010` |
| 6 s | faas A | `TULED:10001` | `TULED:00110` |
| 26 s | vahetus A → B | | `TULED:00210` |
| 29 s | | | `TULED:01010` |
| 32 s | | | `TULED:10010` |
| 34 s | faas B | | `TULED:10001` |
| 48 s | vahetus B → C | `TULED:10002` | |
| 51 s | | `TULED:10010` | |
| 55 s | | `TULED:11010` | |
| 56 s | faas C | `TULED:00110` | |

Öörežiimi minnes lõpetatakse praegune faas samamoodi ja siis saavad kõik plaadid `TULED:02000`.

## Mitu arvutit

Iga leht arvutab foorid ise, aga tulemus on kõigis arvutites sama:

1. **Ühine kell.** Aeg küsitakse internetist (viga tavaliselt alla 30 ms).
2. **Ühine alguspunkt.** Foorid arvutatakse kohalikust südaööst ajakava järgi, seega on eri ajal
   avatud lehed samas olekus.
3. **Ühised käsud.** Režiimi muutus saadetakse relee kaudu kõigile sama ruumi lehtedele ja hakkab
   kehtima 1,5 s pärast klõpsu, et sõnum jõuaks kõigini.

Relee on vaikimisi [ntfy.sh](https://ntfy.sh), ilma internetita `node server/relay.js` ühes arvutis.

| Sõnum | Millal | Sisu |
|---|---|---|
| `reziim` | kasutaja valis režiimi | kehtimise hetk, režiim ja kontrolleri olek sel hetkel |
| `tere` | leht liitus ruumiga | saatja tunnus |
| `olek` | vastus `tere`-le | praegune režiim ja kontrolleri olek |

Näide: käsitsi öörežiim, kehtib 23.11.2026 kell 12:50:25,790.

```json
{"v":1,"t":"reziim","id":"t9gtz1xjzdrm","from":"0q6o1cus683v","at":1795431025790.1,"auto":false,"mode":"oo",
 "snap":{"wanted":"paev","mode":"paev","cycleStart":1795431002000,
         "seg":{"type":"change","stage":0,"next":1,"start":1795431022000,"duration":8000}}}
```

```mermaid
sequenceDiagram
    participant A as Arvuti 1
    participant R as Relee
    participant B as Arvuti 2
    B->>R: tere
    R-->>A: tere
    A->>R: olek
    R-->>B: olek
    Note over A: kasutaja vajutab „Öö“
    A->>R: reziim (öö, kehtib 1,5 s pärast)
    R-->>B: reziim
    Note over A,B: samal hetkel alustavad mõlemad üleminekut öörežiimile
```

Kogu side plaatidega on lehel plokis „Side seadmetega“ ja nupp „Salvesta logi“ salvestab selle failina.
