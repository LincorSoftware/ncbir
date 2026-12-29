# DATASET – Zanonimizowane dane badawcze z przejazdów referencyjnych

> **Status licencyjny:** Wszystkie pliki danych w katalogu `dataset/` są udostępniane wyłącznie na licencji **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**. Pełne warunki korzystania z danych oraz bezwzględne wyłączenie wykorzystania komercyjnego znajdują się w pliku [`../DATA_LICENSE`](../DATA_LICENSE).

---

## 1. Opis ogólny zbioru danych

Zbiór zawiera wyselekcjonowane i oczyszczone dane telemetryczne zarejestrowane w ramach projektu badawczo-rozwojowego nr `POIR.01.01.01-00-0057/21-00` (*Lincor Software Sp. z o.o. sp. k.*). Dane pochodzą z kontrolowanych przejazdów referencyjnych realizowanych na autodromie oraz w warunkach drogowych przez kierowców testowych w zróżnicowanych typach pojazdów, skorelowanych z oceną ekspertów bezpieczeństwa ruchu drogowego i techniki jazdy.

* **Zakres źródłowy:** Wyodrębniona próbka badawcza z przejazdów referencyjnych (bez danych komercyjnych klientów flotowych Lincor).
* **Format plików:** `CSV` (pliki główne: kodowanie `UTF-8`, separator `,`, separator dziesiętny `.`; wersje przetworzone `__STAGE_3`: separator `;`, przecinek dziesiętny, kodowanie cp1250), spakowane do archiwum `ncbir_dane.tar.gz` podzielonego na 235 części po 100 MB (łącznie 24,6 GB; po rozpakowaniu ok. 101 GB). Spis plików: `manifest.csv` (UTF-8, separator `;`).
* **Liczba rekordów / okien czasowych / przejazdów:** `1995 plików przejazdów (ok. 567 h zapisu), w tym 1418 przejazdów głównych (ok. 414 h, 66,5 GB); 144 pliki ocen eksperta. Ocenę ogólną eksperta ma 140 przejazdów głównych. Okres: 02.2022 – 12.2023`.
* **Częstotliwość próbkowania źródłowego:** ok. 92 Hz (jeden wiersz co ok. 10,8 ms), bez agregacji w plikach głównych.
* **Suma kontrolna SHA-256:** sumy wszystkich 235 części archiwum są w 'SHA256SUMS.txt' (SHA-256 tego pliku: `93be1c2b2b6801fc946bdef634199b8a2dd6df0af31c14a84bd46d2ee02559a9`); sumy poszczególnych plików CSV są w kolumnie `sha256` pliku `manifest.csv`.


---

## 2. Słownik zmiennych

Wartość `-1` (lub `-1.0`) oznacza brak danych. Kolumna „Wypełnienie” podaje odsetek wierszy z wartością w próbce 156 plików głównych; niższe wartości wynikają głównie z tego, że dany sygnał nie jest dostępny na magistrali CAN części pojazdów (wymienionych w uwagach).

Pliki główne mają kilka wariantów nagłówka (41–77 kolumn), zależnie od wersji oprogramowania rejestratora. Najczęstszy wariant ma 71 kolumn.

### 2.1. Pliki przejazdów – kolumny techniczne i znaczniki

| Kolumna | Typ | Jednostka / zakres | Opis | Wypełnienie |
| :--- | :--- | :--- | :--- | ---: |
| `row_timestamp` | int | ms od 1970-01-01 UTC | Znacznik czasu wiersza | 100% |
| `row_count` | int | 0, 1, 2, … | Numer wiersza w zapisie | 100% |
| `driver_id` | string | np. `01-0000198a82ff` | Identyfikator karty/klucza w rejestratorze; w praktyce stały dla auta i dnia, nie identyfikuje kierowcy | 89% |
| `buzzer` | int | 0/1 | Stan sygnalizatora dźwiękowego rejestratora | 100% |
| `tag_type`, `tag_id`, `tag_score` | float | `-1` = brak; ocena 1–5 w `tag_score` | Ocena kliknięta przez eksperta w trakcie jazdy (`tag_type ≥ 1`). Występuje w 57 plikach (09.2022 – 02.2023), zwykle raz na plik | <0,1% |
| `aruco_tag` | float | 0–996 | Numer znacznika ArUco odczytanego przez kamerę z tablicy ustawionej na trasie (oznaczenie odcinka/scenariusza) | 78% |

### 2.2. GPS

