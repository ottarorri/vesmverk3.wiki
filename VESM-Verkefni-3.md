## 3.1 LCD (5%)

### i. Hver er helsti munurinn á Character LCDs og Graphical LCDs?
LCD getur bara birt stafi. Ef við viljum birta sérstaka stafi eða myndir getum við ekki notað LCD. Við verðum að nota Graphic LCD.

### ii. Hvað gerir RS pinninn á LCD?
RS pinninn gerir notanda kleift að velja stafstillinguna á LCD'inu.

### iii. Afhverju þarf að tengja RW pinna í jörð ef við erum ekki að nota hann?
við verðum að skilgreina pinna tengingarnar fyrir sex pinnana, Þessi aðgerð er ekki oft notuð og er því ekki með í default library-inu, vertu viss um að RW sé tengdur við jörð.

### iv. Hvað er hægt að birta marga stafi í LCD1602?
Það er hægt að birta 1602 stafi í LCD1602.

### v. Ahverju þarf að stýra LCD1602 með nokkrum pinnum (4 eða 8) á sama tíma? útskýrðu!
Það er fljótlegra að nota 8 bita mode þar sem það tekur helmingi lengri tíma að nota 4 bita mode, vegna þess að í 8-bita mode-i skrifarðu datað í einu. Samt sem áður, í 4-bita mode-i þarftu að skipta bæti í 2 fats, færa einn þeirra 4 bita til hægri og framkvæma 2 skrifaðgerðir.

### 2. breyttu kóðanum þannig að hann birtir nafnið þitt í línu 1 og settu dagsetningu í línu 2.

`#include <LiquidCrystal.h> LiquidCrystal lcd(12, 11, 5, 4, 3, 2); void setup() { lcd.begin(16, 2);`

``lcd.clear();``
`}`

`void loop() {`

``lcd.print(" Óttar Orri");``

``lcd.setCursor(0, 1);``

``lcd.print(" 10/5/2020");``


## 3.2 DC motor og Transistors (5%)

### i. Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor?
tengingin og vafningin virkar öðruvísi og ekki eins. Í staðinn fyrir að snúa endanlaust sníst hann í litlum skrefum sem gerir hann miklu nákvæmari í snúningum.

### ii. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
Til þess að hann geti verið virktur getur verið notað til dæmis arduino og hann er með gír mótora. Oftast eru servo mótorar með afmarkaðan snúning.

### iii. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst?
Maður þarf að víxla tenginguni til að láta hann fara í hina áttina.

### iv. Hvað gerir transistor?
Hann getur virkað annað hvort sem magnari eða rofi.

### v. Hver er munurinn á NPN og PNP transistorum?
NPN transistor kveiknar þegar straumur flæðir á base-inu. Í þessum transistor rennur straumurinn frá (C) til sendisins (E).

## 2. Fylgdu Lesson 13. DC Motors og settu hann upp í TinkerCad. 

### i. Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?

hraðastýring virkar á púlsbreidd mótunar með því að keyra mótorinn með röð af „ON-OFF“ púlsa og breyta vinnuskipti, brot tímans sem framleiðsla spenna er „ON“ samanborið við þegar það er “OFF” “, Á púlsunum meðan tíðnin er stöðug.

### ii. Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í Lesson 13. DC Motors

Þegar þú slekkur á vélinni færðu neikvæða spennu sem getur skemmt Arduino eða transistorinn. Díóðinn ver gegn þessu með því að stytta slíka öfugstraum frá mótornum. Þegar þú slekkur á vélinni færðu neikvæða spennu sem getur skemmt Arduino eða transistorinn. Díóðinn verndar gegn þessu með því að stytta slíkan öfugan straum frá mótornum.

## 3.3 DC motor og H-Bridge (5%)

### 1. Fylgdu Lesson 15. DC Motor Reversing og settu hann upp í:
### i. TinkerCad: [Tinkercad Verkefni](https://www.tinkercad.com/things/iGOv6aFskfQ-super-wluff-stantia/editel?tenant=circuits?sharecode=k8rx7XywqljWhoyCISJL2mzWW7NSKjdki_XTyu8F2kQ)

### ii. Verklega
Á ekki alla partana til að klára verkefnið :(

### 2. Lestu þér til um L293D H-Bridge og svaraðu eftirfarandi spurningum:

### i. Hvað er hægt að gera með L293D?
L293D er 16 pinna Motor Driver IC sem getur stjórnað mengi tveggja DC mótora samtímis í hvaða átt sem er.

### ii. Hver er munurinn á L293 or L293D?
Helsti munurinn á L293 og L293D er, D í L293D gefur til kynna (Output Clamp Diodes) sem þýðir að við þurfum ekki að bæta við neinum ytri íhlutum. En ef þú ert að nota L293 verður að bæta við utanaðkomandi díóða. Þessi díóða er notuð við Inductive Transient Suppression

### iii. Í lesson 15 er eftirfarandi kóðabútur, útskýrðu hann útfrá H-Bridge

Í fyrsta lagi er hraðinn stilltur með því að nota analogWrite til að virkja pinnann. Kveikju pinna L293 kveikir eða slökktir aðeins á mótornum, óháð því hvað in1 og in2 pinnar L293 eru stilltir á.

