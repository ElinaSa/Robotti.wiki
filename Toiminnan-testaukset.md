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

# Moottoriohjain ja moottorit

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

## Kulkeminen suoraan 

1. Testataan kulkeeko robotti suoraan, jos molemmille moottoreille annetaan nopeudeksi 100. Ensimmäisellä testikerralla vaikuttaa oikean puoleinen moottori melko hallitsevalta.

2. Vaihdetaan vasemman moottorin nopeudeksi 150. Nyt näyttää vasen hallitsevan hieman enemmän.

3. Säädetään vasemman arvoa pienemmäksi, nyt 120. Vasen edelleen hieman hallitsevampi.

4. Tiputetaan vasemman arvoksi 105. Oikea ottaa taas vienosti hallinnan.

5. kerta toden sanoo, ehkä. Vasemman arvo on 110 ja oikean 100, robotti kulkee melko lailla suoraan. Pientä epävakautta on, mutta osansa siinä voi olla myös epätasaisella lattiapinnalla. Suunta on siis kutakuinkin oikea, mutta kulku on hieman nykivää.


## Moottoriohjain, kääntyminen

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
# Web-yhteys

## Yksinkertainen ohjaus selaimen avulla

Html-koodin avulla loin eri toiminnoille selaimeen napit, joilla robotin saa kulkemaan eteen- ja taaksepäin, pysähtymään sekä kääntymään oikealle ja vasemmalle. Wifi-yhteyksiin valitaan oikea olemassa oleva verkko salasanoineen, jolloin selaimen saa auki samassa verkossa olevalla tietokoneella tai älypuhelimella. ESP32 on yhdistetty tietokoneelle USB-kaapelilla ja porttina on COM3.

Älypuhelimen selaimella ohjattaessa tarkista nämä:
* Hotspot ja Bluetooth ovat päällä puhelimessa.
* Puhelimen asetuksissa on valittu 2.4 GHz verkko. ESP32 ei tue 5 GHz verkkoja.
* Tietokone, jolla Arduino IDE pyörii, näkyy puhelimen yhdistetyissä laitteissa.
* Tietokoneen verkoksi on valittu puhelimen verkko.

Koska ESP32 vaatii toimiakseen paljon virtaa erityisesti WiFi-yhteyttä muodostaessa, varmista myös, että virtalähde (ja USB-johto) antaa vähintään 500 mA - 1000 mA virtaa. USB-portillakin voi olla merkitystä.


