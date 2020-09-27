A funkcionális követelményeknél láttuk, hogy az egyetlen szereplő aki interakcióba lép a webshoppal, az a felhasználó. Mivel a webshoppal összeköthető interakcióikat nem tudjuk kontrollálni, ezért biztonsági követelményekre lesz szükségünk. A felhasználókról személyes adatokat fogunk tárolni. Ezen felül össze kell tudnunk őket kötni az általuk le- illetve feltöltött CAFF fájlokhoz.

A következő **CIA és AAA** követelményeket határoztuk meg:
* **Bizalmasság**
    * A felhasználók személyes adataihoz csak az adott felhasználók maguk férhetnek hozzá.
    * A felhasználók által megvásárolt CAFF fájlokhoz csak önmaguk férhetnek hozzá.
* **Integritás**
    * A felhasználók személyes adatait csak önmaguk módosíthatják.
    * A felhasználók csak saját maguknak tudnak CAFF fájlokat vásárolni.
* **Elérhetőség**
    * A webshopot bármikor el kell tudni érni.
    * A CAFF fájlok letöltése csak vásárlás után történhet.
* **Autentikáció**
    * A webshopot csak bejelentkezés után használhatják a felhasználók.
    * Felhasználót bárki regisztrálhat.
* **Autorizáció**
    * Kommenteket bejelentkezett felhasználó írhat.
    * CAFF fájlt fel/letölteni csak bejelentkezett felhasználó tud.
* **Auditálás**
    * A felhasználók tevékenységét naplózni kell.