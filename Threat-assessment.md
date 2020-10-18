A **threat assessment** folyamatát két nagy részre bontva végezzük el. Az első maguknak az _asset_-eknek az azonosítása, majd ezután dolgozzuk ki a támadó modellt és állapítjuk meg az asset-ekre leselkedő különböző _threat_-eket.

## _Asset-ek_ azonosítása

A _use-case_-eknek megfelelően az alkalmazás felhasználói két szerepkörben jelennek meg. Az általános szerepre **felhasználó**-ként hivatkozunk és emellett megjelenik egy **adminisztrátor**-i szerep is. Az adminisztrátor képes minden olyan funkciót használni, amit a felhasználó, azonban van pár egyéb lehetősége is, amit láthatunk a _use-case_-eknél. A további leírásban, így, amikor _felhasználó_ van említve, az vonatkozik az adminisztrátorokra is.

Három fajta _asset_-et különböztetünk meg:

* Fizikai
* Emberi
* Logikai

Ez alapján a felbontás alapján elkezdhetjük meghatározni a rendszer különböző részeit, méghozzá a _use-case_-ekből kiindulva.

A fizikai _asset_-ek csoportjába tartoznak a hardver eszközök, mind például a szerver gép, amin a szoftverek futni fognak, valamint a hálózati eszközök, amik biztosítják a távoli elérését a rendszernek.

A fent említettek alapján kétféle emberi _asset_-et állapíthatunk meg, a **felhasználót** és az **adminisztrátort**.

A logikai _asset_-ek meghatározásához az adatfolyam végig gondolása a célszerű, hiszen ennek segítségével tudjuk meghatározni az egyes funkciókat megvalósító komponenseket. A felhasználó a rendszert egy böngészőben futó kliens segítségével érheti el. Annak érdekében, hogy a felhasználók biztonságosan használhassák az alkalmazást, minden funkció bejelentkezéshez kötött. Ebből kifolyólag mindenképp szükség van egy az authentikációt végző komponensre. Ezt a komponenst támogatnia kell egy olyan alrendszernek, ami kezeli a felhasználói adatokat együttműködve egy adatbázissal, ahol az adatok tárolása történik. A regisztrációt is ez a komponens végzi. Mivel a felhasználói adatok módosítása, illetve a felhasználók törlése szerepkörhöz kötött tevékenységek, ezért szükségünk van egy hozzáférés-védelmi komponenshez is ami a felhasználói adatkezelővel kommunikál.

Az alkalmazás központi funkcionalitása a _CAFF_ fájlok kereskedése. Ehhez a felhasználóknak tudniuk kell feltölteni illetve letölteni ilyen fájlokat, valamint a rendszernek ezeket el kell tárolnia. Ezt egy fájlkezelő komponens fogja megvalósítani, aminek együtt kell működnie egy fájlrendszerrel a fájlok permanens tárolásához.

A felhasználók az egyes termékeknél, vagyis _CAFF_ fájloknál megtekinthetnek egy előnézetet a böngészőben. Ezt egy külön előnézet generáló komponens fogja elkészíteni, ami ezáltal szintén hozzáfér a fájlrendszerhez, ahol a fájlok találhatóak.

A webáruház lényegi funkcionalitását, vagyis a fájlok keresését, vásárlását és a kommentek írását az áruház komponens fogja szolgáltatni, ami együttműködik egy a fájlok adatait (és a hozzájuk tartozó kommenteket) tároló adatbázissal.

### Adatfolyam ábra
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/pangolin-data-flow-diagram.png?raw=true)

## Támadó modell kidolgozása

A modell kidolgozásához a fent említett _asset_-ekből célszerű kiindulni, vagyis azok gyengeségeiből. A _STRIDE_ keretrendszer segítségével rendszerezhetjük a veszélyforrásokat.

Az egyes veszélyforrások mellé, ún. _abuse-case_-eket sorolunk fel, amelyek támadási szcenáriók.

