# Installijuhend

Kuidas lahendus nullist tööle panna: püsivara plaatidele, veebileht arvutisse ja soovi korral mitu
arvutit koos.

## Mida on vaja

| Mis | Milleks | Märkus |
|---|---|---|
| Arvuti (Windows, macOS või Linux) | veebileht ja plaatide USB-ühendus | |
| Google Chrome või Microsoft Edge | veebileht | USB-ühendus (Web Serial) töötab ainult neis |
| [Arduino IDE 2](https://www.arduino.cc/en/software) | püsivara laadimine plaatidele | vaja ainult seadistamisel |
| ESP8266 plaat, 5 LED-i, 5 takistit, juhtmed | iga füüsiline foor | vt [komponendid](elektriskeem.md#komponendid-ühe-foori-kohta) |
| micro-USB **andmekaabel** | toide ja andmed | ainult laadimiseks mõeldud kaabliga arvuti plaati ei näe |
| Internet | õige kellaaeg ja mitme arvuti ruum | ilma internetita töötab leht arvuti kella järgi |
| [Node.js](https://nodejs.org) 22+ | ainult testid ja oma relee | lehe kasutamiseks pole vaja |

## 1. Kood

Repo on privaatne, kloonimiseks on vaja ligipääsu (küsi meeskonnalt):

```bash
git clone https://github.com/nvassiljev-tlu/valgusfoor-ristmik.git
```

Teine võimalus: GitHubis **Code → Download ZIP**. Midagi pole vaja paigaldada ega kompileerida.

## 2. Riistvara

Pane iga foor kokku [elektriskeemi](elektriskeem.md) järgi: autode punane, kollane ja roheline D3, D4,
D5 külge, jalakäijate punane ja roheline D1, D2 külge, kõigi LED-ide miinus GND-sse. Igal LED-il on
jadamisi 220 Ω takisti.

## 3. Püsivara plaatidele

Iga plaadiga üks kord ja uuesti siis, kui `sketch_valgusfoor.ino` muutub.

1. Ava Arduino IDE ja lisa **File → Preferences → Additional boards manager URLs** väljale
   `https://arduino.esp8266.com/stable/package_esp8266com_index.json`.
2. **Tools → Board → Boards Manager**: otsi `esp8266` ja paigalda **esp8266 by ESP8266 Community**.
3. Vali **Tools → Board → esp8266 → NodeMCU 1.0 (ESP-12E Module)**.
4. Ühenda plaat ja vali **Tools → Port** alt selle port (Windowsis nt `COM3`). Kui pole kindel, tõmba
   plaat lahti ja vaata, milline port kaob.
5. Ava `sketch_valgusfoor/sketch_valgusfoor.ino` ja vajuta **Upload**.
6. Kontrolli plaati Serial Monitoriga, nagu kirjas
   [elektriskeemi juhendis](elektriskeem.md#kontroll-enne-veebilehe-kasutamist).
7. **Sulge Serial Monitor**, muidu ei saa veebileht porti avada.

## 4. Veebileht ja plaadid

1. Ava `index.html` Chrome'is või Edge'is (lohista fail brauseri aknasse). Päises on kellaaja allikas,
   nt „aeg: cloudflare.com ±12 ms“.
2. Ühenda plaat USB-ga. Plaat vilgutab kollast, sest lehelt pole veel midagi tulnud.
3. Vajuta plokis **„Füüsilised foorid“** nuppu **„+ Ühenda ESP“**, vali port ja **Connect**.
4. Plokki tekib rida „Seade 1“ plaadi kiibi numbriga. Vali real, millist autode foori plaat näitab
   (ülekäik tuleb automaatselt kaasa). Teine võimalus: klõpsa kaardil foori ja vajuta
   **„Näita seadmel 1“**.
5. Plaat jätab valiku meelde ka pärast lehe uuesti laadimist või kaabli lahti võtmist.
6. Järgmise plaadi jaoks korda samme 2-4.

## 5. Mitu arvutit (valikuline)

Tee igas arvutis samm 4 ja ühenda arvutid samasse ruumi:

1. Ühes arvutis vajuta plokis **„Mitu arvutit“** nuppu **„Uus ruum“**.
2. Teises arvutis kirjuta sama kood ja vajuta **„Ühenda“**. Mõlemas on olek „ruumis“.

Ilma internetita: käivita ühes arvutis `node server/relay.js` ja kirjuta selle näidatud aadress (nt
`http://192.168.1.5:8090`) kõigis arvutites väljale **„Relee“** enne „Ühenda“ vajutamist. Arvutid
peavad olema samas võrgus, nt telefoni levialas.

## 6. Kas kõik töötab?

- [ ] Päises on kellaaja allikas.
- [ ] Iga plaadi rida on „ühendatud“ ja plaadi LED-id näitavad sama mis tema foor kaardil.
- [ ] Nupp „Öö“ viib plaadid ohutult vilkuvale kollasele.
- [ ] Mitme arvutiga: ühes arvutis valitud režiim jõuab teistesse.

Testid (Node.js), iga test lõpeb reaga „OK - …“:

```bash
node test/safety.test.js && node test/devices.test.js && node test/sync.test.js && node test/relay.test.js
```

## Probleemid

| Mida näed | Mida teha |
|---|---|
| „+ Ühenda ESP“ on hall | Ava leht Chrome'is või Edge'is |
| Pordi valikus pole plaati | Proovi teist kaablit (andmekaabel!) ja USB-porti; vajadusel paigalda draiver (CH340 või CP210x) |
| „port on juba avatud…“ | Sulge Serial Monitor ja teised vahekaardid, kus leht on lahti |
| Üleslaadimisel „Failed to connect to ESP8266“ | Hoia plaadi FLASH-nuppu all, kui laadimine algab |
| Serial Monitoris pole `READY`-t | Vt [Kui plaat ei käivitu](elektriskeem.md#kui-plaat-ei-käivitu) |
| Plaat vilgutab kollast, kuigi on ühendatud | Lehelt ei tule ridu: leht suleti või vahekaart oli kaua peidus. Hoia leht nähtaval |
| „Mitu arvutit“: „Relee ei vasta“ | Kontrolli internetti või relee aadressi |
