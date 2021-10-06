**Fyrirmæli[Verkefni 5](https://github.com/VESM1VS/H21-1/blob/master/Verkefni/verkefni5.md)**

***

### 5.1 Mótorar og hreyfingar.

Kynntu þér eftirfarandi: 
1. [Motors and Motion](https://www.instructables.com/Motors-and-Motion/) 
1. [How does an Electric Motor work? (DC Motor)](https://www.youtube.com/watch?v=CWulQ1ZSE3c)

Svaraðu eftirfarandi:
1. Hvernig er stýrimótor (e. servo motor) ólíkur hefðbundnum DC mótor?
1. Hvernig er hægt að stjórna í hvora áttina DC mótor snýst án kóða?

---

### 5.2 Servo mótors 
Kynntu þér [Servo mótors](https://www.instructables.com/Servo-A-Go-Go/)

1. Settu upp og keyrðu `sweep` kóðann á brauðbretti [Sweep leiðbeiningar](https://lastminuteengineers.com/servo-motor-arduino-tutorial/#arduino-code-sweep)
2. Settu upp og keyrðu `Knob` kóðann á brauðbretti [Controlling Servo with a Potentiometer](https://lastminuteengineers.com/servo-motor-arduino-tutorial/#controlling-servo-with-a-potentiometer)

---

### 5.3 Rafþéttar (e. capasitors) 

Kynntu þér rafþétta (e. capasitors):
1. [Capacitors](https://www.instructables.com/lesson/Capacitors-2/)
1. [Circuit Playground: C is for Capacitor (myndband, 7 mín.)](https://learn.adafruit.com/circuit-playground-c-is-for-capacitor/video)

Svaraðu eftirfarandi:
1. Hver er munurinn á rafhlöðu og rafþétti?
1. Hver er munurinn á Nonpolarized (NPD) og polarized (PD) þéttum?
1. Afhverju er heppilegt að nota rafþéttir með mótor?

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
2. Hvað er átt við með ***stall current*** í rafmótorum?

Bjargir: [DC Motors](https://curriculum.vexrobotics.com/curriculum/speed-power-torque-and-dc-motors/dc-motors.html)

---

### 5.6
Farið á þessa [síðu](https://www.robotshop.com/en/brushed-dc-motor-6v-11500rpm.html)
 finnið eftirfarandi:
 - Á hvaða spennusviði vinnur hann?
 - Hver er hámarkssnúningshraði RPM (m.v. 6V)?
 - Hver er lausagangs straumur (free run current) við 6V?
 - Hver er hámarksstraumur (stall current) við 6V?
 - Hver er þvermál öxuls?
 
---
 
### 5.7
 Útskýrðu hugtakið snúningsvægi (torque).
 
 Bjargir: [Classical Mechanics](https://curriculum.vexrobotics.com/curriculum/speed-power-torque-and-dc-motors/classical-mechanics.html)
 
---
 
### 5.8
Armur er 0,5m og neðan á honum er 0,1kg lóð, hvaða snúningsvægi verkar á hann? 

***Sýnið útreikninga***

Bjargir: [Mælieiningar](https://github.com/VESM1VS/Efni/blob/main/Kennsluefni/Mælieiningar.md), [Classical Mechanics](https://curriculum.vexrobotics.com/curriculum/speed-power-torque-and-dc-motors/classical-mechanics.html)
 
---
 
### 5.9
Hve þungu lóði lyftir þetta talíukerfi?
 
![Talíukerfi](https://raw.githubusercontent.com/VESM1VS/Efni/main/Myndir/pulley.jpg)

Bjargir: [The Pulley - Simple Machines (myndband, 11 mín.)](https://youtu.be/GAegAHnfkMs)
 
---
 
### 5.10
Skoðið myndina vel og svarið 2 spurningum
 
![Gírar](https://raw.githubusercontent.com/VESM1VS/Efni/main/Myndir/girar.png)

1. Hvert er snúningsvægi út ef snúningsvægi mótors er 1Nm ?
1. Hver er snúningshraði út ef snúningshraði mótors er 1000 RPM ?

Bjargir: [Gear Ratios](https://curriculum.vexrobotics.com/curriculum/mechanical-power-transmission/gear-ratios.html), [Compound Gear Reduction](https://curriculum.vexrobotics.com/curriculum/mechanical-power-transmission/compound-gear-reduction.html)
 
---
 
### 5.11
Útskýrðu hvað þetta línurit sýnir okkur
 
![mynd1](https://raw.githubusercontent.com/VESM1VS/Efni/main/Myndir/7.7.2%20Torque%20vs.%20Current%20Draw.png)

Bjargir: [DC Motors](https://curriculum.vexrobotics.com/curriculum/speed-power-torque-and-dc-motors/dc-motors.html)
 
---

## Námsmat og skil

Búðu til í **private** Github Repository vefsíðu í wiki eða skrá með markdown sniði (.md).<br>
Taktu saman eftirfarandi:

- Tengla á myndbönd af verklegum verkefnum. Mundu að láta nafnið þitt og dagsetningu koma fram í myndbandinu.
- Tengla á kóðaskrár sem þú notar í verklegum verkefnum (upload kóðaskrár).
- Svör við öllum spurningunum.
