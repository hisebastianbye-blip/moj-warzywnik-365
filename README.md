# Mój Warzywnik 365 — PWA

## Co zawiera
- responsywny interfejs mobilny
- kalendarz siewów dla Polski (orientacyjny)
- dodawanie i edycja grządek
- lista prac z oznaczaniem wykonania
- ściąga dobrego i niekorzystnego sąsiedztwa
- trwały zapis danych w localStorage na urządzeniu
- manifest PWA, ikony oraz service worker do pracy offline

## Uruchomienie lokalne
Otwórz `index.html` w przeglądarce, aby przetestować podstawowe funkcje. Instalacja PWA i service worker wymagają jednak HTTPS lub localhost.

## Publikacja i instalacja na iPhonie (bezpłatna opcja: GitHub Pages)
1. Zaloguj się lub utwórz konto na https://github.com
2. Utwórz nowe publiczne repozytorium, np. `moj-warzywnik-365`.
3. Wgraj wszystkie pliki i foldery z tego pakietu (index.html, manifest.webmanifest, sw.js, icons).
4. W repozytorium otwórz Settings → Pages.
5. W sekcji Build and deployment wybierz Deploy from a branch, branch `main`, folder `/ (root)`, a następnie Save.
6. Po publikacji otwórz wskazany adres `https://TWOJ_LOGIN.github.io/moj-warzywnik-365/` w Safari na iPhonie.
7. Stuknij Udostępnij → Dodaj do ekranu początkowego → Dodaj.

## Ważne
- Dane grządek i zadań są przechowywane lokalnie w przeglądarce na danym urządzeniu. Wyczyść dane Safari = możesz utracić dane. Nie ma jeszcze synchronizacji między urządzeniami ani kont użytkowników.
- Kalendarz jest orientacyjny; dostosuj terminy do mikroklimatu, pogody i odmian.
- Po zmianie plików zwiększ wartość CACHE w `sw.js` (np. `mw365-v2`), aby wymusić odświeżenie cache.


## Aktualizacja: interaktywny plan grządek
- W edycji grządki ustaw szerokość i długość w cm (siatka ma pola 40 × 40 cm).
- Wybierz ikonę rośliny, a następnie dotykaj pól, aby rozmieścić rośliny.
- „Gumka” usuwa oznaczenie z wybranego pola.
- Rozstawa pokazuje orientacyjną liczbę roślin możliwych do rozmieszczenia na całej powierzchni.
- Zapisane plany trafiają do tego samego lokalnego zapisu co pozostałe dane.
