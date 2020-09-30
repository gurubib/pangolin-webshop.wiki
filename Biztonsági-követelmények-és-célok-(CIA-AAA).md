A funkcionális követelményeknél láttuk, hogy a webshoppal interakcióba lépő szereplők lehetnek felhasználók, vagy adminisztrátorok. Mivel a webshoppal összeköthető interakcióikat nem tudjuk kontrollálni, ezért biztonsági követelményekre lesz szükségünk. A felhasználókról személyes adatokat fogunk tárolni. Ezen felül össze kell tudnunk őket kötni az általuk le- illetve feltöltött CAFF fájlokkal.

A következő **CIA és AAA** követelményeket határoztuk meg:
* **Bizalmasság**
    * A felhasználók személyes adataihoz csak az adott felhasználók maguk, illetve az adminisztrátorok férhetnek hozzá.
    * A felhasználók által feltöltött CAFF fájlokhoz az összes felhasználó hozzáférhet.
* **Integritás**
    * A felhasználók személyes adatait csak önmaguk, illetve az adminisztrátorok módosíthatják.
    * Felhasználói fiókot törölni csak az adminisztrátorok tudnak.
* **Elérhetőség**
    * A webshopot bármikor el kell tudni érni.
* **Autentikáció**
    * A webshopot csak bejelentkezés után használhatják a felhasználók.
    * Felhasználót bárki regisztrálhat.
* **Autorizáció**
    * Kommenteket bejelentkezett felhasználó írhat.
    * CAFF fájlt fel/letölteni, illetve keresni csak bejelentkezett felhasználó tud.
    * A felhasználói fiók törlése szerepkörhöz kötött tevékenység.
* **Auditálás**
    * A felhasználók, illetve adminisztrátorok tevékenységét naplózni kell.