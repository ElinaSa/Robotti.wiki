# ESP32 yhteys

ESP32:n suositeltu standardinopeus on 115200 baudia.
Laudan hieman hitaan käynnistymisen vuoksi aloitukseen on lisätty viivettä, jolloin myös setupin Serial.println saadaan toimimaan.

```C++
void setup() {   
    Serial.begin(115200);
    delay(5000); //Odotetaan että yhteys muodostuu
    Serial.println("Käynnistetään...");
}

void loop() {
   Serial.println("Toimii");
   delay(1000);
}
```

# Moottoriohjain, moottorien kulkusuunnat

## Erilliset pyörimissuuntien kokeilut

Testattu erikseen kummankin moottorin kulku eteenpäin, esimerkkikoodi on moottorin 1 eteenpäin kulun testaus. 
Huom! Kun testataan vain toisen moottorin toimintaa, robotti tekee pyörähdyksen koska toinen rengas ei liiku lainkaan.

```C++

#include <Wire.h>

#include "Grove_I2C_Motor_Driver.h" 

#define I2C_ADDRESS 0x0f /* Grove I2C Motor Driver */

void setup() {   
    Serial.begin(115200); // Sarjaliikenne aukaistaan
    delay(5000); // Odotetaan että yhteys muodostuu
    Serial.println("Käynnistetään...");
    Wire.begin(); // Alustaa I2C-väylän
    Motor.begin(I2C_ADDRESS); // Alustaa moottoriohjaimen
    Serial.println("Kaikki alustettu...");
}

void loop() {
    // Suunta eteenpäin MOTOR1
    Motor.speed(MOTOR1, 100);
    Serial.println("Vasen moottori Eteenpäin");
    delay(500);
    // Stop MOTOR1
    Serial.println("Stop");
    Motor.stop(MOTOR1);
    delay(1000);    
}
```

**Moottori 1, vasen moottori** eteenpäin toimii moitteettomasti suunta-arvolla 100 jo ensimmäisellä testikerralla.

**Moottori 2, oikea moottori** vetää takaperin ensimmäisessä testissä suunta-arvolla 100.
Moottorit on asennettu peilikuvina, jolloin toisella moottorilla on arvolla 100 eri pyörimissuunta kuin ensimmäisellä. Korjaus tehdään joko vaihtamalla toisen moottorin pyörimissuunta koodissa asettamalla arvo miinusmerkkiseksi tai vaihtamalla moottorin johdot ristiin. 
Selkeyden vuoksi vaihdoin johtojen paikkaa, jolloin molempien moottoreiden pitäisi positiivisella luvulla pyöriä eteenpäin. Vaihdon jälkeen toisella testauskerralla myös oikea moottori pyörittää rengasta oikeaan suuntaan.

# Kulkeminen suoraan 

1. Testataan kulkeeko robotti suoraan, jos molemmille moottoreille annetaan nopeudeksi 100. Ensimmäisellä testikerralla vaikuttaa oikean puoleinen moottori melko hallitsevalta.

2. Vaihdetaan vasemman moottorin nopeudeksi 150. Nyt näyttää vasen hallitsevan hieman enemmän.

3. Säädetään vasemman arvoa pienemmäksi, nyt 120. Vasen edelleen hieman hallitsevampi.

4. Tiputetaan vasemman arvoksi 105. Oikea ottaa taas vienosti hallinnan.

5. kerta toden sanoo, ehkä. Vasemman arvo on 110 ja oikean 100, robotti kulkee melko lailla suoraan. Pientä epävakautta on, mutta osansa siinä voi olla myös epätasaisella lattiapinnalla. Suunta on siis kutakuinkin oikea, mutta kulku on hieman nykivää.


# Moottoriohjain, kääntyminen

Roboin kääntymistä kokeilin alla olevalla koodilla
 ```C++
#include <Wire.h>

#include "Grove_I2C_Motor_Driver.h" 

#define I2C_ADDRESS 0x0f /* Grove I2C Motor Driver */

void setup() {   
    Wire.begin(); 
    Serial.begin(115200);
    Motor.begin(I2C_ADDRESS);
}

void loop() {
    // Set speed of MOTOR1, Clockwise, speed: -100~100
    Motor.speed(MOTOR1, 50);
    Serial.println("Motor 1");
    // Set speed of MOTOR2, Anticlockwise
    Motor.speed(MOTOR2, -70);
    Serial.println("Motor 2");
    delay(5000);
    // Change speed and direction of MOTOR1
    Motor.speed(MOTOR1, -100);
    // Change speed and direction of MOTOR2
    Motor.speed(MOTOR2, 100);
    delay(5000);
    // Stop MOTOR1 and MOTOR2
    Serial.println("Stop");
    Motor.stop(MOTOR1);
    Motor.stop(MOTOR2);
    
}
```


# Linjasensoreiden arvojen selvitys

Saadakseni linjasensoreille mahdollisimman luotettavat arvot mustalle ja valkoiselle pohjalle testasin kumpaakin sensoria erikseen kahdella eri valkoisella pohjalla sekä kolmella eri mustalla pohjalla. Käytetyt valkoiset pohjat olivat himmeähkö hieman taitetun valkoinen pöytätaso (alusta 1) ja puolikiiltävä puhtaan valkoinen tulostuskartonki (alusta 2). Mustia pohjia olivat matta askartelukartonki (alusta 3) , puolikiiltävä harmaanmusta jätesäkki (alusta 4) sekä kiiltävä, mutta naarmuuntunut pöytätaso (alusta 5). 
Erilaiset pinnat antoivat hieman erilaisia tuloksia. Valkoisen pienimmät arvot tulivat taitetun valkoisella alustalla ja arvot olivat suurempia kiiltävämmällä puhtaan valkoisella. Mustan pienimmät arvot tulivat kiiltävällä tasolla ja suurimmat puolikiiltävällä harmaanmustalla muovilla. Tulosten otanta on tehty ottamalla kuvakaappaus Serial Monitorin sillä hetkellä näkyvissä olevista luvuista.

## Testikoodi

Vasen linjasensori
```C++
void setup() {   
    Serial.begin(115200);
    pinMode(27, INPUT);
}

void loop() {
    int sensorData = analogRead(27);
    Serial.println(sensorData);     
}
```

Oikea linjasensori
```C++
void setup() {   
    Serial.begin(115200);
    pinMode(33, INPUT);
}

void loop() {
    int sensorData = analogRead(33);
    Serial.println(sensorData);     
}
```

## Testitulokset

### Valkoinen

**Valkoisen arvot ovat välillä 2551 - 2911**

| Sensori | alusta | otanta | pienin arvo | suurin arvo |
|---|---|---|---|---|
vasen pin 27| valkoinen 1 | 13 arvoa | 2551 | 2596
vasen pin 27| valkoinen 2 | 13 arvoa | 2559 | 2603
oikea pin 33| valkoinen 1 | 19 arvoa | 2819 | 2873
oikea pin 33| valkoinen 2 | 19 arvoa | 2841 | 2911

### Musta

**Mustan arvot ovat välillä 3658 - 4063**

| Sensori | alusta | otanta | pienin arvo | suurin arvo |
|---|---|---|---|---|
vasen pin 27| musta 3 | 19 arvoa | 3798 | 3874
vasen pin 27| musta 4 | 19 arvoa | 3981 | 4063
vasen pin 27| musta 5 | 19 arvoa | 3658 | 3739
oikea pin 33| musta 3 | 19 arvoa | 3856 | 3953
oikea pin 33| musta 4 | 19 arvoa | 3865 | 3888
oikea pin 33| musta 5 | 19 arvoa | 3822 | 3911


