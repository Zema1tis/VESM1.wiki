## **Fyrirmæli [Verkefni 5](https://github.com/VESM1VS/H21-1/blob/master/Verkefni/verkefni5.md)**

***

### 5.1 Mótorar og hreyfingar.

Svaraðu eftirfarandi:
1. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
> Servo mótor getur verið stjórnaður en hefðbundin DC mótor hefur ekki þann kost.
2. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst án kóða?
> Það er hægt að breyta um stefnu DC mótors með gírum eða trissum (gears or pulleys).
---

### 5.2 Servo mótors 
Kynntu þér [Servo mótors](https://www.instructables.com/Servo-A-Go-Go/)

1. Settu upp og keyrðu `sweep` kóðann á brauðbretti [Sweep leiðbeiningar](https://lastminuteengineers.com/servo-motor-arduino-tutorial/#arduino-code-sweep)
> [Mitt Myndband](https://github.com/Zema1tis/VESM1/blob/main/Verkefni%205.2%20Sweep.mp4)

> [Minn Kóði](https://github.com/Zema1tis/VESM1/blob/main/Code_Sweep.ino)

2. Settu upp og keyrðu `Knob` kóðann á brauðbretti [Controlling Servo with a Potentiometer](https://lastminuteengineers.com/servo-motor-arduino-tutorial/#controlling-servo-with-a-potentiometer)
> [Mitt Myndband](https://github.com/Zema1tis/VESM1/blob/main/Verkefni%205.2%20Knob.mp4)

> [Minn Kóði](https://github.com/Zema1tis/VESM1/blob/main/Code_Knob.ino)
---

### 5.3 Rafþéttar (e. capasitors) 

Kynntu þér rafþétta (e. capasitors):
1. [Capacitors](https://www.instructables.com/lesson/Capacitors-2/)
2. [Circuit Playground: C is for Capacitor (myndband, 7 mín.)](https://learn.adafruit.com/circuit-playground-c-is-for-capacitor/video)

Svaraðu eftirfarandi:
1. Hver er munurinn á rafhlöðu og rafþétti?
> Munurinn á rafhlöðu og rafþétti er sá að í rafhlöðu myndast raforka með efnahvörfum en í rafþétti er hleðsla geymd og viðhaldin í rafsviði.
2. Hver er munurinn á Nonpolarized (NPD) og polarized (PD) þéttum?
> Polirized rafþétti hefur "+" vír sem á að vera tengdur við raforku og "-" vír sem á að vera tengur við jörð. Nonpolarized rafþétti er einnig með tvo víra en þeir eru hlutlausir (tengjast bæði + og -).
3. Afhverju er heppilegt að nota rafþéttir með mótor?
> Með rafþétti er auðveldara að starta snúning mótorsins þar sem mótorinn þarf miklu meiri raforku í upphafi og rafþétti getur leyst mikla orku á stuttum tíma sem gerir málið heppilegt.

<!--
Sometimes your servo may misbehave if you decide to run it directly from the Arduino. The reason for this is that the servo draws considerable power, especially during start-up, and this can cause the Arduino board to reset.
-->

---

### 5.4 Skrefamótorar (e. stepper motors) 
Kynntu þér eftirfarandi
1. [How does a Stepper Motor work? (6 mín myndband)](https://www.youtube.com/watch?v=eyqwLiowZiU) og [How to use Stepper motors (7 mín myndband)](https://youtu.be/bkqoKWP4Oy4). 
1. [28BYJ-48 Stepper Motor](https://lastminuteengineers.com/28byj48-stepper-motor-arduino-tutorial/)

Fylgdu [Arduino Built-in Stepper Library](https://lastminuteengineers.com/28byj48-stepper-motor-arduino-tutorial/#arduino-code-using-builtin-stepper-library) og settu upp á Breadboard. 

#### Punktar:
- [Mynd af tengingum](https://github.com/VESM1VS/Efni/blob/main/Myndir/pinout_steppermotor_keystudio.png)
- 28BYJ-48 Stepper motor dregur 240mA
- **EKKI** tengja stepper motor við 5V á Arduino, það getur skemmt Arduino.
- Notaðu 5V batterí fyrir [ULN2003 Stepper Motor Driver](https://wiki.keyestudio.com/Ks0208_keyestudio_ULN2003_Stepper_Motor_Driver)

> [Mitt Myndband](https://github.com/Zema1tis/VESM1/blob/main/Verkefni%205.4.mp4)

> [Minn Kóði](https://github.com/Zema1tis/VESM1/blob/main/Code_StepperMotor.ino)
---

<!--
### 5.5 Skrefamótor og AccelStepper safnið 
Fylgdu [kóðasýnidæmi með `AccelStepper` safni](https://lastminuteengineers.com/28byj48-stepper-motor-arduino-tutorial/#arduino-code-using-accelstepper-library) og settu upp á Breadboard. 
<br>
- It supports acceleration and deceleration.
- It supports half-step driving.
- It supports multiple simultaneous steppers.
-->


### 5.5 
1. Hvað er átt við með ***free current*** í rafmótorum?
> "Free current" er magn straums sem mótorinn dregur þegar hann er undir engu álagi.
2. Hvað er átt við með ***stall current*** í rafmótorum?
> "Stall current" er magn straums sem mótorinn dregur þegar hann stöðvast undir álagi.

Bjargir: [DC Motors](https://curriculum.vexrobotics.com/curriculum/speed-power-torque-and-dc-motors/dc-motors.html)

---

### 5.6
Farið á þessa [síðu](https://www.robotshop.com/en/brushed-dc-motor-6v-11500rpm.html)
 finnið eftirfarandi:
 - Á hvaða spennusviði vinnur hann?
> 3 V - 12 V.
 - Hver er hámarkssnúningshraði RPM (m.v. 6V)?
> 11,500 RPM (snúningar á mínútu).
 - Hver er lausagangs straumur (free run current) við 6V?
> 70 mA.
 - Hver er hámarksstraumur (stall current) við 6V?
> 800 mA.
 - Hver er þvermál öxuls?
> 2 mm.

---
 
### 5.7
 Útskýrðu hugtakið snúningsvægi (torque).
> Kraftur sem beinist í hring (snýr hlutum) er þekktur sem snúningsvægi. Snúningsvægi er snúningskraftur.
 
 Bjargir: [Classical Mechanics](https://curriculum.vexrobotics.com/curriculum/speed-power-torque-and-dc-motors/classical-mechanics.html)
 
---
 
### 5.8
Armur er 0,5m og neðan á honum er 0,1kg lóð, hvaða snúningsvægi verkar á hann?
> 0,1kg *  9,8m/s2 * 0,5 = 0.49 Nm. Það þarf DC mótor sem er með meira tog en 0.49 Nm því annars lyftir hann þessu ekki aðeins heldur við (stall).

***Sýnið útreikninga***

Bjargir: [Mælieiningar](https://github.com/VESM1VS/Efni/blob/main/Kennsluefni/Mælieiningar.md), [Classical Mechanics](https://curriculum.vexrobotics.com/curriculum/speed-power-torque-and-dc-motors/classical-mechanics.html)
 
---
 
### 5.9
Hve þungu lóði lyftir þetta talíukerfi?
> 5kg * 4 reipi = 20kg. 
 
![Talíukerfi](https://raw.githubusercontent.com/VESM1VS/Efni/main/Myndir/pulley.jpg)

Bjargir: [The Pulley - Simple Machines (myndband, 11 mín.)](https://youtu.be/GAegAHnfkMs)
 
---
 
### 5.10
Skoðið myndina vel og svarið 2 spurningum
 
![Gírar](https://raw.githubusercontent.com/VESM1VS/Efni/main/Myndir/girar.png)

1. Hvert er snúningsvægi út ef snúningsvægi mótors er 1Nm ?
> Compound Gear Reduction = Reduction 1 x Reduction 2 = (60 / 12) x (60 / 12) = (5) x (5) = 25.

> 1 Nm * 25 = 25 Nm.
2. Hver er snúningshraði út ef snúningshraði mótors er 1000 RPM ?
> Compound Gear Reduction = Reduction 1 x Reduction 2 = (60 / 12) x (60 / 12) = (5) x (5) = 25.

> 1000 RPM / 25 = 40 RPM.

Bjargir: [Gear Ratios](https://curriculum.vexrobotics.com/curriculum/mechanical-power-transmission/gear-ratios.html), [Compound Gear Reduction](https://curriculum.vexrobotics.com/curriculum/mechanical-power-transmission/compound-gear-reduction.html)
 
---
 
### 5.11
Útskýrðu hvað þetta línurit sýnir okkur.
> Línuritið sínir að straumur og togálag (torque load) eru hlutfallslega rétt. Meira togálag merkir meiri straumdráttur.
 
![mynd1](https://raw.githubusercontent.com/VESM1VS/Efni/main/Myndir/7.7.2%20Torque%20vs.%20Current%20Draw.png)

Bjargir: [DC Motors](https://curriculum.vexrobotics.com/curriculum/speed-power-torque-and-dc-motors/dc-motors.html)
 
---
**Nemandi:**
## **Saulius Saliamonas**
***
