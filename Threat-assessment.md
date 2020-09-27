A **threat assessment** folyamatát két nagy részre bontva végezzük el. Az első maguknak az _asset_-eknek az azonosítása, majd ezután dolgozzuk ki a támadó modellt és állapítjuk meg az asset-ekre leselkedő különböző _threat_-eket.

## _Asset-ek_ azonosítása

A _use-case_-eknek megfelelően az alkalmazás összes felhasználója ugyanabban a szerepkörben jelenik meg, nincsenek kitüntetett szerepek. Erre a központi szerepre a továbbiakban **felhasználóként** hivatkozunk.

Három fajta _asset_-et különböztetünk meg:

* Fizikai
* Emberi
* Logikai

Ezalapján a felbontás alapján elkezdhetjük meghatározni a rendszer különböző részeit, méghozzá a _use-case_-ekből kiindulva.

A fizikai _asset_-ek csoportjába tartoznak a hardver eszközök, mind például a szerver gép, amin a szoftverek futni fognak, valamint a hálózati eszközök, amik biztosítják a távoli elérését a rendszernek.

A fent említettek alapján egyféle emberi _asset_-et állapíthatunk meg, a **felhasználót**.

A logikai _asset_-ek meghatározásához az adatfolyam végiggondolása a célszerű, hiszen ennek segítségével tudjuk meghatározni az egyes funkciókat megvalósító komponenseket. A felhasználó a rendszert egy böngészőben futó kliens segítségével érheti el. Annak érdekében, hogy a felhasználók biztonságosan használhassák az alkalmazást, minden funkció bejelentkezéshez kötött. Ebből kifolyólag mindenképp szükség van egy az authentikációt végző komponensre. Ezt a komponenst támogatnia kell egy olyan alrendszernek, ami kezeli a felhasználói adatokat együttműködve egy adatbázissal, ahol az adatok tárolása történik. A regisztrációt is ez a komponens végzi.

Az alkalmazás központi funkcionalitása a _CAFF_ fájlok kereskedése. Ehhez a felhasználóknak tudniuk kell feltölteni illetve letölteni ilyen fájlokat, valamint a rendszernek ezeket el kell tárolnia. Ezt egy fájlkezelő komponens fogja megvalósítani, aminek együtt kell működnie egy fájlrendszerrel a fájlok permanens tárolásához.

A felhasználók az egyes termékeknél, vagyis _CAFF_ fájloknál megtekinthetnek egy előnézetet a böngészőben. Ezt egy külön előnézet generáló komponens fogja elkészíteni, ami ezáltal szintén hozzáfér a fájlrendszerhez, ahol a fájlok találhatóak.

A webáruház lényegi funkcionalitását, vagyis a fájlok keresését, vásárlását és a kommentek írását az áruház komponens fogja szolgáltatni, ami együttműködik egy a fájlok adatait (és a hozzájuk tartozó kommenteket) tároló adatbázissal.

// Ezt nem tudjuk még, hogy mennyire kell részletezni, de írok ide is

Az utolsó komponens a pénzügyekért lesz felelős, hiszen a felhasználóknak rendelkezniük kell egyenleggel, annak érdekében, hogy vásárolni tudjanak és ezt az egyenlegüket ellenőrizni, valamint feltölteni kell hogy tudják, ehhez egy újabb adatbázissal támogatott komponensre van szükség.

[adatfolyam ábra helye]

## Támadó modell kidolgozása

A modell kidolgozásához a fent említett _asset_-ekből célszerű kiindulni, vagyis azok gyengeségeiből. A _STRIDE_ keretrendszer segítségével rendszerezhetjük a veszélyforrásokat.

Az egyes veszélyforrások mellé, ún. _abuse-case_-eket sorolunk fel, amelyek támadási szcenáriók.

* **Megszemélyesítés** - A támadó megpróbálhat egy valódi felhasználó nevében eljárni és különböző műveleteket végezni, például a felhasználó kárára CAFF fájlokat vásárolni, amit utána a támadó tölt le. Ekkor a támadó lehet külső szereplő is, de akár egy másik felhasználó is. Előfordulat továbbá olyan is, hogy más felhasználó nevében tölt fel fájlokat, és árusítja azokat. Valamint megszemélyesítés lehet más nevében való komment hagyása is.
* **Hamisítás** - 
* **Tevékenység letagadása** - Egy adott vásárlást a támadó megpróbálhat letagadni, így esetleg a fizetési kötelezettség alól kibújni.
* **Információ szivárgás** - Érintheti a belső folyamatokat, a tárolt adatokat és adatfolyamokat.
* **Szolgáltatás-megtagadás** - A támadók megpróbálhatják a webszervert rengeteg kéréssel rövid időn belül bombázni, így elérhetetlenné téve azt. Rosszabb esetben a szerver túrtelhelése annak leállásához is vezethet.
* **Jogosultsági szint emelése** - Esetünkben csupán egy darab jogosultsági szint létezik, így új, emelt szintre nem lehet lépni