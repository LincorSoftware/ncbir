# Metodyka badań i opis ograniczeń wyników

Dokument opisuje założenia badawcze, procedurę akwizycji i przetwarzania danych telemetrycznych, architekturę klasyfikacji opartej na uczeniu nadzorowanym oraz ograniczenia metodologiczne wyników uzyskanych w projekcie **POIR.01.01.01-00-0057/21-00** realizowanym przez **Lincor Software Sp. z o.o. sp. k.**

---

## 1. Problem badawczy i hipotezy

Dynamicznie rejestrowany strumień nieprzetworzonych zdarzeń telemetrycznych z pojazdu (szczególnie oparty wyłącznie na niskoczęstotliwościowym odczycie GPS lub akcelerometru smartfona/OBD) nie zapewnia wiarygodnej oceny złożonych manewrów i stylu jazdy kierowcy. W badaniach postawiono trzy główne hipotezy:

1. **Hipoteza 1 (Skuteczność klasyfikacji ML):** Zastosowanie algorytmów uczenia maszynowego (pojedynczych oraz zespołowych, w tym indukcji drzew decyzyjnych i komitetów klasyfikatorów) zasilanych danymi z magistrali CAN i czujników pojazdu pozwala osiągnąć co najmniej **80% trafności** klasyfikacji zachowań i przejazdów kierowców pod względem bezpieczeństwa.
2. **Hipoteza 2 (Pięciostopniowa kwalifikowana ocena stylu jazdy):** Możliwa jest automatyczna klasyfikacja kierowcy do jednej z pięciu rozłącznych klas bezpieczeństwa zdefiniowanych z udziałem ekspertów Polskiego Stowarzyszenia Motorowego (PSM) oraz psychologa transportu:
   * `5` – wzorowy,
   * `4` – dobry,
   * `3` – przeciętny,
   * `2` – niebezpieczny,
   * `1` – bardzo niebezpieczny.
3. **Hipoteza 3 (Zdolność operacyjna i wpływ korekcyjny):** Możliwa jest integracja modeli oceny stylu jazdy z modułem rekomendacyjnym w ujednoliconym systemie SaaS, pozwalającym na klasyfikację kierowcy w krótkim oknie czasowym (do 8 minut dla manewrów oraz łącznie do 16 minut / maks. 2 przejazdy dla oceny kierowcy) i uzyskanie poprawy oceny bezpieczeństwa u co najmniej 30% kierowców względem grupy kontrolnej w horyzoncie 2 miesięcy.

---

## 2. Protokół pozyskiwania i etykietowania danych referencyjnych

Ze względu na wymóg uczenia nadzorowanego (*supervised learning*) dane wzorcowe zgromadzono w kontrolowanym eksperymencie dwuetapowym (Etap 1 i Etap 2 eksperymentalnych prac rozwojowych):

* **Środowisko testowe:** Przejazdy referencyjne realizowano na autodromie (w tym na płycie poślizgowej z przygotowanymi odcinkami specjalnymi odpowiadającymi zdefiniowanym scenariuszom zagrożeń) oraz w rzeczywistym ruchu drogowym.
* **Zróżnicowanie próby badawczej:** W testach uczestniczyło 9 kierowców testowych z udokumentowanym doświadczeniem, wykorzystujących 10 kategorii pojazdów (m.in. samochody osobowe z napędem FWD, RWD, 4x4, SUV, bus, samochód ciężarowy, autobus, pojazdy elektryczne i hybrydowe).
* **Akwizycja sygnałów (100 Hz):** Pasywny, bezinwazyjny odczyt z magistrali CAN pojazdu (prędkość, obroty i obciążenie silnika, położenie pedału przyspieszenia, hamulec główny i awaryjny, kąt skrętu kierownicy, aktywacja systemów ABS, ESP, TC oraz dostępnych systemów ADAS, pasy bezpieczeństwa, tempomat, zużycie paliwa) zsynchronizowany z danymi z 3-osiowego akcelerometru (przeciążenia wzdłużne, boczne i pionowe) oraz odbiornika GNSS.
* **Referencyjne etykietowanie eksperckie:** Podczas przejazdów testowych obecny w pojeździe ekspert techniki jazdy (PSM) za pomocą dedykowanej aplikacji oznaczał stemplem czasowym wystąpienie manewrów (ruszanie, zatrzymywanie się, przyspieszanie, zwalnianie, jazda po łuku/pokonywanie zakrętów, zmiana pasa ruchu/wyprzedzanie, zawracanie) oraz przypisywał ocenę w skali 1–5. Dane wzorcowe uzupełniano na etapie badawczym o kontekst pogodowy, obowiązujące ograniczenia prędkości oraz materiał pomocniczy (kamery, okulograf) wspierający spójność etykietowania. Założony poziom spójności oceny eksperta (punktu odniesienia) wynosi 90–95%.

