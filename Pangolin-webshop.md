Welcome to the pangolin-webshop wiki!

# Funkcionális követelmények
### Követelmények
A felhasználóknak:
* kell tudniuk regisztrálni és belépni.
* kell tudniuk CAFF fájlt feltölteni, letölteni, keresni.
* kell tudniuk CAFF fájlhoz megjegyzést hozzáfűzni.
* el kell tudniuk távolról érni az áruházat egy böngésző segítségével.

Az adminisztrátoroknak:
* kell tudniuk felhasználók adatait módosítani.
* kell tudniuk felhasználók fiókjait törölni.
* minden olyan funkciót el kell tudni érniük, amit egy normál felhasználó elér.


***

### Use-case diagram
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/functional_requirements.png?raw=true)

***

# Biztonsági követelmények és célok (CIA AAA)
A funkcionális követelményeknél láttuk, hogy a webshoppal interakcióba lépő szereplők lehetnek felhasználók, vagy adminisztrátorok. Mivel a webshoppal összeköthető interakcióikat nem tudjuk kontrollálni, ezért biztonsági követelményekre lesz szükségünk. A felhasználókról személyes adatokat fogunk tárolni.

A következő **CIA és AAA** követelményeket határoztuk meg:
* **Bizalmasság**
    * A felhasználók személyes adataihoz csak az adott felhasználók maguk, illetve az adminisztrátorok férhetnek hozzá.
    * A felhasználók által feltöltött CAFF fájlokhoz az összes felhasználó hozzáférhet.
* **Integritás**
    * A felhasználók csak önmaguk nevében tölthetnek fel CAFF fájlokat.
    * A felhasználók személyes adatait csak az adminisztrátorok módosíthatják.
    * Felhasználói fiókot törölni csak az adminisztrátorok tudnak.
* **Elérhetőség**
    * A webshopot bármikor el kell tudni érni.
* **Autentikáció**
    * A webshopot csak bejelentkezés után használhatják a felhasználók.
    * Felhasználót bárki regisztrálhat.
* **Autorizáció**
    * A felhasználói fiók törlése és a személyes adatok módosítása szerepkörhöz kötött tevékenység.
* **Auditálás**
    * A felhasználók, illetve adminisztrátorok tevékenységét naplózni kell.

***
# Threat assessment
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

***
# Szükséges biztonsági funkcionalitások
A biztonsági funkcionalitások meghatározásában döntő szerepet játszanak a biztonsági követelmények és az identifikált abuse case-ek.

A webshop szolgáltatásainak a használatához első körben **authentikációra** van szükségünk. Erre több lehetőség is létezik, de mivel a webshop webes felületen elérhető rendszer lesz ezért a jelszó alapú authentikáció a legnyilvánvalóbb választás.

Mivel két szerepkörünk van (a sima felhasználó, és a több jogosultsággal rendelkező "testvére", az adminisztrátor), ezért érdemes az egyes elvégezhető műveleteket szerepkörhöz kötni. Tehát szerep alapú **autorizációs** mechanizmust kell megvalósítanunk.

A felhasználók személyes adatait és a jelszavukat védenünk kell a kiszivárgás ellen. Pont ezért a szenzitív adatokat **titkosítani** kell tárolásnál és átvitelnél egyaránt. Tehát a CAFF/CIFF fájlok titkosítása szükséges a fájlrendszeren. A jelszavak **hashelve és sózva** vannak tárolva. Továbbá **jelszó policy**-t alkalmazunk: (1) a jelszó alfanumerikus és a következő speciális karakterekből állhat: !.?@ (2) a jelszó minimum 8 karakter hosszú.

Továbbá a kommentek illetve a feltöltött fájlok is egy potenciális veszélyforrást jelentenek. SQL injection elkerülése érdekében (ahol lehetséges) **felparaméterezett SQL lekérdezéseket** (Prepared statements) használjunk, különben **validáljuk** az inputot illetve **escape-eljük** a támadáshoz használható speciális karaktereket. Buffer overflow típusú támadásokat (CAFF/CIFF fájlok feltöltésénél) szintén validálással szeretnénk megakadályozni.


