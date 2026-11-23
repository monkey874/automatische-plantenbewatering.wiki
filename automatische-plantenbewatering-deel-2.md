## ⚙️ Hoe werkt het systeem?

Het systeem bestaat uit twee onderdelen: de Arduino en Home Assistant.

### 1. Arduino UNO R4 WiFi

De Arduino leest de sensoren uit:

- Bodemvocht via analoge ingang A0.
- Temperatuur via digitale pin 2.
- Luchtvochtigheid via de DHT11.

De meetwaarden worden samengevoegd in een JSON-bericht en via wifi naar Home Assistant verstuurd.

De Arduino heeft daarnaast een eigen webserver op poort 8000. Hierdoor kan Home Assistant opdrachten naar de Arduino sturen.

### 2. Home Assistant

Home Assistant ontvangt de sensorwaarden via een webhook.

De waterpomp kan vervolgens worden aangestuurd met HTTP-verzoeken:

- `/pomp/aan` – schakelt de waterpomp in.
- `/pomp/uit` – schakelt de waterpomp uit.

Met behulp van automatiseringen kan Home Assistant bepalen wanneer de pomp moet worden ingeschakeld of uitgeschakeld.

### 3. Automatische bewatering

Het uiteindelijke doel is om met verschillende grenswaarden te werken.

Bijvoorbeeld:

- Wanneer de grond te droog wordt, schakelt de pomp in.
- Wanneer de grond voldoende vochtig is, schakelt de pomp uit.

Hierdoor hoeft de waterpomp niet voortdurend handmatig te worden bediend.

## 🔌 Aansluitingen Arduino

| Onderdeel | Arduino-aansluiting |
|---|---|
| Bodemvochtsensor | A0 |
| DHT11 | Pin 2 |
| L298P DIR | Pin 12 |
| L298P PWM | Pin 3 |
| L298P BRAKE | Pin 9 |

## 🌐 Communicatie tussen Arduino en Home Assistant

De communicatie verloopt via het lokale wifi-netwerk.

**Arduino → Home Assistant**

De Arduino verstuurt sensorwaarden via een HTTP POST-verzoek naar:

```text
/api/webhook/arduino_uno_r4
```

Voorbeeld van de JSON-gegevens:

```json
{
  "apparaat": "Arduino UNO R4",
  "water": 450,
  "temperatuur": 22.5,
  "pompstatus": "uit",
  "luchtvochtigheid": 60.0
}
```

**Home Assistant → Arduino**

Home Assistant stuurt HTTP GET-verzoeken naar de Arduino:

```text
http://ARDUINO-IP:8000/pomp/aan
```

```text
http://ARDUINO-IP:8000/pomp/uit
```

De IP-adressen worden ingesteld binnen de configuratie van het systeem.