| Kolumna | Typ | Jednostka / zakres | Opis | Wypełnienie |
| :--- | :--- | :--- | :--- | ---: |
| `gps_timestamp` | int | ms UTC | Czas odczytu GPS po stronie rejestratora | 99% |
| `time_value` | float | s od 1970-01-01 UTC | Czas z odbiornika GPS | 99% |
| `gps_lat_value`, `gps_lat_dir_value` | float, char | NMEA `ddmm.mmmmm`, `N` | Szerokość geograficzna | 98% |
| `gps_lon_value`, `gps_lon_dir_value` | float, char | NMEA `dddmm.mmmmm`, `E` | Długość geograficzna | 98% |
| `gps_speed_over_value` | float | km/h | Prędkość wg GPS | 98% |
| `sats_value` | int | 0–12 | Liczba satelitów | 99% |
| `mode_fix_type` | int | 1 = brak, 2 = 2D, 3 = 3D | Typ ustalenia pozycji | 99% |
| `pdop_value`, `hdop_value`, `vdop_value` | float | 0,65–99,99 | Współczynniki dokładności pozycji | 99% |
| `elevation_value`, `azimuth_value` | float | ° | Wysokość/azymut (tylko nowsze pliki) | 93% |
| `true_track`, `magnetic_track` | float | ° | Kurs (kolumny puste) | 0% |

### 2.3. Czujnik inercyjny (IMU)

| Kolumna | Typ | Jednostka / zakres | Opis | Wypełnienie |
| :--- | :--- | :--- | :--- | ---: |
| `gyro_timestamp` | int | ms UTC | Czas odczytu IMU | 100% |
| `acceleration_xout_value`, `_yout_`, `_zout_` | float | jednostki surowe po kalibracji rejestratora (w KNIME: ×0,001 po odjęciu offsetu) | Przyspieszenie wzdłużne, boczne i pionowe | 100% |
| `acceleration_xout_value_raw`, `_yout_`, `_zout_` | float | jednostki surowe czujnika | Przyspieszenie przed kalibracją (nowsze pliki) | 100% |
| `gyroskop_xout_value`, `_yout_`, `_zout_` | float | 0,1 °/s ×(skala czujnika); w KNIME ×0,1 i konwersja na rad/s | Prędkości kątowe | 100% |
| `pitch`, `roll` | float | kąt, prawdopodobnie 0,1° (do potwierdzenia) | Pochylenie wzdłużne i boczne | 100% |
| `yaw` | float | −1800…1800, prawdopodobnie 0,1° | Odchylenie (tylko nowsze pliki) | 100% |


### 2.4. Magistrala CAN

| Kolumna | Typ | Jednostka / zakres           | Opis                                                                   | Wypełnienie |
| :--- | :--- |:-----------------------------|:-----------------------------------------------------------------------| ---: |
| `can_timestamp` | int | ms UTC                       | Czas odczytu CAN                                                       | 94% |
| `can_speed_value` | float | km/h (0–255)                 | Prędkość pojazdu                                                       | 94% |
| `rpm_value` | float | obr./min                     | Obroty silnika                                                         | 93% |
| `throttle_value` | float | % (0–100)                    | Położenie pedału przyspieszenia                                        | 93% |
| `engine_load` | float | jednostka zależna od pojazdu | Obciążenie silnika (wartości nie są znormalizowane do %)               | 93% |
| `brake` | int | 0/1                          | Pedał hamulca wciśnięty                                                | 93% |
| `brake_percent` | float | 0–256                        | Siła/ciśnienie hamowania (skala zależna od pojazdu)                    | 93% |
| `handbrake` | int | 0/1                          | Hamulec postojowy                                                      | 76% |
| `clutch` | float | 0–100                        | Sprzęgło                                                               | 70% |
| `steering` | float | −927…926; w KNIME ×0,007874  | Kąt skrętu kierownicy                                                  | 87% |
| `steering_bis` | float | 0–128; w KNIME ×0,00846      | Pomocniczy sygnał kierownicy                                           | 25% |
| `abs`, `esp`, `tc` | int | 0/1                          | Zadziałanie ABS / ESP / kontroli trakcji                               | 93% |
| `acc` | int | 0/1                          | Stan zapłonu                                                           | 93% |
| `cruise` | int | 0/1                          | Tempomat aktywny                                                       | 75% |
| `belts` | int | 0/1                          | Pasy bezpieczeństwa                                                    | 93% |
| `airbag`, `check`, `oil`, `batt`, `low_oil_pr` | int | 0/1                          | Kontrolki ostrzegawcze (`oil`, `batt`, `low_oil_pr` praktycznie puste) | 0–93% |
| `fuel` | float | % (0–100)                    | Poziom paliwa                                                          | 70% |
| `total_fuel` | float | jednostka zależna od pojazdu | Licznik zużytego paliwa                                                | 93% |
| `total_distance_value` | float | licznik przebiegu            | Przebieg                                                               | 93% |
| `blinker_left`, `blinker_right` | int | 0/1                          | Kierunkowskazy                                                         | 93% |
| `pos_lights`, `head_lights`, `high_beams`, `auto_high_beams` | int | 0/1                          | Światła                                                                | 52–93% |
| `line_assist_warning_left`, `line_assist_warning_right` | int | 0/1                          | Ostrzeżenie asystenta pasa                                             | 52% |
| `front_assist_warning`, `front_assist_obstacle` | int | 0/1                          | Ostrzeżenie przed kolizją                                              | 23% |
| `parking_sens` | int | 0/1                          | Czujniki parkowania                                                    | 24% |