***
# A rendszer struktúrája
A rendszer több komponensből áll, melyeket a fenti ábra szemléltet. A rendszer összesen 8 interfészt nyújt a felhasználók számára:
* **Regisztráció**: A felhasználók ezen az interfészen keresztül tudnak regisztrálni a rendszerbe.
* **Bejelentkezés**: A felhasználók ezen az interfészen keresztül tudnak belépni a rendszerbe.
* **Felhasználó törlése**: A adminisztrátorok ezen az interfészen keresztül tudnak egy felhasználót törölni a rendszerből.
* **Felhasználó adatainak módosítása**: A adminisztrátorok ezen az interfészen keresztül tudják egy felhasználó adatait módosítani.
* **CAFF fájl letöltése**: A felhasználók ezen az interfészen keresztül tudnak letölteni egy CAFF fájlt.
* **CAFF fájl feltöltése**: A felhasználók ezen az interfészen keresztül tudnak feltölteni egy CAFF fájlt.
* **CAFF fájl keresése**: A felhasználók ezen az interfészen keresztül tudnak keresni egy CAFF fájlt.
* **CAFF fájlhoz megjegyzés írása**: A felhasználók ezen az interfészen keresztül tudnak megjegyzést fűzni egy CAFF fájlhoz.

A felhasználói és személyes adatokat a felhasználói adatbázisban tároljuk. Az adatok kezeléséhez egy különálló logikai komponenst fogunk megvalósítani. A fájlok tárolása és kezelése ugyanilyen séma szerint lesz implementálva. Mivel a **CAFF fájl feltöltése** és **CAFF fáljhoz megjegyzés írása** interfészek megvalósításához szükség van a felhasználók azonosítójára, ennek átadására külön interfészt hozunk létre a két logikai komponens között. Mindkét logikai komponens (**Felhasználói adatkezelő**, **Áruház**) naplózza az elvégzett tevékenységeket.

A rendszer komponens diagramján az UMLsec segítségével jelenítettünk meg biztonsági követelményeket. A rendszer szempontjából kritikus fontosságú erőforrások az adatbázisok és a napló, ezért ezeket **<< critical >>** sztereotípiával láttunk el. A **Felhasználói adatbázis** és a **Termék adatbázis** esetében tagged value-kal jeleztük a kritikus fontosságú aspektusokat. Az adatbázisokat és naplókat felhasználó komponensek dependenciákon keresztül mutatják függésüket az erőforrásoktól. A dependenciákon szintén sztereotípiákkal jelezzük a felhasználás során biztosítandó biztonsági követelményeket. A felhasználók számára elérhető interfészeken tagged value-k mutatják, hogy az azt megvalósító komponenseknek a rendszer milyen aspektusait kell megvédeniük.

### Komponens diagram
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/components.png?raw=true)

### Komponens diagram UMLsec kiterjesztéssel
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/components_umlsec.png?raw=true)

***
# A rendszer viselkedése
Ez a szekció hivatott ismertetni a rendszer funkcionalitásához tartozó viselkedéseket. Természetesen a felhasználótól származó inputok validálása és azok körültekintő használata kiemelt figyelmet kap, ugyanakkor ennek a konkrét (részletes) ismertetése nem célja a szekvenciadiagramoknak.

# Szekvencia diagramok
## Regisztráció

A regisztráció folyamatát egy felhasználó tudja kezdeményezni egy regisztrációs kéréssel. A kérés beérkezik a felhaszhnálói adatkezelőhöz. Itt nem történik szerep ellenőrzés, hiszen új felhasználóról van szó, és regisztrálni bárki regisztrálhat. A felhasználói adatkezelő az új felhasználó regisztrációját végrehatja, és ennek a kimenetelétől függően vagy hibával, vagy a siker nyugtázásával tér vissza a felhasználóhoz.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/registration.png?raw=true)

## Bejelentkezés

A bejelentkezés folyamatát a felhasználó tudja kezdeményezni egy bejelentkezési kéréssel. A kérés a felhasználói adatkezelőhöz érkezik be. Itt nem történik szerepkör ellenőrzés, csupán a felhasználó bejelentkezési adatai kerülnek ellenőrzésre. Amennyiben ezek helyesek sikeres bejelentkezésről kap tájékoztatást a felhasználó, ellenkező esetben a bejelentkezési kérés elutasításra kerül.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/login.png?raw=true)

## Felhasználói adatok módosítása

