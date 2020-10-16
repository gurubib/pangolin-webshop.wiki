A rendszer több komponensből áll, melyeket a fenti ábra szemléltet. A rendszer összesen 8 interfészt nyújt a felhasználók számára:
* **Regisztráció**: A felhasználók ezen az interfészen keresztül tudnak regisztrálni a rendszerbe.
* **Bejelentkezés**: A felhasználók ezen az interfészen keresztül tudnak belépni a rendszerbe.
* **Felhasználó törlése**: A adminisztrátorok ezen az interfészen keresztül tudnak egy felhasználót törölni a rendszerből.
* **Felhasználó adatainak módosítása**: A adminisztrátorok ezen az interfészen keresztül tudják egy felhasználó adatait módosítani.
* **CAFF fájl letöltése**: A felhasználók ezen az interfészen keresztül tudnak letölteni egy CAFF fájlt.
* **CAFF fájl feltöltése**: A felhasználók ezen az interfészen keresztül tudnak feltölteni egy CAFF fájlt.
* **CAFF fájl keresése**: A felhasználók ezen az interfészen keresztül tudnak keresni egy CAFF fájlt.
* **CAFF fájlhoz megjegyzés írása**: A felhasználók ezen az interfészen keresztül tudnak megjegyzést fűzni egy CAFF fájlhoz.

A felhasználói és személyes adatokat a felhasználói adatbázisban tároljuk. Az adatok kezeléséhez egy különálló logikai komponenst fogunk megvalósítani. A fájlok tárolása és kezelése ugyanilyen séma szerint lesz implementálva. Mivel a **CAFF fájl feltöltése** és **CAFF fáljhoz megjegyzése írása** interfészek megvalósításához szükség van a felhasználók azonosítójára, ennek átadására külön interfészt hozunk létre a két logikai komponens között. Mindkét logikai komponens (**Felhasználói adatkezelő**, **Áruház**) naplózza az elvégzett tevékenységeket.

A rendszer komponens diagramján az UMLsec segítségével jelenítettünk meg biztonsági követelményeket. A rendszer szempontjából kritikus fontosságú erőforrások az adatbázisok és a napló, ezért ezeket **<< critical >>** sztereotípiával láttunk el. A **Felhasználói adatbázis** és a **Termék adatbázis** esetében tagged value-kal jeleztük a kritikus fontosságú aspektusokat. Az adatbázisokat és naplókat felhasználó komponensek dependenciákon keresztül mutatják függésüket az erőforrásoktól. A dependenciákon szintén sztereotípiákkal jelezzük a felhasználás során biztosítandó biztonsági követelményeket. A felhasználók számára elérhető interfészeken tagged value-k mutatják, hogy az azt megvalósító komponenseknek a rendszer milyen aspektusait kell megvédeniük.

### Komponens diagram
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/components.png?raw=true)

### Komponens diagram UMLsec kiterjesztéssel
![](https://github.com/gurubib/pangolin-webshop/blob/master/img/components_umlsec.png?raw=true)
