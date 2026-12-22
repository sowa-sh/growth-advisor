# Ocena eksperymentu

Ocenę rób po dacie oceny albo po wyczerpaniu budżetu. Dane z paneli (reklamowych, analitycznych, konsoli
wyszukiwarki) mają tag 🟡, bo nie ma ich w repozytorium jako dokumentu. Wydatek z faktury albo wyciągu
ma tag 🟢.

Progi w tabelach są orientacyjne i pochodzą z praktyki autora w jednej spółce. To wybór autora, a nie
benchmark. Próg zapisany przed startem w rejestrze eksperymentów zawsze je zastępuje.

## Metryki wspólne

| Metryka | Definicja | Próg |
|---|---|---|
| Wydatek | faktura albo wyciąg (cytuj od `KSIEGOWY` i `CFO`) wobec `budzet_pln` z rejestru | nie więcej niż limit |
| Metryka główna | kolumna `kpi` | wobec `cel`, czyli progu sukcesu ustalonego przed startem |
| Zapytania | kontakty, dema, formularze i rejestracje przypisane do eksperymentu przez UTM | cel z rejestru |
| Koszt zapytania | wydatek ÷ zapytania | wobec średniej wartości szansy w pipeline (`SPRZEDAZ`) |
| Szanse w pipeline | nowe wiersze w `sprzedaz/pipeline.csv` ze źródłem równym eksperymentowi | co najmniej 1, żeby uznać kanał za żywy |

## Metryki kanałów

| Kanał | Metryka | Orientacyjny próg |
|---|---|---|
| Reklamy w mediach społecznościowych B2B | zasięg w ICP | ponad 50% wyświetleń w ICP |
| Reklamy w mediach społecznościowych B2B | CTR w feedzie | co najmniej 0,4%; poniżej 0,3% zmień kreację |
| Reklamy w mediach społecznościowych B2B | grupa remarketingowa | co najmniej 300 osób, żeby remarketing miał sens |
| Reklamy w wyszukiwarce | CTR na frazach BOFU | co najmniej 3%; niższy oznacza złe dopasowanie fraz albo reklamy |
| Reklamy w wyszukiwarce | koszt zapytania (CPA) | według [seo-sem.md](seo-sem.md) |
| SEO | kliknięcia i średnia pozycja frazy | pozycja nie dalsza niż 10 po 90 dniach dla frazy BOFU |
| Produkt SaaS | aktywacja: od rejestracji do pierwszego użycia zdefiniowanego w `company-context.md` | porównuj miesiąc do miesiąca w lejku |
| Polecenia i marketplace | instalacje i rejestracje ze źródła | cel z rejestru |

CPC i CPM porównuj między własnymi eksperymentami, a nie z benchmarkami.

## Szablon oceny

```
Eksperyment: … (wiersz w growth/eksperymenty.csv)
Hipoteza: …
Okres: RRRR-MM-DD – RRRR-MM-DD · Budżet: … zł · Wydano: … zł (źródło)
Próg sukcesu: …  → Wynik: …  (🟢/🟡/🔴)
Metryki: …
Co zadziałało / co nie: …
Decyzja proponowana: skaluj (budżet … do zatwierdzenia) / zmień (co) / zakończ
```

Po ocenie zaproponuj uzupełnienie kolumn `wynik`, `decyzja` i `uwagi` w rejestrze eksperymentów. Pokaż
wiersz i poczekaj na zgodę. Decyzję o skalowaniu i nowy budżet zatwierdza zarząd.
