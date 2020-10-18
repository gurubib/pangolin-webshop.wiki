# Tesztelési terv
A szoftver biztonsági tesztelése során az alábbi eszközök kerülnek felhasználásra.

* **Code review** - Egymás kódjának kijelölt személy általi áttekintése, elfogadása (statikus kódanalízis). Új feature (ami külön feature branch-en lett lefejlesztve) pull request-jénél a merge végrehajtása előtti lépés lesz a code review.
* **SonarQube** - Kód analízis, kódolási konvenciók betartása (statikus kódanalízis). Mind a backend (C++, Java), mind a frontend (Ruby) statikus analízisére szeretnénk használni.
* **Unit test** - Az egyszerűen tesztelhető komponensekhez fognak unit testek készülni (dinamikus tesztelés).
* **AFL** - Véletlenszerű input-okkal történő tesztelés, vagyis ez egy fuzzing tool (dinamikus tesztelés). A fájlkezelő CAFF fájlok parse-olására használt (natív) komponens tesztelésére lesz alkalmazva.
* **Valgrind** - Memória analízis (dinamikus tesztelés). A fájlkezelő CAFF fájlok parse-olására használt (natív) komponens tesztelésére lesz alkalmazva.