A felhasználói adatok módosítását kezdeményező kérés a felhasználói adatkezelőhöz érkezik be. Először itt megtörténik a szerepek ellenőrzése, vagyis, hogy a felhasználó milyen szereppel rendelkezik. Amennyiben nem rendelkezik _adminisztrátori_ joggal, a kérése elutasításra kerül. Ellenkező esetben megtörténik az adatok módosítása és ennek a sikerességétől függően, a felhasználó a megfelelő választ (illetve hibát) kapja.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/edit-user-data.png?raw=true)

## Felhasználó törlése

A felhasználó törlésének folyamatát elindító kérés a felhasználói adatkezelőhöz érkezik be. Felhasználót csak _adminisztrátori_ szereppel rendelkező felhasználó törölhet, ezért először ellenőrzésre kerül az adott felhasználó szerepe. Ha ez nem megfelelő a kérés elutasításra kerül, ha pedig megfelelő, akkor végrehajtódik és az eredményéről tájékoztatást kap a kérést indító felhasználó.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/delete-user.png?raw=true)

## CAFF fájl keresése

CAFF fájl keresésével kapcsolatos kérés a fájlkezelőhöz érkezik be. Fájlt keresni bármilyen szerepkörrel rendelkező felhasználó kereshet, így nem szükséges a szerepeket ellenőrzini, csupán a képekhez szükséges adatokat és előnézeteket megszerezni, majd azt visszaadni a felhasználónak.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/search_CAFF.png?raw=true)

## CAFF fájl feltöltése

CAFF fájl feltöltésénél a beérkező kérést a fájlkezelő kezdi el feldolgozni. Szerepkör ellenőrzés nem történik, azonban a fájlkezelőnek a fájl adatainak megfelelő eltárolása érdekében a felhasználóval kapcsolatban szüksége van további adatokra (pl. megfelelő egyedi azonosító, ami a kérésben nem érkezik, mert a felhasználó azonosítása más adattal történik). A felhasználóról az adatokat a felhasználói adatkezelőtől tudja megszerezni a fájlkezelő. Ezek után a műveletet elvégzi és az eredményről tájékoztatja a felhasználót.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/upload_CAFF.png?raw=true)

## CAFF fájl leltöltése

A CAFF fájl letöltésével kapcsolatos kéréseket a fájlkezelő szolgálja ki. Mivel bármely fájlt letöltheti bármely felhasználó, így nincs szükség hozzáférés ellenőrzésre, csupán a kérés alapján elvégezni a műveletet és az eredményt (vagy a fellépő hibát) eljuttatni a felhasználónak.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/download_CAFF.png?raw=true)

## CAFF fájlhoz megjegyzés írása

A megjegyzés írásához szükséges kérést a fájlkezelő szolgálja ki. A megjegyzéshez szüksége van még egyéb adatokra a felhasználóról (pl. megfelelő egyedi azonosító, ami a kérésben nem érkezik, mert a felhasználó azonosítása más adattal történik). A felhasználóról az adatokat a felhasználói adatkezelőtől tudja megszerezni, majd ezután elvégzi a megfelelő műveletet és az eredményről tájékoztatja a felhasználót.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/comment_on_CAFF.png?raw=true)

***
# Tesztelési terv
A szoftver biztonsági tesztelése során az alábbi eszközök kerülnek felhasználásra.

* **Code review** - Egymás kódjának kijelölt személy általi áttekintése, elfogadása (statikus kódanalízis). Új feature (ami külön feature branch-en lett lefejlesztve) pull request-jénél a merge végrehajtása előtti lépés lesz a code review.
* **SonarQube** - Kód analízis, kódolási konvenciók betartása (statikus kódanalízis). Mind a backend (C++, Java), mind a frontend (Ruby) statikus analízisére szeretnénk használni.
* **Unit test** - Az egyszerűen tesztelhető komponensekhez fognak unit testek készülni (dinamikus tesztelés).
* **AFL** - Véletlenszerű input-okkal történő tesztelés, vagyis ez egy fuzzing tool (dinamikus tesztelés). A fájlkezelő CAFF fájlok parse-olására használt (natív) komponens tesztelésére lesz alkalmazva.
* **Valgrind** - Memória analízis (dinamikus tesztelés). A fájlkezelő CAFF fájlok parse-olására használt (natív) komponens tesztelésére lesz alkalmazva.