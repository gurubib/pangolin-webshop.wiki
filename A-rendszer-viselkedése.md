Ez a szekció hivatott ismertetni a rendszer funkcionalitásához tartozó viselkedéseket. Természetesen a felhasználótól származó inputok validálása és azok körültekintő használata kiemelt figyelmet kap, ugyanakkor ennek a konkrét (részletes) ismertetése nem célja a szekvenciadiagramoknak.

# Szekvencia diagramok
## Regisztráció

A regisztráció folyamatát egy felhasználó tudja kezdeményezni egy regisztrációs kéréssel. A kérés beérkezik a felhaszhnálói adatkezelőhöz. Itt nem történik szerep ellenőrzés, hiszen új felhasználóról van szó, és regisztrálni bárki regisztrálhat. A felhasználói adatkezelő az új felhasználó regisztrációját végrehatja, és ennek a kimenetelétől függően vagy hibával, vagy a siker nyugtázásával tér vissza a felhasználóhoz.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/registration.png?raw=true)

## Bejelentkezés
...

## Felhasználói adatok módosítása

A felhasználói adatok módosítását kezdeményező kérés a felhasználói adatkezelőhöz érkezik be. Először itt megtörténik a szerepek ellenőrzése, vagyis, hogy a felhasználó milyen szereppel rendelkezik. Amennyiben nem rendelkezik _adminisztrátor_-i joggal, a kérése elutasításra kerül. Ellenkező esetben megtörténik az adatok módosítása és ennek a sikerességétől függően, a felhasználó a megfelelő választ (illetve hibát) kapja.

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/edit-user-data.png?raw=true)

## Felhasználó törlése

![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/delete-user.png?raw=true)

## CAFF fájl keresése
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/search_CAFF.png?raw=true)
## CAFF fájl feltöltése
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/upload_CAFF.png?raw=true)
## CAFF fájl leltöltése
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/download_CAFF.png?raw=true)
## CAFF fájlhoz megjegyzés írása
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/seq/comment_on_CAFF.png?raw=true)