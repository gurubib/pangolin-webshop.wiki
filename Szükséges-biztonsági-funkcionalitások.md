A biztonsági funkcionalitások meghatározásában döntő szerepet játszanak a biztonsági követelmények és az identifikált abuse case-ek.

A webshop szolgáltatásainak a használatához első körben **authentikációra** van szükségünk. Erre több lehetőség is létezik, de mivel a webshop webes felületen elérhető rendszer lesz ezért a jelszó alapú authentikáció a legnyilvánvalóbb választás.

Mivel két szerepkörünk van (a sima felhasználó, és a több jogosultsággal rendelkező "testvére", az adminisztrátor), ezért érdemes az egyes elvégezhető műveleteket szerepkörhöz kötni. Tehát szerep alapú **autorizációs** mechanizmust kell megvalósítanunk.

A felhasználók személyes adatait (pl hogy milyen CAFF/CIFF fájlokat töltöttek már le) és a jelszavukat védenünk kell a kiszivárgás ellen. Pont ezért a szenzitív adatokat **titkosítani** kell tárolásnál és átvitelnél egyaránt. Tehát a CAFF/CIFF fájlok titkosítása szükséges a fájlrendszeren. A jelszavak **hashelve és sózva** vannak tárolva. Továbbá **jelszó policy**-t alkalmazunk: (1) a jelszó alfanumerikus és a következő speciális karakterekből állhat: !.?@ (2) a jelszó minimum 8 karakter hosszú.

Továbbá a kommentek illetve a feltöltött fájlok is egy potenciális veszélyforrást jelentenek. SQL injection elkerülése érdekében (ahol lehetséges) **felparaméterezett SQL lekérdezéseket** (Prepared statements) használjunk, különben **validáljuk** az inputot illetve **escape-eljük** a támadáshoz használható speciális karaktereket. Buffer overflow típusú támadásokat (CAFF/CIFF fájlok feltöltésénél) szintén validálással szeretnénk megakadályozni.

