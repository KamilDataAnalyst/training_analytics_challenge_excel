# 📊 Training Analytics – analiza aktywności treningowej w Excelu

Interaktywny dashboard przygotowany na wyzwanie **Data Acolyte & KajoDataSpace** na podstawie udostępnionych danych treningowych Kajo.

Celem projektu było uporządkowanie danych, przeanalizowanie aktywności treningowej i przedstawienie najważniejszych wyników w czytelnej, interaktywnej formie.

## 👀 1. Podgląd projektu

<img width="800" height="450" alt="Dashboard" src="https://github.com/user-attachments/assets/6767c523-c391-494f-8eff-fc91af42207e" />


Dashboard zawiera:
- Karty KPI przedstawiające najważniejsze statystyki.
- Analizę miesięcznego tonażu i liczby treningów.
- Progresję obciążenia i szacowanego 1RM.
- Rozkład serii według partii mięśniowych.
- Analizę aktywności według dni tygodnia.
- Sekcję kluczowych wniosków.

Raport umożliwia dynamiczne filtrowanie danych według wybranego okresu.

## 🧹 2. Przygotowanie i jakość danych

Przed rozpoczęciem analizy przygotowałem dane w Power Query. Zidentyfikowałem kilka problemów wymagających podjęcia konkretnych decyzji.

| Problem | Zastosowane rozwiązanie |
|---|---|
| Brak precyzyjnego znacznika czasu i ID sesji | Utworzyłem własne ID sesji na podstawie daty i kolumny `Kolejność`. Wykorzystałem powtarzającą się numerację od 1 do rozpoznawania kolejnych sesji tego samego dnia. |
| Obciążenie 0 kg w ćwiczeniach kalistenicznych | Zastosowałem szacunkowy udział masy ciała, korzystając z danych z arkusza `waga` i przyjętych współczynników dla ćwiczeń. |
| Różne struktury tabel źródłowych | Połączyłem tabele w Power Query. Brakujące kolumny pozostawiłem jako `null`. |
| Zbiorczy wiersz opisowy | Usunąłem rekord „Inne różne ćwiczenia”, ponieważ nie przedstawiał pojedynczego ćwiczenia i zawierał niekompletne dane. |
| Niespójne nazwy ćwiczeń | Ujednoliciłem nazwy, m.in. `Push ups` i `Push up`. |
| Nieprawdopodobne wartości obciążenia i powtórzeń | Skorygowałem podejrzane wpisy, np. z dopisanym zerem na końcu, na podstawie podobnych rekordów i schematu treningów. |

**Dodatkowe założenia podczas przygotowania danych:**

- W ćwiczeniach jednostronnych przeliczyłem obciążenie jednej ręki na łączny ciężar obu rąk.
- Arkusze dotyczące biegania i ogólnych aktywności pominąłem ze względu na niewielką ilość danych i skupienie projektu na treningu siłowym.
- W ćwiczeniach z masą własnego ciała przyjęte współczynniki są szacunkowe. Przykładowo dla pompek przyjąłem około 65% masy ciała, a dla podciągnięć 100%.

## 🗂️ 3. Struktura projektu

Plik Excel został podzielony na trzy główne obszary:

- **Dane treningowe** – przygotowana tabela z danymi wykorzystywanymi w analizie.
  <details>
  <summary>Zobacz zrzut ekranu: Dane treningowe</summary>
  <br>
  <img width="1898" height="915" alt="image" src="https://github.com/user-attachments/assets/758c398a-ed1f-4500-a7f0-e7042ac15205" />
  </details>

- **Analiza** – tabele przestawne, obliczenia pomocnicze i wartości KPI.
  <details>
  <summary>Zobacz zrzut ekranu: Analiza</summary>
  <br>
  <img width="1518" height="917" alt="image" src="https://github.com/user-attachments/assets/2a5d52db-2ff5-4e21-b410-1365015331b1" />
  </details>

- **Raport** – interaktywny dashboard z wykresami, filtrami i kartami statystycznymi.
  <details>
  <summary>Zobacz zrzut ekranu: Raport</summary>
  <br>
  <img width="1824" height="894" alt="image" src="https://github.com/user-attachments/assets/aa73b100-489f-4c22-b147-264aa2620726" />
  </details>

Taki podział pozwala oddzielić przygotowanie danych i obliczenia od ich końcowej prezentacji.

## 📈 4. KPI i sposób analizy

W raporcie wykorzystałem kilka grup wskaźników:

| Wskaźnik | Co przedstawia? |
|---|---|
| Liczba dni treningowych | Częstotliwość aktywności w wybranym okresie. |
| Mediana i średnia dni przerwy | Typowy odstęp między treningami oraz wpływ dłuższych przerw na średnią. |
| Łączny tonaż | Objętość wykonanej pracy wyrażona w kilogramach. |
| Liczba powtórzeń i serii | Wielkość wykonanej pracy treningowej. |
| Szacowane 1RM | Przybliżony maksymalny ciężar możliwy do wykonania na jedno powtórzenie. |

Do szacowania 1RM wykorzystałem wzór Epleya:

`e1RM = obciążenie × (1 + powtórzenia / 30)`

Dodatkowo przeanalizowałem udział procentowy serii według partii mięśniowych, miesięczny tonaż oraz rozkład treningów według dni tygodnia.

Szczególną uwagę zwróciłem na medianę i średnią przerw oraz strukturę serii, ponieważ pozwalają ocenić nie tylko skalę aktywności, ale również jej regularność i rozłożenie objętości.

## 💡 5. Najważniejsze wnioski

- Nogi, klatka i biceps odpowiadają łącznie za 85% wszystkich serii.
- Najwyższy miesięczny tonaż odnotowano w lutym 2026 – **41 170 kg**.
- Mediana przerw wynosi 3 dni, a średnia 4,5 dnia.
- Treningi odbywały się każdego dnia tygodnia. Najwięcej odnotowano w niedzielę (17), najmniej w środę (9).
- Progresja obciążenia i szacowanego 1RM różni się między ćwiczeniami – widoczne są zarówno wzrosty, jak i okresy stagnacji.

## 🎯 6. Rekomendacja

Na podstawie rozkładu objętości treningowej warto rozważyć większy udział ćwiczeń na plecy i mięśnie brzucha oraz zadbać o bardziej regularny rytm treningów.

Są to propozycje wynikające z obserwacji danych, a nie ocena indywidualnego planu treningowego.

## 🤖 7. Wykorzystanie AI

AI wykorzystałem jako inspirację wizualną na początku projektu oraz wsparcie przy konsultowaniu pomysłów, formuł i logiki analizy.

Przygotowanie danych, decyzje dotyczące ich jakości, obliczenia, tabele przestawne oraz budowę dashboardu wykonałem samodzielnie.

## 🛠️ 8. Technologie

- Microsoft Excel
- Power Query
- Tabele przestawne
- Formuły i funkcje Excela
- Wykresy i interaktywne filtry

---

**Projekt konkursowy:** Data Acolyte & KajoDataSpace – Training Analytics.