* **Megszemélyesítés** - A támadó megpróbálhat egy valódi felhasználó nevében eljárni és különböző műveleteket végezni, például a felhasználó kárára CAFF fájlokat letölteni, amiket valójában a támadó szerez meg. Ekkor a támadó lehet külső szereplő, de akár egy másik felhasználó is. Előfordulat továbbá olyan is, hogy más felhasználó nevében tölt fel fájlokat a rosszindulatú ember, és árusítja azokat. Valamint megszemélyesítés lehet más nevében való komment hagyása is. Előfordulhat, hogy más felhasználó, esetleg külső személy megpróbálja a saját adatait megadni egy friss más nevében feltöltött állomány esetén, vagy éppen egy már meglévő kép információit úgy változtatni, hogy a vásárlók az ő személyét lássák.
* **Hamisítás** - a belső folyamatok, adattárak és az adatfolyamok megvalósítása során, sokféleképpen támadhatnak a támadók. Például implementációs sérülékenységek kihasználásával megváltoztathatják a támadók a komponensek viselkedését, különösképpen a _CAFF_ fájlok feldolgozása hordoz veszélyeket, hiszen a képek kódreprezentációjában el lehet rejteni támadó script-eket. Az adattárak kompromittálása során hamis adatokat helyezhetnek
el az adatbázisokban, pl. jogtalanul megváltoztathatják az egyes képek tulajdonosát vagy közvetlen hozzáférés szerzése esetén le is tölthetnek ingyenesen állományokat. Az adatfolyamoknál a komponensek közötti kérések és válaszok manipulációja jelenik meg támadási felületként. A távoli autentikációs szerver esetén ha a támadók hozzáférnek a webszerver és az autentikációs szerver közötti hálózathoz, akkor megpróbálhatják a hálózati csomagokban utazó kéréseket és válaszokat módosítani. Előfordulhat, hogy sikertelen autentikáció sikeresre változtatásával próbálkoznak majd.
* **Tevékenység letagadása** - Egy adott vásárlást a támadó megpróbálhat letagadni. Feltölthet egy felhasználó egy kártékony fájlt, majd megpróbálhatja letagadni, hogy azt ő töltötte fel. Az admin jogot szerzett támadó megpróbálhatja eltüntetni az alapesetben "jogosulatlan" tevékenységeinek a nyomát
* **Információ szivárgás** - Érintheti a belső folyamatokat, a tárolt adatokat és adatfolyamokat. Előfordulhat, hogy kiszivárogtatják a képek kódolt adatait, és így nem kell azokat már többé megvásárolni, hiszen ingyenesen elérhetővé válnak. A támadók próbálkozhatnak a felhasználói és kép adatok egyéb metainformációinak a kiszivárogtatásával. Kiszivároghat a különböző fájlrendszerek pontos működése, a szerverek felépítése, ami elősegíti a további támadások kivitelezését. Kiszivároghatnak a bejelentkezett felhasználók adatai, ami elősegítheti egy bejelentkezett user megszemélyesítését.
* **Szolgáltatás-megtagadás** - A támadók megpróbálhatják a webszervert rengeteg kéréssel rövid időn belül bombázni (DoS), így elérhetetlenné téve azt. Rosszabb esetben a szerver túrterhelése annak leállásához is vezethet. Megpróbálhatják tönkre tenni a weboldalt úgy, hogy az autentikációs szervert elérhetetlenné teszik ezzel arra számítva, hogy esetleg bejuthatnak bejelentkezés nélkül az áruházba, vagy épp azzal a céllal, hogy senki ne használhassa a weboldalt. A túlterhelés minden egyes komponens esetén kritikus lehet ami kiemelt figyelmet igényel a biztonsági kérdésekben. Amennyiben a telepítés során a különböző szerverek különböző fizikai lokációkba kerülnek elhelyezésre, akkor előfordulhat, hogy megpróbálják elvágni hálózati szinten a modulokat egymástól. Előfordulhat, hogy rosszindulatú bemenet miat összeomlik a rendszer (buffer overflow, sql injection stb.).
* **Jogosultsági szint emelése** - Esetünkben csupán két darab jogosultsági szint létezik. Idesorolható, hogy a kép tulajdonosává szeretnének avanzsálni a támadók és ily módon letöltési szám növekedéshez jutni. Ugyanakkor a valódi jogosultsági szint emelésről akkor lehet beszélni, mikor megpróbálnak kívülállók, vagy csak felhasználói jogosultsággal rendelkezők adminisztrátori privilégiumokhoz jutni. Adminként lehetőség van az adattárak adatait módosítani, ott mindenki más értékeihez hozzáférni, ezért ezt fontos elkerülni.