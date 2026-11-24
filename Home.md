# 🌱 Automatische Plantenbewatering

Welkom bij de projectdocumentatie van **Automatische Plantenbewatering**.

Dit project is ontwikkeld voor het keuzedeel Microcontrollers. Het doel is om een automatisch bewateringssysteem te bouwen dat zelfstandig de bodemvochtigheid controleert en planten water geeft wanneer dat nodig is.

Het systeem combineert een Arduino UNO R4 WiFi, verschillende sensoren, een motordriver, een waterpomp en Home Assistant.

---

## 📖 Over het project

De Arduino leest verschillende sensoren uit en stuurt de meetgegevens via wifi naar Home Assistant.

Home Assistant verwerkt deze gegevens en gebruikt automatiseringen om de waterpomp aan of uit te schakelen.

Naast automatische bewatering kunnen ook de temperatuur, luchtvochtigheid, grondvochtigheid en pompstatus worden gevolgd.

## ⚙️ Hoe werkt het systeem?

1. De bodemvochtigheidssensor meet het vocht in de grond.
2. De DHT11 meet temperatuur en luchtvochtigheid.
3. De Arduino verwerkt de meetgegevens.
4. Via wifi worden de gegevens naar Home Assistant gestuurd.
5. Home Assistant controleert de ingestelde grenswaarden.
6. De waterpomp wordt automatisch ingeschakeld of uitgeschakeld.

---

## 📚 Projectdocumentatie

### 1. Project en hardware
- **Over het project:** doel, werking en achtergrond.
- **Componenten:** alle gebruikte onderdelen en hun functies.
- **Aansluitschema:** de elektrische aansluitingen van de Arduino, sensoren en motordriver.
- **Watersensor:** uitleg over de bodemvochtigheidssensor.
- **Waterpomp:** werking, aansluiting en voeding.

### 2. Software en communicatie
- **Arduino-code:** installeren, libraries en programmeren.
- **WiFi en communicatie:** verbinding tussen Arduino en Home Assistant.
- **Home Assistant:** installatie, helpers en configuratie.
- **Automatiseringen:** sensorgegevens verwerken en de waterpomp aansturen.

### 3. Projectontwikkeling
- **Afbeeldingen:** foto's van de installatie en het eindresultaat.
- **Logboek:** voortgang en uitgevoerde werkzaamheden.
- **Toekomstige uitbreidingen:** mogelijke verbeteringen van het systeem.

---

## 🔧 Installatie en gebruik

Wil je het project zelf bouwen?

Begin bij de hardware en het aansluitschema. Installeer daarna de Arduino-software en configureer Home Assistant.

Volg de onderdelen in deze volgorde:

1. Onderdelen verzamelen.
2. Hardware aansluiten.
3. Arduino IDE installeren.
4. Arduino-code instellen en uploaden.
5. Wifi-verbinding controleren.
6. Home Assistant configureren.
7. Helpers en automatiseringen instellen.
8. Het complete systeem testen.

De benodigde voorbeeldbestanden en broncode zijn terug te vinden in de [[GitHub-repository](https://github.com/monkey874/automatische-plantenbewatering)](https://github.com/monkey874/automatische-plantenbewatering).

---

## ⚠️ Veiligheid

De waterpomp mag maximaal **6 volt** krijgen.

Gebruik nooit een externe voedingsspanning hoger dan 6 volt voor de pomp. Houd elektronica droog en controleer alle aansluitingen voordat het systeem wordt ingeschakeld.

Deel geen wifi-wachtwoorden, webhook-ID's of andere geheime gegevens.

---

## 🎯 Doel van het project

Met dit project wordt onderzocht hoe microcontrollers, sensoren, wifi en domotica gecombineerd kunnen worden.

Het eindresultaat is een automatisch bewateringssysteem dat zelfstandig de bodemvochtigheid controleert en planten van water voorziet.

**Keuzedeel Microcontrollers – Projectdocumentatie**

Gemaakt met Arduino UNO R4 WiFi en Home Assistant.