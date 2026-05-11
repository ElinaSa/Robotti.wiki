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