---

## 3. Potok przetwarzania danych i modelowania

Proces budowy modeli predykcyjnych podzielono na następujące kroki analityczne:

1. **Czyszczenie i normalizacja danych:** Statystyczna detekcja obserwacji odstających (*outliers*), eliminacja rekordów niepełnych [7] oraz weryfikacja tolerancji i zakłóceń seryjnych czujników samochodowych.
2. **Ekstrakcja cech z szeregów czasowych:** Ponieważ pojedynczy punkt pomiarowy nie opisuje dynamiki manewru, sekwencje czasowe sygnałów poddano agregacji i reprezentacji symbolicznej z wykorzystaniem metod takich jak *Symbolic Aggregate Approximation* (SAX) [2] oraz *Symbolic Fourier Approximation* (SFA) [1].
3. **Selekcja cech i redukcja wymiarowości:** Dobór najbardziej dystynktywnych cech z użyciem wiedzy dziedzinowej, metod statystycznych (m.in. statystyki Hotellinga), metod filtracyjnych i opakowanych (*wrapper/filter*) oraz redukcji wymiarowości (PCA).
4. **Postępowanie z niezbalansowaniem klas:** Ze względu na asymetrię częstości zdarzeń bezpiecznych i skrajnie niebezpiecznych zastosowano techniki równoważenia liczności klas [11], w tym *subsampling / undersampling* oraz redukcję zbioru uczącego (algorytm Harta).
5. **Klasyfikacja wieloetykietowa i zespołowa (*Ensemble Learning*):**
   * Punkt wyjścia stanowił algorytm indukcji drzew decyzyjnych **C4.5** [5].
   * Rozwinięciem były komitety klasyfikatorów (*ensemble classifiers*) [6] — w szczególności **lasy losowe (*Random Forest*)**, agregacja bootstrapowa (*bagging*), *boosting* oraz głosowanie większościowe/ważone z dedykowanym algorytmem fuzji decyzji (*fuser*).
   * Ogólną, pięciostopniową kwalifikowaną ocenę stylu jazdy realizuje warstwa klasyfikatorów regułowych zasilana wynikami komitetu klasyfikatorów manewrów.

---

## 4. Metryka ewaluacji i progi walidacyjne

Walidację modeli prowadzono metodą walidacji krzyżowej (*cross-validation*) oraz na niezależnej próbie przejazdów testowych (docelowo 1000 przejazdów referencyjnych):

* **Definicja metryki (`Accuracy` z rangowaniem dla rangi = 2):** Klasyfikator zwraca uporządkowaną listę wszystkich 5 klas bezpieczeństwa według dopasowania (prawdopodobieństwa). Za wynik prawidłowy uznaje się sytuację, w której etykieta wskazana przez eksperta znalazła się na **1. lub 2. pozycji** listy decyzyjnej.
* **Wartość bazowa (przydział losowy):** Dla 5 klas przy randze = 2 prawdopodobieństwo losowego trafienia wynosi **40%** (wobec 20% dla pojedynczego wskazania Top-1).
* **Progi docelowe projektu:**
  * Etap 1 (algorytm laboratoryjny): skuteczność **≥ 70%**;
  * Etap 2 (model zoptymalizowany): skuteczność **≥ 80%** osiągana po analizie 8 min jazdy (klasyfikacja manewrów) oraz maks. 2 jazd o łącznym czasie do 16 min (klasyfikacja kierowcy).

---

## 5. Ograniczenia wyników i zakres ich interpretacji

Udostępniane wyniki badawcze (zbiór danych oraz wyodrębniony potok klasyfikacyjny) podlegają następującym ograniczeniom technicznym, metodologicznym i prawnym, które należy uwzględnić przy ich interpretacji lub replikacji:

