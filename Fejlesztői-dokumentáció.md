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
- Mozgás érzékelés, szenzorok olvasása, vezérlés átadás

### Internet elérés biztosítása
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

Ebben a részben a mikrovezérlő érzékelő első sorban, hogy rajta található az ethernet shiled vagy sem, majd ezután ellenőrzni, hogy az UTP kábel linkel vagy sem, majd megptóbálja magát a hálózatra regisztrálni az előre beálított IP címmel, ha ez nem sikerül akkor automatikus kér egy DHCP címet  a routertől.

### APIk
```c
void httpRequestHomerseklet() {
  client.stop();
    if (client.connect(server, 80)) {
    client.println(url);
    client.println("Host: www.gklb.intm020.debnarik.com");
    client.println("User-Agent: arduino-ethernet");
    client.println("Connection: close");
    client.println();
    

    lastConnectionTime = millis();
  } else {
    //Serial.println("connection failed");
    void(* resetFunc) (void) = 0;
  }
}
```

Ebben a részben csatlakozik a mikrovezérlő az adatbázishoz, egy api segítségével, ebben a részben hajtódik végre a POST és a GET utasítás, egy paramétertől függ a függvény lefutása, az url változótol.
```c
url = "POST /API/add.php?temp1=" + homerseklet + "&hum1=" + paratartalom + "&move=0 HTTP/1.1";
url = "POST /API/add.php?temp1=0&hum1=0&move=1 HTTP/1.1";
```
Az első url sor egy olyan sort tartalmazz ami már az összegyűjtött adatokat küldi az API-nak ami beregisztrálja az adatbázisba a kapott sorokat.

A második sor az azt regisztrálja, ha mozgást érzékel az érzékelő az érzékenyésgre állított környezetében

### Mozgás érzékelés, szenzorok olvasása, vezérlés átadás
```c
void loop() 
{
  if (client.available()) {
    html = "";
    while(client.available())
    {
      char c = client.read();
      html = html + c;
      Serial.print(c);
    }
  }
  if(i < 15)
  {
    Serial.println("I erteke: " + i);
    val = digitalRead(30);
    if(val == HIGH)
    {
      i = 49;
      val = LOW;
    }
    if (html.indexOf("nochange") < 0)
    {
      if(html.indexOf("hall:on") > 0)
      {
        digitalWrite(24, HIGH);
        Serial.println ("felkapcsolas");
      }
      else
      {
        digitalWrite(24,LOW);
        Serial.println ("lekapcsolas");
      }
      
      if(html.indexOf("kitchen:on") > 0)
      {
        digitalWrite(26, HIGH);
        Serial.println ("felkapcsolas");
      }
      else
      {
        digitalWrite(26,LOW);
        Serial.println ("lekapcsolas");
      }
    
      if(html.indexOf("bathroom:on") > 0)
      {
        digitalWrite(28, HIGH);
        Serial.println ("felkapcsolas");
      }
      else
      {
        digitalWrite(28,LOW);
        Serial.println ("lekapcsolas");
      }
    }
    url ="GET /API/read.php HTTP/1.1";
    httpRequestHomerseklet();
    delay(500);
    i++;
  }
  else if (i == 50)
  {
    url = "POST /API/add.php?temp1=0&hum1=0&move=1 HTTP/1.1";
      httpRequestHomerseklet();
    i = 0;
  }
  else
  {
    homerseklet = "";
    paratartalom = "";
  
    h = (int) dht.readHumidity();
    t = (int) dht.readTemperature();
    
    homerseklet = String(t);
    paratartalom = String(h);
    url = "POST /API/add.php?temp1=" + homerseklet + "&hum1=" + paratartalom + "&move=0 HTTP/1.1";
      httpRequestHomerseklet();
    i = 0;
  }
}
```

A beágyazott redszernek a magja a void loop()-ban található, itt történik minden adat kiértékelése és gyűjtése, majd a megfelelő helyekre való eljutattása.
A 
```(client.available())``` függvény azt a célt szolgálja, hogy ha a program az etherneten shielden keresztül fogad adatot, akkor ez a függvény olvassa ki az adatokat és tárolja el későbbi végrehajtásra.

Az alatta található if-else részben történik a ciklikusan beálított adatgyűjtés illetve, adat továbbítás és adat kiolvasás. Az i vátozó értéke határozza meg a metódusokat gyakoriságát. Feltétel telejsülés esetén vagy trigger esetén lefut egy már említett http-post, ami az adatokat továbbítja az adatbázis szervernek, vagy lekér az adatbázisból adatokat.

### Weboldal
A mikrovezérlőt az [intm020.debnarik.com](http://gklb.intm020.debnarik.com/) címen lehet elérni, ahova egy előre beálított felhasználónév-jelszó párossal lehetséges belépni.
A weboldalhoz szükséges forráskódok a [webserver](https://github.com/debnarikroland/SZE-GKLB_INTM020-Mikroelektromechanikai-rendszerek-DJLF47/tree/master/webserver) mappa alatt találhatóak.

### Adatbázis
A feladathoz egy adatbázison belül 5 táblát hoztam létre a felhasználóknak, mozgás érzékelésnek, hőmérsekletnek, páratartalomnak és a vezérlők utolsó módosítitt státuszára.
Ezek a táblák egyszerű felépítésűek, általában a táblák az id, value és timestamp felépítésűek, természetesen a felhasználókat tároló nem így néz ki.