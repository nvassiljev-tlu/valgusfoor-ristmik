# Elektriskeem

Iga füüsiline foor on üks ESP8266 arendusplaat (NodeMCU 1.0, ESP-12E), viis LED-i ja viis takistit.
Toide ja andmed tulevad arvutist sama USB-kaabli kaudu.

![Elektriskeem: NodeMCU, viis LED-i ja takistid](elektriskeem.svg)

## Ühendused

| Tuli | Plaadi viik | Takisti | Muutuja sketšis |
|---|---|---|---|
| Autode punane | D3 | 220 Ω | `carRed` |
| Autode kollane | D4 | 220 Ω | `carYellow` |
| Autode roheline | D5 | 220 Ω | `carGreen` |
| Jalakäijate punane | D1 | 220 Ω | `pedRed` |
| Jalakäijate roheline | D2 | 220 Ω | `pedGreen` |
| Kõigi LED-ide miinus | GND | - | - |

Iga LED: **viik → takisti → LED-i pikk jalg (+) → LED-i lühike jalg (-) → GND**. Kui viik on HIGH
(3,3 V), LED põleb. Vool on (3,3 V - 2,0 V) / 220 Ω ≈ 6 mA, viik talub kuni 12 mA.

## Komponendid ühe foori kohta

| Kogus | Komponent | Märkus |
|---|---|---|
| 1 | ESP8266 arendusplaat NodeMCU 1.0 (ESP-12E) | |
| 2 | punane LED, 5 mm | autodele ja jalakäijatele |
| 1 | kollane LED, 5 mm | |
| 2 | roheline LED, 5 mm | autodele ja jalakäijatele |
| 5 | takisti 220 Ω | sobib 150-330 Ω |
| 1 | protoboard | LED-id ja takistid on sellele joodetud |
| 6 | juhe Dupont-pesaga („emane“) | protoboardilt NodeMCU viikudele D1-D5 ja GND |
| 1 | papist karp, kuumliim | korpus |
| 1 | micro-USB **andmekaabel** | ainult laadimiseks mõeldud kaabliga arvuti plaati ei näe |

## Kokkupanek ja korpus

LED-id ja takistid on joodetud protoboardile, juhtmed on Dupont-pesadega lükatud NodeMCU viikude peale.
Painuta LED-i jalg enne jootmist ümber takisti jala, muidu võib jootekoht lahti tulla.

Mõlemad foorid on papist karbis, NodeMCU ja protoboard on kuumliimiga kinni. Karp on kerge, papp
summutab löögi ja kuumliim hoiab plaate paigal. Mõlemad foorid kukutati 30 cm kõrguselt ja töötasid
edasi. Kui pärast kukkumist mõni tuli ei põle, vaata kõigepealt Dupont-pesasid.

Autode foor (punane, kollane, roheline) on karbi pealmisel küljel, jalakäijate foor (punane, roheline)
külgseinal. USB-kaabel tuleb välja karbi otsast. Teine foor on samasugune.

| Üldvaade | USB-kaabli pool |
|---|---|
| ![Foor papist karbis: autode ja jalakäijate tuled](foor.jpg) | ![Karbi ots, kust tuleb USB-kaabel](foor-usb.jpg) |

## Kontroll enne veebilehe kasutamist

1. Laadi `sketch_valgusfoor/sketch_valgusfoor.ino` plaadile.
2. Ava Arduino IDE Serial Monitor: 115200 baudi, „New Line“. Plaat kirjutab `READY` ja autode kollane
   vilgub.
3. Saada `KES?` - plaat vastab kiibi numbriga, nt `SEADE:3F2A1C,-,-`.
4. Saada ükshaaval `TULED:10000`, `TULED:01000`, `TULED:00100`, `TULED:00010`, `TULED:00001` - iga
   kord põleb ainult üks LED. `TULED:11111` - kõik põlevad, `TULED:00000` - kõik kustus.
5. Kui 5 s jooksul uut käsku ei tule, kirjutab plaat `RIKE` ja vilgutab kollast. Nii peabki.
6. Sulge Serial Monitor, sest porti saab korraga kasutada ainult üks programm.

## Kui plaat ei käivitu

D3 ja D4 (kiibi viigud GPIO0 ja GPIO2) peavad plaadi sisselülitamisel olema HIGH. LED võib neid GND
poole tõmmata ja mõni plaat jääb siis püsivara laadimise režiimi: `READY`-t ei tule. Siis tõsta
autode punane D7-le ja kollane D6-le ning muuda sketšis:

```cpp
const int carRed = D7;
const int carYellow = D6;
```

D4 küljes on ka plaadi enda sinine LED. See põleb, kui autode kollane on kustus, ja see on normaalne.
