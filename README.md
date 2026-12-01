# GroupH – Raspberry Pi IoT Monitor

Järjestelmä Raspberry Piin lämpötila- ja kosteusmittausten keräämiseen ja tallentamiseen Azureen. Projektia voi kokeilla myös simuloiduilla mittauksilla ilman oikeaa anturia.

## Ominaisuudet

- Raspberry Pi lähettää lämpötila- ja kosteusmittauksia Azure IoT Hubiin.
- Mittaukset tallennetaan paikalliseen jonoon, jos verkkoyhteys katkeaa. Ne lähetetään pilveen yhteyden palauduttua.
- Azure Function vastaanottaa mittaukset ja tallentaa ne Azure SQL Databaseen.
- Mittaukset arkistoidaan myös Azure Blob Storageen.
- Flask-verkkosivu näyttää mittaustiedot.
- Käyttöliittymää voi kokeilla paikallisesti SQLite-tietokannalla.

## Arkkitehtuuri

```text
Raspberry Pi
     |
     v
Azure IoT Hub
     |
     v
Azure Function
     |
     +------> Azure SQL Database
     |
     +------> Azure Blob Storage

Flask-verkkosivu
     |
     v
Azure SQL Database
```

## Hakemistorakenne

```text
device/                 Raspberry Pi -lähettäjä
backend/                Azure Function
web/                    Flask-käyttöliittymä
database/schema.sql     SQL-taulut
tests/                  Perustestit
```

## 1. Verkkosivun käynnistäminen paikallisesti

Tarvitset Python 3.11:n tai uudemman.

Windows PowerShell:

```powershell
cd web
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python app.py
```

Avaa selaimessa `http://127.0.0.1:5000`.

Paikallinen käyttöliittymä käyttää SQLite-tietokantaa. Azure SQL -tietokantaa käytetään, kun `SQL_CONNECTION_STRING` on määritetty.

## 2. Azure-resurssit

Projektissa käytetään seuraavia Azure-palveluita:

- Resource Group
- Azure IoT Hub ja laite `raspberrypi-01`
- Azure SQL Server ja tietokanta `iotmonitor`
- Azure Function
- Azure App Service
- Azure Blob Storage

Budjetti: **45 €/kuukausi**.

Azure Function vastaanottaa IoT Hubin viestit ja tallentaa ne SQL-tietokantaan sekä Blob Storageen.

## 3. Raspberry Pi -lähettäjän käynnistäminen

Asenna riippuvuudet:

```bash
cd device
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Aseta laitteen yhteysmerkkijono ympäristömuuttujaksi:

```bash
export IOTHUB_DEVICE_CONNECTION_STRING='HostName=...;DeviceId=raspberrypi-01;SharedAccessKey=...'
export DEVICE_ID='raspberrypi-01'
export SAMPLE_INTERVAL_SECONDS='60'
```

Käynnistä lähettäjä:

```bash
python send_telemetry.py
```

Yhteysmerkkijonoa ei pidä tallentaa GitHubiin.

## 4. Verkkosivu Azureen

Verkkosivu toimii Azure App Servicessä:

https://iot-monitor-web-grouph.azurewebsites.net

Tietokantayhteys määritetään App Servicen sovellusasetuksissa muuttujalla `SQL_CONNECTION_STRING`. Kirjautuminen on määritetty Azure App Servicen Authentication-toiminnolla.

## 5. Tietoturva ja tallennus

- IoT Hub tunnistaa laitteen laitekohtaisella yhteysmerkkijonolla.
- Azure Function vastaanottaa viestit IoT Hubin sisäänrakennetun päätepisteen kautta.
- SQL-tietokanta tallentaa mittaukset.
- Blob Storage säilyttää mittauksista arkistokopiot.
- Salaisuudet säilytetään Azure-palveluiden sovellusasetuksissa, ei lähdekoodissa.
