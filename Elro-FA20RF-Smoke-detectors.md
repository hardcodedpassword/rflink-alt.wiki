# Elro FA20RF Smoke detector/alarm

** Note that the exact timing parameters need to be figured out **

The Elro FA20RF is a low budget smoke detector equipped with 433Mhz Transceiver. When it detects smoke it will transmit a message. You can also trigger its alarm by sending a message using the RFLink-alt.

Each FA20RF has a unique ID. You will need to figure this out. The id is 24 bits / 3 bytes like: 1A3B5C.


## Sounding the alarm
Its possible to trigger the alarm using the RFLINK-ALT, This allows for the FA20RF to be used as an alarm.

A message is made up from:
* Preamble
* Device ID
* Trailer

Preamble is: 3000us high + 780us low
Trailer is: 780us low
Device ID is: 24 * 2 = 48 pulses, encoding the device ID

Total length is thus 51 pulses

The FA20RF will keep making noise as long as the messages are sent.

### Device ID encoding
Each bit in the device ID is preceded by a 'space' of 780us
A high bit is 2740 us
A low bit is 156 us

So, device ID 01FA89 is encoded (per nibble), *10us:
`0:                            1:         `
`780,156,78,156,78,156,78,156,  78,156,78,156,78,156,78,274, `
`F:                            F:`
`780,274,78,274,78,274,78,274, 78,274,78,274,78,274,78,274,`
`8:                            9: `
`78,274,78,156,78,156,78,156,  78,274,78,156,78,156,78,274`

Turning the alarm ON for this device:
`t:10,20,300,78,780,156,78,156,78,156,78,156,78,156,78,156,78,156,78,274,780,274,78,274,78,274,78,274,78,274,78,274,78,274,78,274,8,274,78,156,78,156,78,156,78,274,78,156,78,156,78,274,78`

## Receiving Smoke alert
When the alarm is triggered by smoke, capture the messages in RFLINK-ALT and decode the device ID as shown below.

At this moment I am assuming it will transmit the same messages used for sounding the alarm.

# Learn button
At this moment unclear how the Learn button functions after the smoke alarms have been paired previously. 


From the manual, in Dutch:
WERKING/INSTALLATIE
- Controleer elk geplaatst apparaat door enkele seconden op de testknop (d) te drukken (5). Als het alarm hoorbaar is de knop loslaten. Het geluid stopt na enkele seconden automatisch. U weet nu dat het apparaat normaal functioneert.
- De werking van de zender berust op het “master en slave” principe. Bepaal nu welke melder “master” is, alle overige melders dienen dan als “slaves” ingesteld te worden.
- Wij adviseren het aanmelden uit te voeren met alle melders bij elkaar op een tafel.
- Druk een aantal keer bij de “master” op de LEARN knop (e) tot de indicatie led groen oplicht. (6)
- Druk een (aantal) keer bij alle “slaves” de LEARN knop (e) in. Deze moeten allemaal rood oplichten.
- Houd nu voor dat de “master”/”slave” leds doven(+/- 20sec) bij de “master” de testknop (d) ingedrukt tot alle “slaves” ook een alarm signaal geven.
- Direct na installatie de test uitvoeren, druk op 1 melder de testknop in (het maakt niet uit of dit de “master” of een “slave” is).
Het alarm signaal klinkt en de LEARN indicatie led flitst rood. Bij alle overige apparaten klinkt het signaal en flitst de LEARN indicatie led groen.

HET MAKEN VAN EEN GROTE GROEP
Als 20 seconden te kort blijkt om het door u gewenste aantal apparaten op elkaar aan te melden maak allereerst een groep. Deze groep kunt u uitbreiden door extramelder in te stellen als “slave”, wanneer u nu bij een willekeurig apparaat uit de bestaande groep de testknop ingedrukt houdt tot alle andere melders reageren zullen de extra melders in de groep opgenomen worden.
