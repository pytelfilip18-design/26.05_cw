# Weather App - Prosta Aplikacja Pogodowa 🌦️

Prosta i nowoczesna aplikacja webowa do sprawdzania aktualnej pogody w wybranym mieście na świecie. Projekt wykorzystuje darmowe API od OpenWeatherMap.

## ✨ Funkcje
* Pobieranie danych pogodowych w czasie rzeczywistym.
* Informacje o temperaturze aktualnej, odczuwalnej, minimalnej oraz maksymalnej.
* Krótki opis słowny pogody w języku polskim.
* Obsługa błędów (komunikat w przypadku wpisania błędnej nazwy miasta).
* Nowoczesny wygląd z animowanym, obracającym się tłem gradientowym (CSS `@property`).

## 🛠️ Technologia
* **HTML5** – struktura dokumentu.
* **CSS3** – zaawansowane stylowanie, Flexbox oraz animacje zmiennych CSS (`@property`).
* **JavaScript (ES6+)** – asynchroniczne pobieranie danych (Fetch API, `async/await`), manipulacja drzewem DOM.
* **OpenWeatherMap API** – źródło danych pogodowych.

## 🚀 Jak uruchomić projekt

1. **Sklonuj repozytorium** lub pobierz plik kodem źródłowym na swój komputer.
2. **Uzyskaj klucz API**:
   * Zarejestruj się za darmo na stronie [OpenWeatherMap](https://openweathermap.org/).
   * Wygeneruj swój własny klucz API (API Key).
3. **Konfiguracja kodu**:
   * Otwórz plik z kodem w dowolnym edytorze (np. VS Code).
   * Znajdź w sekcji `<script>` linijkę:
     ```javascript
     const API_KEY = "TUTAJ_WPISZ_SÓJ_KLUCZ_API";
     ```
   * Wklej swój klucz w miejsce tekstu `TUTAJ_WPISZ_SÓJ_KLUCZ_API`.
4. **Uruchomienie**:
   * Otwórz plik `index.html` bezpośrednio w dowolnej przeglądarce internetowej.
