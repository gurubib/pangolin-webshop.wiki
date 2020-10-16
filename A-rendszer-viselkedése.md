Ez a szekció hivatott ismertetni a rendszer funkcionalitásához tartozó viselkedéseket. Természetesen a felhasználótól származó inputok validálása és azok körültekintő használata kiemelt figyelmet kap, ugyanakkor ennek a konkrét (részletes) ismertetése nem célja a szekvenciadiagramoknak.

# Szekvencia diagramok
## Regisztráció

A regisztráció folyamatát egy felhasználó tudja kezdeményezni egy regisztrációs kéréssel. A kérés beérkezik a felhaszhnálói adatkezelőhöz. Itt nem történik szerep ellenőrzés, hiszen új felhasználóról van szó, és regisztrálni bárki regisztrálhat. A felhasználói adatkezelő az új felhasználó regisztrációját végrehatja, és ennek a kimenetelétől függően vagy hibával, vagy a siker nyugtázásával tér vissza a felhasználóhoz.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/registration.png?raw=true)

## Bejelentkezés - TODO ábráról hiányoznak a paraméterek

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