1. **Brak ciągłego douczania online (*concept drift* / etykiety eksperckie):** Ze względu na paradygmat uczenia nadzorowanego wymagający oceny eksperta branżowego, model nie prowadzi automatycznego douczania w trakcie zwykłej eksploatacji produkcyjnej. Transfer modelu na nowe typy pojazdów lub nowe populacje kierowców może wymagać ponownej kalibracji na nowych próbach etykietowanych.
2. **Subiektywność i górna granica dokładności punktu odniesienia:** Etykiety referencyjne (*ground truth*) pochodzą od ekspertów techniki jazdy (przyjęta skuteczność/spójność oceny eksperta: 90–95%), co wyznacza naturalną granicę mierzalnej zgodności klasyfikatora z oceną ludzką.
3. **Zależność od jakości i dostępności sygnałów magistrali CAN:** Skuteczność modeli jest bezpośrednio powiązana z dostępnością „twardych” parametrów z magistrali CAN (aktywacja ABS/ESP/TC, kąt skrętu kierownicy, nacisk pedałów) próbkowanych z wysoką częstotliwością. Zastosowanie modelu na zubożonych danych (np. wyłącznie z akcelerometru smartfona lub niskoczęstotliwościowego OBD) obniża trafność predykcji.
4. **Różnice tolerancji czujników i zmienność warunków drogowych:** Seryjnie montowane czujniki w pojazdach różnych producentów wykazują zróżnicowane tolerancje i zakłócenia. Ponadto skrajne warunki atmosferyczne, stan nawierzchni oraz natężenie ruchu wprowadzają zmienność nie zawsze w pełni opisaną zagregowanym kodem kontekstowym.
5. **Charakter badawczy udostępnionej próbki:** Zanonimizowany zbiór w katalogu `dataset/` stanowi wyodrębniony materiał badawczy do weryfikacji metodyki klasyfikacji, a nie pełną bazę produkcyjną. Udostępniony model nie jest samodzielnym systemem wspomagania kierowcy (ADAS) czasu rzeczywistego i nie może być używany do automatycznego podejmowania decyzji krytycznych dla bezpieczeństwa ruchu drogowego ani decyzji wywołujących skutki prawne wobec osób fizycznych.
6. **Ograniczenia czynnika ludzkiego w fazie rekomendacji:** Ocena wpływu komunikatów na zmianę stylu jazdy podlega niezależnym zmiennym behawioralnym (m.in. stopniowi stosowania się kierowcy do zaleceń oraz zmienności warunków kolejnych przejazdów).

---

## 6. Literatura referencyjna

Metodyka projektu opiera się na następujących publikacjach naukowych i opracowaniach branżowych przywołanych w dokumentacji badawczej projektu:

1. Schäfer, P., Högqvist, M. (2012). *SFA: a symbolic fourier approximation and index for similarity search in high dimensional datasets*. Proc. of the 15th Int. Conf. on Extending Database Technology, 516–527.
2. Zhang, Y., Duan, L., Duan, M. (2019). *A new feature extraction approach using improved symbolic aggregate approximation for machinery intelligent diagnosis*. Measurement, 133, 468–478.
3. Quinlan, J. R. (2014). *C4.5: Programs for Machine Learning*. Elsevier.
4. Dietterich, T. G. (2002). *Ensemble learning*. The Handbook of Brain Theory and Neural Networks, 2, 110–125.
5. Saar-Tsechansky, M., Provost, F. (2007). *Handling missing values when applying classification models*.
6. Smoleń, P., Starowicz, W. (2018). *Koncepcja systemu oceniającego styl jazdy kierowcy w transporcie drogowym ładunków*. Transport Miejski i Regionalny.
7. Augustynowicz, A. (2009). *Modelowanie typu kierowcy samochodu*. Oficyna Wydawnicza Politechniki Opolskiej.
8. Ziebinski, A., Cupek, R., Erdogan, H., Waechter, S. (2016). *A survey of ADAS technologies for the future perspective of sensor fusion*. Int. Conf. on Computational Collective Intelligence, 135–146, Springer.
9. Chawla, N. V. (2009). *Data mining for imbalanced datasets: An overview*. Data Mining and Knowledge Discovery Handbook, 875–886.
10. Zhang, X., Zhao, X., Rong, J. (2014). *A study of individual characteristics of driving behavior based on a hidden Markov model*. Sensors & Transducers, 167(3), 194.
11. De Nadai, S. et al. (2016). *Enhancing safety of transport by road by on-line monitoring of driver emotions*. IEEE 11th System of Systems Engineering Conference (SoSE), 1–4.
12. Scott-Parker, B. (2017). *Emotions, behaviour, and the adolescent driver: A literature review*. Transportation Research Part F, 50, 1–37.
13. Angkititrakul, P. et al. (2009). *Evaluation of driver-behavior models in real world car-following task*. IEEE ICVES '09, 113–118.
14. Pomerleau, D. (2000). *Progress in Neural Network-Based Vision for Autonomous Robot Driving*. Carnegie Mellon University.
15. Quintero, M. C. G., Lopez, J. O., Pinilla, A. C. C. (2012). *Driver behavior classification model based on an intelligent driving diagnosis system*. IEEE ITSC '12, 894–899.
