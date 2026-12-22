# 🐍 Uroboros

Przeglądarkowa gra zręcznościowa o wężu, który utrzymuje się przy życiu, zjadając własny ogon. Napisana w czystym JavaScripcie, bez zależności i etapu budowania.

https://nonahex-4.github.io/uroboros/

<img width="1470" height="816" alt="image" src="https://github.com/user-attachments/assets/1deb2033-e364-4221-86ae-9cdb91d2c838" />

*ἓν τὸ πᾶν (jedno jest wszystkim)*

## Mechanika

- Energia stale spada, a jedynym jej źródłem jest odgryzanie własnego ogona, który z czasem odrasta.
- Odgryzione fragmenty kamienieją i stają się przeszkodami.
- Po zjedzeniu wymaganej ilości ogona zamknięcie koła i chwycenie czubka przenosi na kolejny poziom.
- Kolejne poziomy wprowadzają nowe zagrożenia, a co piąty strażnika.

Dostępne są poziomy trudności, wyzwanie dnia, trening, premie, statystyki i odblokowywane skórki.

## Sterowanie

| Akcja | Klawisze |
|---|---|
| Skręt | `←` `→` / `A` `D` |
| Ciaśniejszy skręt | `↓` / `S` |
| Pauza | `P` / `Esc` |
| Dźwięk | `M` |

Obsługiwane są także mysz, ekran dotykowy i pad.

## Technologia

- Canvas 2D (grafika generowana w kodzie)
- Web Audio API (dźwięk syntezowany, bez plików audio)
- `localStorage` (zapis postępów)
- całość w jednym pliku `index.html`

## Uruchomienie lokalne

Pobierz repozytorium i otwórz `index.html` w przeglądarce.

## Licencja

Copyright © 2026 Nonahex. Wszelkie prawa zastrzeżone. Zobacz [LICENSE](LICENSE).
