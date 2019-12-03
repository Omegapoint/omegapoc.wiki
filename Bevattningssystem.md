# Sammanfattning
Vi ska bygga ett bevattningssystem som är självreglerande, med minimal manuell påverkan. 

# Arkitektur
Systemet består av ett antal noder, varav en är en master-nod som styr de andra noderna. En icke-master nod kan vara t.ex. en fuktsensor, en pump eller en luftfuktighetssensor.

Alla noder i systemet kommunicerar med master-noden, och master-noden kan skicka ut actions till noderna baserat på data. 

Ett exempel är vattning, om en fuktsensor rapporterar jordensfuktigheten till master-noden och värdet är för lågt så skickar master-noden en action till pumpen att den ska pumpa vatten till kruka A under x tid. 

Noder kan delas in i logiska subnät, t.ex. per kruka, och det är master-noden som håller ordning på dessa logiska subnät. T.ex. så ska en pump för kruka A och kruka B inte få instruktioner att pumpa baserat på en fuktsensor i kruka C.

## Kommunikation
Noderna och master kommunicerar via ett meddelande som innehåller: 
* NodId
* Meddelandetyp
* Data

Där meddelandetyp och data kan vara t.ex. "pumpa", "5" eller "jordfuktighet", "7". Dvs meddelandetyp kan vara både sensormätning och action. Förslag på meddelande serialisering är protobuf.'

Noder kan skicka: 
* Actionförfrågan (finns det något jag ska göra?)
* Sensor värde

Master kan skicka: 
* Action
* Nodkonfiguration

# Egenskaper
Nedan är egenskaper listade.
 
## Integritet mellan noderna
* Parning - 6 digit pin (som sitter fysiskt på enheterna)
TODO: Replyskydd

## Nod
* Kör på en ESP32
* Kommunicerar med master via BLE
* Strömförsörjning: LiPo-batteri
* Har en kompabilitetsendpoint (endpoint som svarar vad noden kan göra, kallas på direkt efter parning med master)
* Har pollbeteende (dvs vaknar upp var x tid och frågar master om det finns någon instruktion för den att genomföra)
* Back-off strategi om master inte svarar

## Master
* Kör på en raspberry pie 4
* Kommunicerar med noderna via BLE
* Har en kö per nod (som är svaret på pollbeteendet)
* Nodkonfiguration (möjlighet att påverka hur ofta en nod ska polla)
* Har ett datalager
* Har ett CLI
* Skrivs i kotlin

## Stretch goals (aka. Mordor)
Om vi får tid så vill vi även bygga: 
* Frontend
* Mobilapp
* API med bearer token i master-noden
* Monitorering av systemet

# Att köpa
* 1 st 32GB microsd kort
* 1 st microhdmi - hdmi sladd
* 1 st raspberry pie 4
* 5 st ESP32
* Minst 2 blommor och krukor
* Pump
* Fuktsensor
* Batterier och kontakter

# Generellt
* Kod finns på OPs github
* Använder oss av issues på github för issue-tracking
* Använder oss av wiki på github för designbeslut etc




