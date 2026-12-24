<div align="center">

<img src="images/wifi_icon_rounded.png" width="96" alt="">

# Network88 website

**Strona internetowa Network88, aplikacji na Androida, która sprawdza szybkość twojego internetu.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/Network88-HTML/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Network88-HTML/actions/workflows/ci.yml)
![HTML, CSS, JavaScript](https://img.shields.io/badge/HTML_·_CSS_·_JavaScript-no_build_step-E34F26?logo=html5&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/Network88-HTML)](LICENSE)

[**Aplikacja Network88**](https://github.com/pi0trdotsys/Network88-Android) · [Zgłoś problem](https://github.com/pi0trdotsys/Network88-HTML/issues)

</div>

Pięć prostych stron, które pokazują, co potrafi [Network88](https://github.com/pi0trdotsys/Network88-Android), jakie wersje wyszły
i jak się skontaktować. Są napisane ręcznie w HTML, CSS i JavaScripcie, bez frameworka i bez budowania, więc można je otworzyć prosto
z folderu. Strona jest po angielsku.

## Zrzuty ekranu

| Strona główna | Funkcje | Wydania |
|:---:|:---:|:---:|
| <img src="docs/screenshots/index.png" width="270" alt="Strona główna z ikoną Network88, zegarem u góry i menu"> | <img src="docs/screenshots/features.png" width="270" alt="Strona funkcji z paskiem menu i listą tego, co mierzy aplikacja"> | <img src="docs/screenshots/releases.png" width="270" alt="Strona wydań z tabelą wersji, dat i zmian"> |

## Funkcje

- **Pięć stron**: strona główna, funkcje aplikacji, jej wydania, informacje o projekcie i kontakt.
- **Zegar**: strona główna pokazuje bieżącą godzinę i datę i odświeża je co sekundę.
- **Ruchoma ikona**: znak Wi-Fi na stronie głównej zmienia się w pętli, jak sygnał, który pojawia się i znika.
- **Film o aplikacji**: na stronie funkcji jest krótka zapowiedź z YouTube.
- **Nic do budowania**: każda strona to zwykły plik, który otworzy każda przeglądarka.

## Jak zacząć

### Instalacja

```bash
git clone https://github.com/pi0trdotsys/Network88-HTML.git
```

Otwórz `index.html` w przeglądarce. To wszystko.

## Prywatność

Strona nie ma analityki i nie zapisuje własnych ciasteczek. Czcionki pobiera z Google Fonts, a na stronie funkcji jest film z YouTube,
więc przeglądarka łączy się z oboma serwisami.

## Technologie

- **Strony**: HTML, CSS i zwykły JavaScript
- **Czcionki**: Roboto Mono, VT323 i Material Symbols z Google Fonts

## Dla deweloperów

- `index.html`, `features.html`, `releases.html`, `about-us.html`, `contact.html`: strony
- `css/network88.css`: wygląd wszystkich stron
- `js/Date.js`, `js/SwapIcon.js`: zegar i ruchoma ikona
- `images/`: ikony aplikacji oraz logo GitHuba i sklepów z aplikacjami

CI sprawdza, czy linki między plikami działają i czy skrypty nie mają błędów składni.

## Status projektu

Strona jest stabilna, a zmiany zdarzają się rzadko. Znane ograniczenia:

- Strona wydań kończy się na wersji 0.2.1. Nowsze są w [repozytorium aplikacji](https://github.com/pi0trdotsys/Network88-Android/releases).
- Formularz na stronie kontaktu nie wysyła wiadomości. Użyj adresu e-mail podanego nad nim.
- Dawny adres strony, `network88.000.pe`, już jej nie pokazuje.

## Licencja

MIT, zobacz [LICENSE](LICENSE).
