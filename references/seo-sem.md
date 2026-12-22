# SEO i SEM

Zasady pochodzą z praktyki autora w jednej małej spółce B2B. Liczby dotyczące narzędzi zewnętrznych to
stan wiedzy autora na 2026 r., z tagiem 🟡: przed użyciem sprawdź je w dokumentacji dostawcy. Jeśli nie
możesz, powiedz użytkownikowi, z jakiego roku są dane.

## Mapa fraz (`growth/frazy.csv`)

Intencja decyduje o kanale i kolejności. Przykłady w tabeli są zmyślone i pokazują tylko typ frazy.

| Intencja | Przykład | Kanał | Priorytet |
|---|---|---|---|
| BOFU: zakup | „system do [kategoria produktu]”, „[kategoria] API”, „[konkurent] alternative” | strona docelowa i SEM | 1 |
| MOFU: porównanie | „najlepszy [produkt] dla [segment]”, „X vs Y” | artykuł porównawczy, SEO | 2 |
| TOFU: problem | „jak zmniejszyć [problem klienta]” | blog, SEO; bez SEM | 3 |
| Usługi projektowe | „wdrożenie [system] na zamówienie” | strona usług, SEO; SEM tylko w teście | 1–2 |

Każda fraza ma jeden docelowy adres URL, żeby strony nie konkurowały ze sobą. Wolumen i pozycja
z narzędzia albo konsoli wyszukiwarki mają tag 🟡 i datę odczytu.

## Audyt SEO, w tej kolejności

1. Indeksacja: strony wykluczone w konsoli wyszukiwarki, mapa strony, robots, canonical.
2. hreflang spójny w obie strony między wersjami językowymi. Jedna wersja językowa to jeden URL.
3. Core Web Vitals na stronach docelowych BOFU: LCP poniżej 2,5 s, INP poniżej 200 ms, CLS poniżej 0,1
   (🟡, stan wiedzy autora na 2026 r.). Poprawę wykonuje programista albo skill wykonawczy.
4. Dane strukturalne, na przykład `SoftwareApplication`, `Organization`, `FAQPage`, `BreadcrumbList`
   (🟡, sprawdź aktualne typy w dokumentacji wyszukiwarki).
5. Treść: strona docelowa na każdą frazę BOFU, linkowanie wewnętrzne z bloga do stron docelowych.
6. Linki: case studies u klientów i partnerów (zgoda: `PRAWNIK`), marketplace'y, katalogi branżowe.

## SEM

- **Budżet:** jednorazowy limit na 60–90 dni, zatwierdzony przez zarząd, z `[KONSULTACJA → CFO]`.
  Kampania w wyszukiwarce ma fazę uczenia, według wiedzy autora 2–4 tygodnie (🟡), więc krótszy test
  kończy się przed wynikiem.
- **Start:** kampania w sieci wyszukiwania na frazach BOFU, dopasowanie ścisłe albo do wyrażenia,
  lista wykluczeń od pierwszego dnia („darmowy”, „praca”, „szablon”, nazwy konkurentów bez intencji
  zmiany). Bez sieci reklamowej i bez kampanii w pełni automatycznych.
- **Lokalizacja i język** zgodne z frazą. Osobna kampania dla każdego języka.
- **Konwersje:** formularz, demo albo rejestracja, mierzone przez UTM i tag konwersji. Bez pomiaru
  konwersji nie proponuj startu.
- **Próg kosztu zapytania (CPA):** maksymalny koszt zapytania = średnia wartość szansy (`SPRZEDAZ`) ×
  prawdopodobieństwo zamknięcia × 10%. Dla produktu SaaS koszt rejestracji nie przekracza 1/3 rocznej
  wartości klienta (ARPA × 12 z KPI od `CFO`). Mnożniki 10% i 1/3 to wybór autora. Brak danych do
  progu oznacza 🔴: zgłoś to.
- **Ocena:** co 2 tygodnie przegląd zapytań wyszukiwania i wykluczeń, decyzja na końcu okresu według
  [ocena-eksperymentu.md](ocena-eksperymentu.md).

Pokaż obliczenie progu krok po kroku, z podstawionymi liczbami i ścieżką do danych.

## SEO czy SEM dla frazy

- SEM, gdy fraza jest BOFU, a pozycja organiczna jest dalsza niż 10 i nie zmieni się w 90 dni. To test,
  czy fraza w ogóle konwertuje.
- SEO, gdy fraza konwertuje w SEM albo ma intencję MOFU lub TOFU. To budowa trwałego ruchu bez
  budżetu.
- Fraza z pozycją organiczną 1–3 zwykle nie potrzebuje SEM, chyba że konkurenci licytują markę spółki.