```C++
// Kirjastot
#include <WiFi.h> // verkkoyhteys
#include <WebServer.h> // palvelin ja ohjaus
#include <Wire.h> // I2C-kommunikointi
#include "Grove_I2C_Motor_Driver.h" // moottoriohjaus I2C-väylän kautta

// WiFin yhteydet
const char* ssid = "xxx"; // valittu verkko 
const char* password = "xxx"; // tähän oikea salasana

WebServer server(80);

#define I2C_ADDRESS 0x0f // Grove I2C Motor Driver //

// HTML
const char index_html[] PROGMEM = R"rawliteral(
  <!DOCTYPE HTML>
  <html>
        <head>
            <title>ESP Input Form</title>
            <meta name="viewport" content="width=device-width, initial-scale=1">
        </head>
        <body>
            <text>Aja</text>
            <form action="/roboGO">
                <input type="submit" value="ROBO GO">
            </form><br>
             <text>Peruuta</text>
            <form action="/roboBACK">
                <input type="submit" value="ROBO BACK">
            </form><br>
            <text>Stop</text>
            <form action="/roboSTOP">
                <input type="submit" value="ROBO STOP">
            </form><br>
            <text>Vasemmalle</text>
            <form action="/roboLEFT">
                <input type="submit" value="ROBO LEFT">
            </form><br>
            <text>Oikealle</text>
            <form action="/roboRIGHT">
                <input type="submit" value="ROBO RIGHT">
            </form><br>
        </body>
    </html>
)rawliteral";

void setup() 
{   
    WiFi.begin(ssid, password); // Alustaa verkkoyhteyden
    Serial.begin(115200); // Sarjaliikenne aukaistaan
    Serial.println("Wifi yhdistyy");

    // Luuppi jossa ollaan, kunnes wifi-yhteys on olemassa
    while(WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print (".");  
    }  

    // Ip-osoite välttämätön 
    Serial.println(WiFi.localIP());
    server.on("/", handleHTTPRoot); //"http://192.168.68.101/"
    server.on("/roboGO", handleRoboGo);
    server.on("/roboBACK", handleRoboBack);
    server.on("/roboSTOP", handleRoboStop);
    server.on("/roboLEFT", handleRoboLeft);
    server.on("/roboRIGHT", handleRoboRight);
    server.begin();

    delay(5000); // Odotetaan että yhteys muodostuu
    Wire.begin(); // Alustaa I2C-väylän
    Motor.begin(I2C_ADDRESS); // Alustaa moottoriohjaimen
    
    Serial.println("Kaikki alustettu...");
}

void loop() 
{
    // webbiserveri
    server.handleClient();
}

void handleRoboGo()
{
    Serial.println("Etiäpäin!");
    Motor.speed(MOTOR1, 110); // Vas.puoleinen moottori
    Motor.speed(MOTOR2, 100); // Oikeanpuol. moottori
    delay(1000);
    server.send_P(200, "text/html", index_html);
}

void handleRoboBack()
{
    Serial.println("Peruutus!");
    Motor.speed(MOTOR1, -110); // Vas.puoleinen moottori
    Motor.speed(MOTOR2, -100); // Oikeanpuol. moottori
    delay(1000);
    server.send_P(200, "text/html", index_html);
}

void handleRoboStop()
{
    Serial.println("Stop!");
    Motor.stop(MOTOR1);
    Motor.stop(MOTOR2);   
    server.send_P(200, "text/html", index_html);
}

void handleRoboLeft()
{
    Serial.println("Käännös vasempaan");
    Motor.speed(MOTOR1, -50);
    Motor.speed(MOTOR2, 100);
    delay(1000);
    server.send_P(200, "text/html", index_html);
}

void handleRoboRight()
{
    Serial.println("Käännös oikeaan");
    Motor.speed(MOTOR1, 100);
    Motor.speed(MOTOR2, -50);
    delay(1000);
    server.send_P(200, "text/html", index_html);
}

void handleHTTPRoot()
{
  Serial.println("Handle HTTP root");
  server.send_P(200, "text/html", " index_html");
}
```

Ohjausnapit selaimessa näyttävät tältä:

<img width="520" height="397" alt="image" src="https://github.com/user-attachments/assets/bfe7956d-f948-48a4-be14-2e4cfbd96c2f" />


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

# Linjasensoreiden käyttö pysähtymiseen

Jotta robotin saa pidettyä rajatulla alueella, tehdään koodi, jonka avulla tyyppi saadaan pysähtymään kun raja tulee vastaan. 

Alueen raja on musta, jolloin sensoreiden arvo kulkiessa tulee olla pienempi kuin edellä testissä saadut mustan arvot ja kun vastaan tule raja-arvon ylittävä kohta, robotti pysähtyy.

```C
#include <Wire.h>

#include "Grove_I2C_Motor_Driver.h" 

#define I2C_ADDRESS 0x0f /* Grove I2C Motor Driver */

int lineSensor1 = 27; // Vasen linjasensori
int lineSensor2 = 33; // Oikea linjasensori

void setup() {   
    Serial.begin(115200); // Sarjaliikenne aukaistaan
    delay(5000); // Odotetaan että yhteys muodostuu
    Wire.begin(); // Alustaa I2C-väylän
    Motor.begin(I2C_ADDRESS); // Alustaa moottoriohjaimen
    pinMode(lineSensor1, INPUT); // Vasen linjasensori
    pinMode(lineSensor2, INPUT); // Oikea linjasensori
}

void loop() {
    int leftData = analogRead(lineSensor1); 
    int rightData = analogRead(lineSensor2);
    Serial.println(leftData);
    Serial.println(rightData);

    // Jos molemmat sensorit näkevät valkoista, mennään suoraan
    if (leftData <3000, rightData <3000) {      
        Motor.speed(MOTOR1, 110);
        Motor.speed(MOTOR2, 100);
        delay(100);
    }
    // Jos molemmat sensorit näkevät mustaa, pysähdytään
    if (leftData >3500, rightData >3500) {  
        Motor.stop(MOTOR1);
        Motor.stop(MOTOR2);
    }

    delay(50);
     
}

```


