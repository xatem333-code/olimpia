# Olimpia — Pan Miast

**Wersja projektu:** v1.3.2  
**Opis:** Olimpia — Pan Miast: fusion Zeus: Master of Olympus × Ikariam

Jednoplikowa gra strategiczno-ekonomiczna po polsku. Rozwijaj miasta, buduj drogi i infrastrukturę, dbaj o mieszkańców, odkrywaj mapę, handluj zasobami i łącz osady transportem.

## Uruchomienie

Otwórz `index.html` w nowoczesnej przeglądarce. Gra nie wymaga serwera ani zewnętrznych bibliotek, grafik czy innych plików gry — HTML, CSS i JavaScript są zawarte w jednym dokumencie.

## Co znajdziesz w grze

- Izometryczny świat z odkrywaniem terenu, osadami botów i możliwością założenia do trzech miast.
- Budowę dróg, domów, ratuszy, magazynów, usług, portów, budynków produkcyjnych i rynku.
- Produkcję oraz handel zasobami, podatki, rozwój i degradację domów, cele i transport między miastami.
- Przyspieszenie czasu gry, zapis lokalny i postęp podczas nieobecności.

## Sterowanie i zapis

Dotknij lub kliknij pole, aby je wybrać. Przesuwaj widok przeciągnięciem, a na ekranie dotykowym przybliżaj i oddalaj mapę gestem szczypania. Przyciski na dole otwierają budowę, rynek, transport, podatki i cele.

Postęp zapisuje się automatycznie w pamięci przeglądarki (`localStorage`) na tym urządzeniu i w tym profilu. W menu można też wyeksportować lub zaimportować zapis. Usunięcie danych witryny albo zmiana przeglądarki może usunąć lub odłączyć lokalny zapis.

## Informacja o przekazanym źródle

`index.html` zawiera kod przekazany do tego repozytorium z poprawką błędu składni. W środku kodu `S.v=3` jest identyfikatorem formatu zapisu; nie jest to osobna etykieta wydania aplikacji.

Błąd składni JavaScript w funkcji `rock()` został poprawiony w commicie `8a5ae96367625f0bb4c6820ecfce073fe41adefb`: wyrażenie `x+s.1` zastąpiono przez `x+s*.1`. Sprawdzono wyłącznie składnię JavaScript; pełna gra nie została przetestowana.
