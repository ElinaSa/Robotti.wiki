**I2C** eli Inter-Integrated Circuit on sarjaliikenneväylä, jonka avulla mikrokontrollerit (master) ja oheislaitteet (slave) voivat kommunikoida `SDA` (Serial Data) ja `SCL` (Serial Clock) -linjojen kautta. Usean laitteen ohjaamiseen tarvitaan vain kaksi johtoa. Laitteet tunnistetaan yksilöllisen osoitteen (I2C address) perusteella.

# Projektiin käytettyjen laitteiden I2C-osoitteet

| Laite | I2C-osoite |
|---|---|
Moottoriohjain | 0x0F
Gyroskooppi | 0x6A 


# Laitteen I2C-osoitteen selvittäminen

Usein laitteeseen on jo itseensä merkitty sen käyttämä I2C-osoite. Jos näin ei ole, osoitteen voi selvittää alla olevan ohjeen avulla .

Kun slave-laite (esim. sensori) on liitetty masteriin (esim. Arduino) ja master kytketty USB-kaapelilla tietokoneeseen, ajetaan alla oleva koodi Arduino IDE -ohjelmassa . Serial Monitor näyttää löydetyn I2C-laitteen osoitteen (esim. 0x0F).


```C++
/*********
  Rui Santos
  Complete project details at https://randomnerdtutorials.com  
*********/

#include <Wire.h>
 
void setup() {
  Wire.begin();
  Serial.begin(115200);
  Serial.println("\nI2C Scanner");
}
 
void loop() {
  byte error, address;
  int nDevices;
  Serial.println("Scanning...");
  nDevices = 0;
  for(address = 1; address < 127; address++ ) {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();
    if (error == 0) {
      Serial.print("I2C device found at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
      nDevices++;
    }
    else if (error==4) {
      Serial.print("Unknow error at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
    }    
  }
  if (nDevices == 0) {
    Serial.println("No I2C devices found\n");
  }
  else {
    Serial.println("done\n");
  }
  delay(5000);          
}


```

