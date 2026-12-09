# M5Stack Tab5 – Home Assistantin seinänäyttö

M5Stack Tab5 toimii tässä Home Assistantin ohjausnäyttönä eteisen seinällä. Laite on ohjelmoitu [ESPHomella](https://esphome.io) ja [LVGL:llä](https://esphome.io/components/lvgl/), eikä se tarvitse pilvipalveluja tai tablettisovellusta.

## Laitteisto

| | |
|---|---|
| Laite | M5Stack Tab5 (näyttöohjain ST7121) |
| Näyttö | 5" IPS-kosketusnäyttö, 1280 × 720 (MIPI-DSI) |
| Suoritin | ESP32-P4, 32 Mt PSRAM, 16 Mt flash |
| Langaton | Wi-Fi 6 ESP32-C6-apupiirin kautta |

## Ominaisuudet

Vasemmassa reunassa on navigointipalkki, josta pääsee neljälle sivulle:

- **Koti**: ulkolämpötila, "tuntuu kuin" -lämpötila, päivän ylin ja alin lämpötila, sade ja tuuli, iso kello sekä 24 tunnin ennuste kolmen tunnin välein. Jos sähköauton akku on vähissä eikä se ole latautumassa, näytölle tulee latausvaroitus.
- **Sisäilma**: jokaisen huoneen lämpötila ja kosteus, ja osasta huoneista myös CO₂. CO₂-lukema vaihtuu oranssiksi yli 900 ppm:n ja punaiseksi yli 1200 ppm:n.
- **Sähköauto**: pörssisähkön hinta, auton varaus ja toimintamatka. Lataustilaksi voi valita *Lataa heti*, *Aamuksi* tai *Hintaraja*, ja tilan asetukset (valmistumisaika, tavoitevaraus) säädetään +/- -napeilla.
- **Kamerat**: viiden kameran stillkuvat ruudukossa sekä viimeisimmät henkilö- ja ajoneuvotunnistukset. Kuvaa napauttamalla se aukeaa isona.

Lisäksi:
- Näyttö sammuu 90 sekunnin käyttämättömyyden jälkeen. Se herää kosketuksesta, eteisen liiketunnistimesta tai Home Assistantin *Herätä näyttö* -napista.
- Kun etupihan tai autokatoksen kamera tunnistaa henkilön, näyttö herää ja avaa kyseisen kameran kuvan isona.

## Tiedostot

```
esphome/
  tab5-eteinen.yaml          # Tab5:n koko ESPHome-konfiguraatio
  secrets.yaml.example       # mallipohja salaisuuksille
homeassistant/
  saa_sensorit.yaml          # sääsensorit (tänään + 24 h ennuste, tuntuu kuin)
  packages/ev_lataus.yaml    # sähköauton latauksen ohjaus (go-eCharger + Nord Pool)
```

## Käyttöönotto

### 1. Esivaatimukset

- Home Assistant ja ESPHome Builder (lisäosa) tai ESPHome-komentorivi. Konfiguraatio vaatii tuoreen ESPHome-version, jossa on tuki ESP32-P4:lle, `mipi_dsi`-näytölle ja `esp32_hosted`-komponentille.
- USB-C-kaapeli ensimmäistä asennusta varten.

### 2. Home Assistantin sensorit

1. **Sää**: lisää `homeassistant/saa_sensorit.yaml`-tiedoston sisältö `configuration.yaml`-tiedostoon (tai omaan template-tiedostoosi). Tiedosto olettaa, että käytössä on `weather.forecast_home` (esim. Met.no) ja ulkolämpötila-anturi `sensor.ruuvi_ulko_temperature`.
2. **Sähköauto** (valinnainen): kopioi `homeassistant/packages/ev_lataus.yaml` kansioon `config/packages/` ja lisää `configuration.yaml`-tiedostoon:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   Tarkista tiedoston alussa luetellut entiteetit ja aseta apumuuttujille (input_number ym.) arvot kerran.
3. Käynnistä Home Assistant uudelleen.

### 3. Salaisuudet

Kopioi `esphome/secrets.yaml.example` ESPHome-kansioon nimellä `secrets.yaml` ja täytä siihen omat arvosi:

- Wi-Fi-tunnukset ja varayhteyden salasana
- API-salausavain ja OTA-salasana (ESPHome Builder generoi ne uudelle laitteelle)
- `ha_url`: Home Assistantin osoite, esim. `http://homeassistant.local:8123`
- `ha_token`: pitkäikäinen käyttöoikeustunnus kamerakuvia varten (HA → Profiili → Suojaus)

> **Tietoturva:** tunnus tallentuu laitteen flash-muistiin, ja sillä on samat oikeudet kuin käyttäjällä, jolle se on luotu. Tunnukselle kannattaa luoda oma rajatuilla oikeuksilla toimiva käyttäjä. `secrets.yaml` on lisätty `.gitignore`-tiedostoon.

### 4. Entiteetit omiksesi

Muuta `esphome/tab5-eteinen.yaml`-tiedoston entiteettitunnukset vastaamaan omaa Home Assistantiasi:

| Mitä | Esimerkkitunnus tiedostossa |
|---|---|
| go-eCharger-etuliite | `substitutions: laturi: go_echarger_000000` |
| Auton integraation etuliite | `substitutions: auto: oma_auto` |
| Ulkolämpötila | `sensor.ruuvi_ulko_temperature` |
| Huoneiden anturit | `sensor.ruuvi_<huone>_temperature / _humidity / _carbon_dioxide` |
| Liiketunnistin | `binary_sensor.liiketunnistin_eteinen_occupancy` |
| Kamerat | `camera.cam_<nimi>_high`, `binary_sensor.cam_<nimi>_person_detected` |
| Talon teho (W) | `sensor.p1_meter_power` |
| Pörssisähkö | `sensor.nordpool_kwh_fi_eur_3_095_0255` |

Huoneiden ja kameroiden nimet ja määrät voi muuttaa vapaasti. Sisäilma- ja kamerasivujen asettelu on tehty kymmenelle huoneelle ja viidelle kameralle.

### 5. Asennus laitteeseen

1. Lisää ESPHome Builderiin uusi laite ja korvaa sen YAML tiedostolla `tab5-eteinen.yaml`.
2. Ensimmäinen asennus tehdään USB-kaapelilla (*Install → Plug into this computer*). Sen jälkeen päivitykset menevät langattomasti.
3. Ensimmäinen käännös voi kestää kauan, koska fontit ja ESP-IDF ladataan.

### 6. Home Assistantissa

1. Laite löytyy automaattisesti kohdasta *Asetukset → Laitteet ja palvelut → ESPHome*.
2. Laitteen asetuksista on sallittava **"Allow the device to perform Home Assistant actions"**, koska sähköautosivun napit muuttavat HA:n apumuuttujia.

## Vinkkejä ja tunnettuja asioita

- **Kosketus**: ST7121-versiossa kosketus luetaan kyselemällä (50 ms) kiinteällä kalibroinnilla, koska keskeytyslinja ei toiminut.
- **Asento**: `rotation: 90` on vaaka-asento USB-C oikealla. Jos laite on toisin päin, vaihda arvoksi `270`.
- **Suorittimen nopeus**: 360 MHz toimii vakaasti, 400 MHz on ESPHomessa vielä kokeellinen.
- **Kamerakuvat**: Home Assistant pienentää kuvat valmiiksi `camera_proxy`-rajapinnan `width`/`height`-parametreilla, ja Tab5 hakee vain yhden kuvan kerrallaan, jotta muisti riittää.

## Lisenssi

MIT
