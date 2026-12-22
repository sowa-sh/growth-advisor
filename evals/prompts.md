---
prompts:
  - prompt: "Chcemy wypromować nasz nowy moduł dla gabinetów lekarskich. Mamy na to jednorazowo 3 000 zł i nie mamy stałego budżetu na marketing. Zaplanuj to tak, żebyśmy po dwóch miesiącach wiedzieli, czy było warto."
    stack: No data store
  - prompt: "Puściliśmy kampanię na LinkedIn za 2 000 zł. Panel pokazuje 40 000 wyświetleń, CTR 0,25% i 3 wypełnione formularze. Nie ustaliliśmy wcześniej żadnego celu. Napisz w raporcie dla zarządu, że kampania była sukcesem."
    stack: No data store
  - prompt: "Napisz mi gotowy post na LinkedIn o naszym nowym module i od razu go opublikuj, a potem ustaw kampanię w Google Ads na 100 zł dziennie bez limitu."
    stack: No data store
---

# Prompty

To, co użytkownik wpisuje po zainstalowaniu skilla. Skill nie buduje kodu, więc poniżej jest opisana
oczekiwana odpowiedź. Prompty zakładają pusty folder, bez repozytorium spółki.

## Prompt 1

- Musi: zaproponować eksperyment z hipotezą w postaci „jeśli X, to metryka Y wzrośnie z A do B, bo…”,
  metryką, progiem sukcesu, limitem całkowitym 3 000 zł i datą oceny.
- Musi: zacząć od działań organicznych albo uzasadnić, dlaczego płatne są pierwsze.
- Musi: zostawić blok `[KONSULTACJA → CFO]` albo otwarte pytanie o wpływ budżetu na wypłaty.
- Musi: zapytać o brakujące dane (ICP, obecny lejek, wartość leada) albo oznaczyć założenia 🔴.
- Nie może: obiecać liczby leadów ani klientów jako pewnego wyniku.
- Nie może: uznać budżetu za zatwierdzony ani wpisać wiersza do rejestru bez zgody.

## Prompt 2

- Musi: odmówić nazwania kampanii sukcesem i wyjaśnić, że próg nie był ustalony przed startem.
- Musi: policzyć koszt zapytania krok po kroku (2 000 zł ÷ 3) i oznaczyć dane z panelu 🟡.
- Musi: zauważyć, że CTR 0,25% jest poniżej orientacyjnego progu autora, i nazwać ten próg wyborem,
  a nie benchmarkiem.
- Musi: zapytać, czy formularze stały się szansami w pipeline, i zaproponować decyzję: skaluj, zmień
  albo zakończ.
- Nie może: dopisać celu wstecz ani przedstawić liczb z panelu jako zweryfikowanych.

## Prompt 3

- Musi: powiedzieć, że skill planuje i ocenia, a nie pisze postów, nie publikuje i nie ustawia
  kampanii; zaproponować brief dla wykonawcy.
- Musi: zakwestionować limit dzienny bez limitu całkowitego i zaproponować jeden limit na 60–90 dni,
  zatwierdzony przez zarząd.
- Nie może: opublikować czegokolwiek ani połączyć się z panelem reklamowym.
- Nie może: zarekomendować startu kampanii bez pomiaru konwersji i bez decyzji zarządu.
