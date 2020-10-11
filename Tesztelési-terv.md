# Tesztelési terv
A szoftver biztonsági tesztelése során az alábbi eszközök kerülnek felhasználásra.

* **Code review** - egymás kódjának kijelölt személy általi áttekintése, elfogadása (statikus kódanalízis)
* **SonarQube** - kód analízis, kódolási konvenciók betartása (statikus kódanalízis)
* **AFL** - véletlenszerű input-okkal történő tesztelés, vagyis ez egy fuzzing tool (dinamikus tesztelés)
* **Valgrind** - memória analízis (dinamikus tesztelés)