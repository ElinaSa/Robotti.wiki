Projektin kehitysympäristönä toimii **Arduino IDE 2.3.8**

# Kirjastot

Anturit ja muut komponentit tarvitsevat kirjastoja toimiakseen. Arduino IDE:n Library managerissa on runsaasti erilaisia kirjastoja valmiina asennettavaksi.  Mikäli tarvittavaa kirjastoa ei löydy valmiina, Seeedstudion sivustolta löytyy [ohjeet kirjastojen tuontiin](https://wiki.seeedstudio.com/How_to_install_Arduino_Library/).

## Käytetyt kirjastot
| Kirjasto | käyttötarkoitus | muuta |
|---|---|---|
Wire.h | mahdollistaa I2C-laitteiden kommunikoinnin | sisäänrakennettu stardardikirjasto, ei vaadi lataamista
Grove_I2C_Motor_Driver.h | mahdollistaa kahden tasavirtamoottorin tai yhden askelmoottorin ohjauksen I2C-väylän kautta | virallinen kirjasto Grove - I2C Motor Driver (L298P/V1.3) -moduulille
WiFi.h | yhdistää laitteen verkkoon ja mahdollistaa toimimisen palvelimena tai asiakkaana | kirjasto automaattisesti käytössä kun ESP32 on valittu Board Managerista
WebServer.h | mahdollistaa paikallisen http-palvelimen luomisen laitteelle, laitteen ohjaamiseen voi rakentaa verkkosivut tai katsoa dataa | Arduinon standardikirjasto 
