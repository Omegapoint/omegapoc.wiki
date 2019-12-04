# Sammanfattning
Vi ska bygga ett bevattningssystem som är självreglerande, med minimal manuell påverkan. 

# Arkitektur
Systemet består av ett antal noder, varav en är en master-nod som styr de andra noderna. En icke-master nod kan vara t.ex. en fuktsensor, en pump eller en luftfuktighetssensor.

Alla noder i systemet kommunicerar med master-noden, och master-noden kan skicka ut actions till noderna baserat på data. 

Ett exempel är vattning, om en fuktsensor rapporterar jordensfuktigheten till master-noden och värdet är för lågt så skickar master-noden en action till pumpen att den ska pumpa vatten till kruka A under x tid. 

Noder kan delas in i logiska subnät, t.ex. per kruka, och det är master-noden som håller ordning på dessa logiska subnät. T.ex. så ska en pump för kruka A och kruka B inte få instruktioner att pumpa baserat på en fuktsensor i kruka C.

## Kommunikation
Noderna och master kommunicerar via ett meddelande som innehåller: 
<strike>* NodId</strike>
* Meddelandetyp
* Data

NodId baseras på MAC adress av BLE enhet och behöver således inte skickas. Logiska namn så som "Kruka A vardagsrum" ska kunna sparas i masternoden.

Meddelandetyp och data i meddelandet kan vara t.ex. "pumpa", "5" eller "jordfuktighet", "7". Dvs meddelandetyp kan vara både sensormätning och action. Förslag på meddelande serialisering är protobuf.

### BLE 
Enligt GATT specen har BLE meddelande en service och en characteristics. Vi har kommit fram till att ha en och samma service, med 3 olika characteristics: Rx, Tx och Status. Dessa characteristics utgår från nodens synvinkel så Rx och Tx blir från nodens prespektiv. Utöver det behöver service och characteristics UUIDn förbestämmas för att kunna filtrera ut korrekt data. UUIDn är enligt: 
 
Service UUID: 1337
Characteristics: 
* Rx - Skriv till nod, UUID: 1338
- Write 
* Tx - Läs från nod, UUID: 1339
- Notify
* Status - Telemetri UUID:1342
- Notify
- Read

Noder kan skicka: 
* Sensor värde (som response på en förfrågan)

Master kan skicka: 
* Action (förfrågan om status eller uppgift)
* Nodkonfiguration

# Egenskaper
Nedan är egenskaper listade.
 
## Integritet mellan noderna
<strike>* Parning - 6 digit pin (som sitter fysiskt på enheterna)</strike>

2019-12-03: 

Vi kör Just Works BLE parning

<strike>TODO: Replyskydd</strike>

Vi avser att inte bry oss om MITM vid parning. 

## Nod
* Kör på en ESP32
* Kommunicerar med master via BLE
* Strömförsörjning: LiPo-batteri
* Har en kompabilitetsendpoint (endpoint som svarar vad noden kan göra, kallas på direkt efter parning med master)
* Har pollbeteende (dvs vaknar upp var x tid och blir tilldelad eventuell instruktion av master)
* Back-off strategi om inget skickats från master vid uppvakning

## Master
* Kör på en raspberry pie 4
* Kommunicerar med noderna via BLE
* Har service discovery med GATT UUID
* Har en kö per nod (Actions att skicka vid uppvakning)
* Nodkonfiguration (möjlighet att påverka hur ofta en nod ska vakna)
* Har ett datalager
* Har ett CLI
* Skrivs i kotlin

## Stretch goals (aka. Mordor)
Om vi får tid så vill vi även bygga: 
* Frontend
* Mobilapp
* API med bearer token i master-noden
* Monitorering av systemet

# Inköpta komponenter
* 1 st 32GB microsd kort
* 1 st microhdmi - hdmi sladd
* 1 st raspberry pie 4
* 2 st ESP32

# Att köpa
* 3 st ESP32
* Minst 2 blommor och krukor
* Pump
* Fuktsensor
* Batterier och kontakter

# Generellt
* Kod finns på OPs github
* Använder oss av issues på github för issue-tracking
* Använder oss av wiki på github för designbeslut etc




