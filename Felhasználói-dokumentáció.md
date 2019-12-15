## Széchenyi István Egyetem

### Távoli megfigyelés és vezérlés
### GKLB_INTM020
### Mikroelektromechanikai rendszerek

# Felhasználói dokumentáció

A felhasználói dokumetáció részletesen ismerteti az eszközök össze szerelését és adatgyűjtését.
### Általános tudnivalók
- Az eszközök össze szereléséhez szükséges gyenge áramú előképzettség.
- Olyan hálózattal kell rendelkezni, amelyen a forgalomirányító képes DHCP-zni az eszközt.
- A management felülethez szükséges internet elérés.
- A relékre kütött kapcsolható eszközökhöz gondossa válassza meg a lehetőségeit.

### Összeszerelés
Az Arduino Mega2560 mikrvezérlőre tegyük rá a W5100-as ethernet shieldet, ahogyan illeszkedik rá, figyeljünk, hogy a lábak ne görbüljenek el.  
Ezután kössük az a DHT11-es hőmérőnek az adat lábát az ethernet shield 2-es lábára.  
Fogjuk meg a PIR szenzorst és annak az adat lábát kössük a Mega2560 32-as lábára.
Majd a relék adat lábát kössük a 22,24,26,28,30-as kimenetekre az Arduino Mega-n.  
Ez után szükséges az eszközöknek a maradék lábát megfelelöen feszültség alá helyezni, illetve leföldeni, ha szükséges, akkor az ellenálások beépítése is szükséges.  
Ezek után Azrduinonak tápfeszültséget kell biztosítanunk. Majd ha ezzel megvagyunk, akkor az ethernet shild RJ45-ös csatlakozójára rá kell dugnunk egy hálózati kábelt.

### Login

Ezután navigálunk el a számítógépünk/laptopunk vagy számítógépünk segítségével az [intm020.debnarik.com](http://gklb.intm020.debnarik.com/) 

![login](http://gklb.intm020.debnarik.com/kepek/login.PNG)

Jelentkezzünk be a "default" jelszóval [aki ez elolvassa, az be tud jutni az admin-admin1234 párossal :)]"

### Sikeres bejelentkezés után, vezérlés

Ha sikeresen bejelentkeztünk akkor át leszünk irányítva a main page-ra, itt tudjuk vezérelni a csúszkák segítségével a rákötött reléket.

![index.php](http://gklb.intm020.debnarik.com/kepek/index.PNG)

### Gyűjtött adatok

Ha rákattintunk a "Hőmérsékleti adatok" gombra, akkor megjelenik az aktuális beírt hőmérsékleti és páratartalmi adat, és alatta egy időbélyeg, ami az utolsó észlelt mozgást írja a kihelyezett szenzor környezetében.  
Ezek alatt látszódik egy kis szám ami visszaszámol, ez azt mutatja, hogy mikor fognak újra frissülni az adatok.

![data](http://gklb.intm020.debnarik.com/kepek/data.PNG)

A honlapon megtalálható a Széchenyi István Egyetem informatika tanszékének a linkje, illetve a jelen dokumetáció GitHub repositorya.

