## 3.1 LCD (5%)

### i. Hver er helsti munurinn á Character LCDs og Graphical LCDs?
LCD getur bara birt stafi. Ef við viljum birta sérstaka stafi eða myndir getum við ekki notað LCD. Við verðum að nota Graphic LCD.



### ii. Hvað gerir RS pinninn á LCD?
RS pinninn gerir notanda kleift að velja stafstillinguna á LCD'inu.

### iii. Afhverju þarf að tengja RW pinna í jörð ef við erum ekki að nota hann?

### iv. Hvað er hægt að birta marga stafi í LCD1602?
Það er hægt að birta 1602 stafi í LCD1602.

### v. Ahverju þarf að stýra LCD1602 með nokkrum pinnum (4 eða 8) á sama tíma? útskýrðu!

## 3.2 DC motor og Transistors (5%)

### i. Hvernig er skrefmótor (e. stepper motor) ólíkur hefðbundnum DC mótor?
tengingin og vafningin virkar öðruvísi og ekki eins. Í staðinn fyrir að snúa endanlaust sníst hann í litlum skrefum sem gerir hann miklu nákvæmari í snúningum.

### ii. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
Til þess að hann geti verið virktur getur verið notað til dæmis arduino og hann er með gír mótora. Oftast eru servo mótorar með afmarkaðan snúning.

### iii. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst?
Maður þarf að víxla tenginguni til að láta hann fara í hina áttina.

### iv. Hvað gerir transistor?

### v. Hver er munurinn á NPN og PNP transistorum?



### i. Afhverju þurfum við að nota PWM pinna til að stýra DC mótor?

### ii. Afhverju þurfum við að nota viðnám, transistor og diode með DC mótor í Lesson 13. DC Motors?


## 3.3 DC motor og H-Bridge (5%)
### i. Hvað er hægt að gera með L293D?
### ii. Hver er munurinn á L293 or L293D?
### iii. Í lesson 15 er eftirfarandi kóðabútur, útskýrðu hann útfrá H-Bridge
void setMotor(int speed, boolean reverse)
{
  analogWrite(enablePin, speed);
  digitalWrite(in1Pin, ! reverse);
  digitalWrite(in2Pin, reverse);
}