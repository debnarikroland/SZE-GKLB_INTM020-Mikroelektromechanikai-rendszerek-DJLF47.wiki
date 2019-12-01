## Széchenyi István Egyetem

### Távoli megfigyelés és vezérlés
### GKLB_INTM020
### Mikroelektromechanikai rendszerek

# Fejlesztői Dokumentáció

## Bevezető
Jelen dokumentáció egy távoli vezérlő és érzékelő rendszer mutat be, mely a Széchenyi István Egyetem GKLB_INTM020 kódú, Mikroelektromechanikai rendszerek készült. A beágyazott rendszer egy a piacon is kapható távóli vezérlést megoldó eszköz, tulajdonságaival rendelkezik, csak azonos költségen a beágyott rendszerrel több eszközt tudunk vezérelni és ez mellett, van a beágyazott rendszerben mozgásérzékelő, amely igény esetén tud értesíteni minket, hogy mozgást észlelt.
Ez melett, ezt a rendszert, lehetséges távfelügyeltben is üzemeltetni és ellenőrizni. ehez nincs más módunk, csak be kell jelentkeznünk az intm020.debnarik.com honlapra a személyes adatainkkal és utána tudjuk is irányítni az eszközt.

## Futási igények/követelmények specifikáció
A program tervezésekor és felépítésekor arra törekedtem, hogy a jelennormál otthon hálózati eszközein és villamos hálózatán komolyabb módosítást ne kelljen eszközölni, az eszköz használatához.



### Hardver specifikáció
- Arduino Mega2560 Rev3 - mikrovezérlő - (3,400 Ft)
- Arduino Ethernet Shield Module W5100 - ethernet hozzáférés - (1,700 Ft)
- HC-SR501 - mozgásérzékelő (400 Ft)
- 5V relé (350 Ft/db, 4 darab)
- jumper kábel - opcionális (kiválható szétszedett UTP kábel is)
- BreadBoard - kábelezéshez (400Ft)
- Router vagy switch
- Internet elérés
- Ellenálások

### Szoftver specifikáció

A program megírásához, szükséges egy fejlesztői környezet, amit az arduino.cc-ról lehetséges letőlteni, vagy .Net alatt Arduino pluginnal lehetséges ehez a hardverhez a szoftver fejlesztése, amelyben C vagy C++ nyelven szükséges megírni a programot.
A mikrovezérlőhöz szükséges még a fizikai kapcsolat, én egy USB porton keresztül oldottam meg.

### Kapcsolási rajz
![Homológ kapcsolási rajz](http://gklb.intm020.debnarik.com/kepek/arduino%20wire.PNG)

### Program felépítése

- Internet elérés biztosítása
- Adatok küldése API segítségével
- Adatok olvasása API sehítségével
- Mozgás értékelés

Internet elérés biztosítása
```c
include <Ethernet.h>
byte mac[] = {  0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xAB};
IPAddress ip(192, 168, 137, 200);
IPAddress myDns(192, 168, 137, 1);
char server[] = "www.gklb.intm020.debnarik.com";
EthernetClient client;

void setup()
{
  Serial.println("Initialize Ethernet with DHCP:");
  if (Ethernet.begin(mac) == 0) {
    Serial.println("Failed to configure Ethernet using DHCP");
    if (Ethernet.hardwareStatus() == EthernetNoHardware) {
      Serial.println("Ethernet shield was not found.  Sorry, can't run without hardware. :(");
      while (true) {
        delay(1);
      }
    }
    if (Ethernet.linkStatus() == LinkOFF) {
      Serial.println("Ethernet cable is not connected.");
    }
    Ethernet.begin(mac, ip, myDns);
    Serial.print("My IP address: ");
    Serial.println(Ethernet.localIP());
  } else {
    Serial.print("  DHCP assigned IP ");
    Serial.println(Ethernet.localIP());
  }
  delay(8000);
}
```