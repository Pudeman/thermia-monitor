# Thermia Monitor

Suomenkielinen, responsiivinen, vain tietoja näyttävä käyttöliittymä Thermia Calibra Eco 8 -maalämpöpumpulle.

## Versio 0.1

Sivu toimii ilman ulkoisia kirjastoja, pilvipalvelua tai laiteyhteyttä. Kaikki sivun luvut ja käyrät ovat tällä hetkellä kuvitteellisia esimerkkejä. Tätä versiota ei pidä käyttää pumpun toiminnan tai energiankulutuksen arvioimiseen.

## Käynnistys

Avaa `index.html` selaimessa tai ota GitHub Pages käyttöön main-haaran juuresta (Settings → Pages → Deploy from a branch → main → / (root) → Save).

## Seuraava vaihe

Erillinen tiedonlukija kotiverkossa (aluksi Mac, myöhemmin Home Assistant Green) lukee Thermian Modbus TCP -tietoja vain lukuoperaatioilla. GitHub Pages ei itse voi lukea Modbus TCP -laitetta. Ennen kytkentää vahvistetaan laitteen rekisteriosoitteet, mittayksiköt ja mahdollisten tuntemattomien arvojen merkitykset. Tietojen välitykselle tehdään erikseen tunnistautuminen ja käyttöoikeudet. Pumpun ohjaus ei kuulu projektiin.

Sivun `renderSnapshot(data)` on alustava esityskerroksen rajapinta. Lukijan ja mahdollisen pilvipalvelun liittäminen tehdään myöhemmin; sivun esimerkkihistoria korvataan tällöin oikealla aikasarjalla.

Kentät:
- `source`: teksti, `demo` vain kuvitteelliselle aineistolle
- `measuredAt`: ISO 8601 -aikaleima tai null
- `operation`, `smartMode`: teksti tai null
- `compressorRunning`: true/false tai null
- `outdoor`, `hotWaterTop`, `hotWaterBottom`, `supply`, `return`, `brineIn`, `brineOut`, `hotGas`: °C tai null
- `compressorPercent`: prosenttia tai null, merkitys tarkistetaan laitekohtaisesti
- `rpm`: r/min tai null
- `totalHours`, `dhwHours`, `backupHours`: tuntia tai null

Tuntemattomia numeroarvoja ei tulkita nolliksi. Tietomallissa ei vielä ole automaattista aineiston latausta eikä verkkoyhteyden tilan tulkintaa.

Julkiseen repositorioon ei tallenneta todellisia mittaustietoja, kotiverkon osoitteita, tunnuksia tai salasanoja.