### 2.5. Wersje przetworzone (`__STAGE_3` i pokrewne)

Pliki przetworzone w KNIME: sygnały przeliczone na jednostki fizyczne, przefiltrowane filtrem Gaussa (okno krótkie 55 i długie 255 próbek, przedrostek `LT`), z wyliczonymi pochodnymi i flagami. Najważniejsze kolumny:

| Kolumna | Opis |
| :--- | :--- |
| `time`, `speed`, `speed_GPS`, `rpm`, `throttle`, `brake`, `steering`, `steering_aux` | Sygnały po przeliczeniu i filtracji |
| `accX`, `accY`, `accZ`, `gyroX`, `gyroY`, `gyroZ` (+ `LT…`) | Przyspieszenia i prędkości kątowe, okno krótkie i długie |
| `dSteering`, `dBrake`, `dThrottle` | Pochodne sygnałów sterujących |
| `fSR`, `fSL`, `fTI`, `fTD`, `fBI`, `fBD` | Flagi zdarzeń (gwałtowny skręt w prawo/lewo, wzrost/spadek gazu, wzrost/spadek hamowania) |
| `mBlink`, `mAccel`, `mMovOff`, `mStopped`, `mBraking`, `mTurnL`, `mTurnR`, `mEngBrk`, `mCruise` | Stany jazdy wyznaczone algorytmicznie |
| `ESP`, `ASR`, `ABS`, `SBELTS`, `STOP`, `CLUTCH`, `LEFT`, `RIGHT`, `PLIGHT`, `LBEAM`, `HBEAM` | Stany z CAN |
| `GpsLat`, `GpsLon`, `GpsSpeed`, `Heading` | Pozycja i kurs |
| `CLASS`, `ACTION`, `MANEUVER` | (12.2022 – 01.2023) Odcinek wg znacznika ArUco i klasa 1/5 wynikająca z protokołu jazdy |
| `TagID`, `LapNumber`, `Maneuver`, `ManDescr`, `reAccelSafety`, `reBrakeSafety`, `reSteerSafety` | (od 02.2023) Odcinek wg scenariusza GPS i poziom 1–5 wynikający z nazwy pliku (styl zlecony) |

### 2.6. Pliki ocen eksperta (`driver_score_<nazwa przejazdu>.csv`)

| Kolumna | Typ | Opis |
| :--- | :--- | :--- |
| `Param_ID` | int | 1–7 |
| `Tag_Name` | string | `POSTOJ`, `RUSZANIE`, `PRZYSPIESZANIE`, `JAZDA ZE STALA PREDKOSCIA`, `ZWALNIANIE/HAMWANIE`, `POKONYWANIE ZAKRETOW`, `OCENA OGOLNA` |
| `Score` | int | Ocena eksperta 1–5 (5 = wzorowo) dla całego przejazdu |


### 2.7. `manifest.csv`

| Kolumna | Opis |
| :--- | :--- |
| `sciezka` | Ścieżka pliku w archiwum |
| `rodzaj` | `przejazd` lub `ocena eksperta` |
| `rola` | `plik główny`, `wersja przetworzona pliku: …`, `kopia (niepełna) pliku: …`, `ocena eksperta do: …` |
| `auto` | Model pojazdu |
| `start` | Początek przejazdu (czas lokalny, `RRRR-MM-DDTGG:MM`) |
| `czas_s` | Czas trwania [s] |
| `miejsce` | Miejsce jazdy ustalone z GPS |
| `amator` | `tak` dla jazd amatorów |
| `ocena_ogolna` | Ocena ogólna eksperta (jeśli jest) |
| `rozmiar_B` | Rozmiar pliku [B] |
| `sha256` | Suma kontrolna SHA-256 pliku |

---

## 3. Procedura weryfikacji jakości i anonimizacji

Przed publikacją zbiór przeszedł czterostopniową kontrolę jakości i prywatności:
1. **Czyszczenie statystyczne:** Usunięto rekordy niekompletne, zakłócone błędy odczytu czujników oraz wartości odstające (*outliers*) nieodpowiadające fizyce ruchu pojazdu.
2. **Usunięcie identyfikatorów bezpośrednich i pośrednich (RODO):** Z tabeli trwale usunięto dane kierowców testowych, identyfikatory urządzeń telemetrycznych (IMEI/SN), numery VIN, numery tablic rejestracyjnych oraz nazwy podmiotów współpracujących.
3. **Eliminacja geolokalizacji i czasu bezwzględnego:** Surowe współrzędne GPS (szerokość i długość geograficzna) oraz znaczniki daty/godziny zastąpiono względnymi indeksami czasowymi (`window_idx`) oraz atrybutami kontekstowymi (`speed_limit_kmh`, `weather_code`).
4. **Wyłączenie danych produkcyjnych:** W zbiorze nie znajdują się żadne dane pochodzące z produkcyjnego repozytorium komercyjnych flot klientów Lincor Software Sp. z o.o. sp. k.
