# Kieszonkowe systemy

Responsywna PWA z makietami wyglądu iOS 6, iOS 10, iOS 12, Androida 4.4, Androida 8 i Androida 12. Nie emuluje ani nie instaluje tych systemów — Motorola nadal działa na swoim Androidzie.

Po włączeniu GitHub Pages: https://palmykoc8-collab.github.io/kieszonkowe-systemy/

## Uruchomienie na Moto g62 5G

1. Umieść zawartość tego folderu na hostingu obsługującym HTTPS (np. GitHub Pages).
2. Na Motoroli otwórz adres projektu w Chrome.
3. W menu Chrome wybierz **Zainstaluj aplikację** lub **Dodaj do ekranu głównego**.
4. Uruchom ikonę „Systemy” i przełączaj makiety przyciskiem **Zmień system**.

**Działające funkcje:** Internet otwiera wpisany adres lub wyszukiwanie w Chrome, YouTube otwiera serwis, a Pogoda pobiera bieżące dane przez Open-Meteo (po lokalizacji lub nazwie miasta). Zdjęcia pokazują cztery lokalne przykładowe ilustracje. Ustawienia pozwalają zmienić wygląd, ustawić blokadę PIN-em lub wzorem oraz obsłużyć ekranowe przyciski głośności i zasilania.

Blokada i wyłączanie dotyczą **tylko symulatora**. PIN/wzór nie zabezpiecza telefonu ani innych aplikacji. Pogoda i Internet wymagają połączenia z siecią; lokalizacja wymaga zgody użytkownika oraz HTTPS. Nie ma funkcji połączeń telefonicznych.

Do sprawdzenia lokalnie: `python3 -m http.server 8000`. Instalacja PWA i tryb offline wymagają HTTPS albo adresu localhost. APK nie jest częścią tego folderu; do jego zbudowania potrzebne są Android SDK i Gradle.
