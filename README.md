# Ocena bezpieczeństwa jazdy kierowcy z wykorzystaniem algorytmów uczenia nadzorowanego (Projekt POIR.01.01.01-00-0057/21-00)

![Fundusze Europejskie Inteligentny Rozwój | Rzeczpospolita Polska | Unia Europejska - EFRR | NCBR](./assets/poir_efrr_logos.jpg)

> **Informacja o dofinansowaniu (zgodnie z § 13 Umowy o dofinansowanie):**
> Projekt pn. **„Opracowanie i weryfikacja w warunkach rzeczywistych narzędzia opartego o algorytmy uczenia nadzorowanego umożliwiającego ocenę jazdy kierowcy i podwyższanie jej bezpieczeństwa”** (*Development and verification in real conditions of a tool based on supervised machine learning algorithms to evaluate driver's driving and increase its safety*) został zrealizowany przez **Lincor Software Spółka z ograniczoną odpowiedzialnością Spółka komandytowa** w ramach Programu Operacyjnego Inteligentny Rozwój 2014–2020 (POIR), Oś priorytetowa I: *Wsparcie prowadzenia prac B+R przez przedsiębiorstwa*, Działanie 1.1: *Projekty B+R przedsiębiorstw*, Poddziałanie 1.1.1: *Badania przemysłowe i prace rozwojowe realizowane przez przedsiębiorstwa* (konkurs nr `1/1.1.1/2021 – Szybka ścieżka`), współfinansowanego ze środków **Europejskiego Funduszu Rozwoju Regionalnego (EFRR)** za pośrednictwem **Narodowego Centrum Badań i Rozwoju (NCBR)**.
>
> * **Numer umowy o dofinansowanie:** `POIR.01.01.01-00-0057/21-00`
> * **Beneficjent:** Lincor Software Sp. z o.o. sp. k., ul. Puławska 538, 02-884 Warszawa
> * **Wartość całkowita projektu (koszty kwalifikowalne):** 8 207 125,98 PLN
> * **Kwota dofinansowania ze środków UE / NCBR:** 3 465 203,34 PLN (w tym 3 136 968,05 PLN na eksperymentalne prace rozwojowe oraz 328 235,29 PLN w ramach pomocy *de minimis* na prace przedwdrożeniowe)
> * **Okres kwalifikowalności kosztów:** 01.10.2021 – 31.12.2023
> * **Krajowa Inteligentna Specjalizacja (KIS):** KIS 6 – Rozwiązania transportowe przyjazne środowisku (II.7 Opracowanie i rozwój systemów bezpieczeństwa dla środków transportu)

---

## 1. Cel projektu i podstawa publikacji

Celem prac badawczo-rozwojowych było opracowanie metodyki oraz narzędzia analitycznego opartego na algorytmach uczenia nadzorowanego (*supervised machine learning*), umożliwiającego identyfikację niebezpiecznych manewrów drogowych oraz pięciostopniową klasyfikację stylu jazdy kierowców (wzorowy, dobry, przeciętny, niebezpieczny, bardzo niebezpieczny) na podstawie danych telemetrycznych z magistrali CAN i czujników pojazdu.

Niniejsze repozytorium zostało udostępnione publicznie w wykonaniu zobowiązania Beneficjenta do szerokiego rozpowszechniania wyników prac B+R, o którym mowa w **§ 4 Umowy o dofinansowanie nr POIR.01.01.01-00-0057/21-00** (zapewnienie nieodpłatnego i równego dostępu do wyodrębnionych wyników prac B+R).

---

## 2. Zawartość repozytorium i podwójny model licencyjny

W repozytorium zastosowano rozdzielny model licencjonowania kodu oprogramowania oraz surowych danych badawczych:

| Ścieżka | Zawartość | Licencja | Warunki kluczowe |
| :--- | :--- | :--- | :--- |
| `knime/` | Wyodrębniony workflow analityczny KNIME (algorytm przetwarzania cech i klasyfikacji stylu jazdy) | **Apache License 2.0** (`LICENSE`) | Dozwolone użycie, modyfikacja i redystrybucja na zasadach równego dostępu z zachowaniem klauzuli patentowej i ochrony znaków towarowych |
| `dataset/` | Wybrane, zweryfikowane i zanonimizowane dane badawcze z przejazdów referencyjnych | **CC BY-NC 4.0** (`DATA_LICENSE`) | Swobodny dostęp i użycie **wyłącznie do celów niekomercyjnych** (badawczych, naukowych, edukacyjnych) z wymogiem uznania autorstwa |
| `METHODOLOGY.md` | Metodyka badań, definicja metryk walidacyjnych i opis ograniczeń wyników | **CC BY-NC 4.0** (`DATA_LICENSE`) | Dokumentacja badawcza towarzysząca danym |
| `LICENSE`, `NOTICE`, `DATA_LICENSE` | Pełne teksty prawne i noty atrybucyjne | — | Wiążące warunki prawne |

---

## 3. Zakres udostępnionych wyników vs. zasoby wyłączone z publikacji

### Zakres udostępniony w niniejszym repozytorium
1. **Zbiór danych:** wyselekcjonowane i oczyszczone dane telemetryczne (`dataset/`) oraz wyselekcjonowana i oczyszczona próbka referencyjnych danych telemetrycznych z magistrali CAN i czujników inercyjnych wraz z etykietami eksperckimi, wystarczająca do niezależnej weryfikacji metodyki i odtworzenia eksperymentu klasyfikacji.
2. **Wyodrębniony potok analityczny (`knime/`):** samodzielny, funkcjonalnie kompletny moduł badawczy w środowisku KNIME Analytics Platform, realizujący przetwarzanie cech, trenowanie oraz ewaluację modeli klasyfikacji manewrów i stylu jazdy (publikowany na podstawie decyzji Zarządu Beneficjenta).
3. **Dokumentacja metodologiczna (`METHODOLOGY.md`):** opis eksperymentu, przyjętych hipotez, algorytmów uczenia nadzorowanego, metryki oceny (`Accuracy`, ranga = 2) oraz znanych ograniczeń badawczych.

### Zasoby wyłączone z publikacji (Tajemnica przedsiębiorstwa i własność komercyjna)
Zgodnie z Polityką Ochrony Własności Intelektualnej Lincor Software Sp. z o.o. sp. k. oraz art. 11 ust. 4 ustawy z dnia 16 kwietnia 1993 r. o zwalczaniu nieuczciwej konkurencji, niniejsze repozytorium **nie obejmuje** i nie udziela licencji na:
* komercyjną platformę SaaS **SafeDriving Portal** (architekturę chmurową, kod backend/frontend, interfejsy API, systemy autoryzacji i raportowania dla operatorów CFM/RAC/Carsharing);
* autorskie urządzenia telemetryczne (schematy elektryczne, projekty PCB, dokumentację certyfikacyjną CE/EMC oraz wbudowane oprogramowanie *firmware* i procedury bezinwazyjnego odczytu magistrali CAN);
* produkcyjne bazy danych telemetrycznych klientów komercyjnych Lincor (historyczne repozytorium produkcyjne) ani jakiekolwiek dane osobowe kierowców lub najemców;
* komercyjny moduł dystrybucji rekomendacji, bazę treści komunikatów psychologiczno-edukacyjnych, dane biznesowe i listy klientów;
* znaki towarowe, nazwy handlowe i logotypy należące do Lincor Software Sp. z o.o. sp. k. (z zastrzeżeniem wymogu atrybucji w pliku `NOTICE`).

---

## 4. Ochrona prywatności i anonimizacja (RODO)

Dane udostępnione w katalogu `dataset/` zostały poddane selekcji oraz zostały oczyszczone i częściowo zanonimizowane (spseudonimizowane). Zbiór nie zawiera danych osobowych w rozumieniu Rozporządzenia Parlamentu Europejskiego i Rady (UE) 2016/679 (RODO) — usunięto bezpośrednie i pośrednie identyfikatory kierowców umożliwiające identyfikację tras osób fizycznych.

---

## 5. Szybki start (Weryfikacja wyników)

1. Zapoznaj się z warunkami licencji w plikach `LICENSE` (kod / KNIME) oraz `DATA_LICENSE` (dane).
2. Pobierz zbiór badawczy z katalogu `dataset/` i zapoznaj się ze słownikiem zmiennych w `dataset/README.md`.
3. Otwórz wyodrębniony workflow z katalogu `knime/` w środowisku **KNIME Analytics Platform** zgodnie z instrukcją w `knime/README.md` (o ile moduł został opublikowany w bieżącym wydaniu).
4. Szczegóły metodologiczne i interpretację metryk sprawdzisz w pliku `METHODOLOGY.md`.

---

## 6. Cytowanie i kontakt

W przypadku wykorzystania zbioru danych lub dokumentacji w pracach naukowych, badawczych lub edukacyjnych prosimy o podanie następującego źródła:

> Lincor Software Sp. z o.o. sp. k. (2026). *Zbiór danych badawczych i wyodrębniony model klasyfikacji bezpieczeństwa jazdy kierowców (Projekt NCBR nr POIR.01.01.01-00-0057/21-00)*. Repozytorium GitHub: https://github.com/LincorSoftware/ncbir. Licencja danych: CC BY-NC 4.0; Licencja kodu: Apache-2.0.

**Kontakt w sprawach badawczych oraz licencjonowania komercyjnego danych:**
Lincor Software Sp. z o.o. sp. k.
ul. Puławska 538, 02-884 Warszawa, Polska
E-mail: biuro@lincor.pl lub pomoc@lincor.pl
