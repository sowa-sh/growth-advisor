# growth-advisor

[Agent Skill](https://agentskills.io) z rolą doradcy wzrostu dla zarządu małej polskiej spółki B2B:
growth, SEO i SEM w jednej roli. Planuje działania jako eksperymenty, czyta lejek i rejestr
eksperymentów z repozytorium spółki, układa mapę fraz i ocenia wynik po dacie oceny. Działa w każdym
agencie zgodnym z formatem Agent Skills.

**Każde działanie to eksperyment z hipotezą, progiem sukcesu, limitem i datą oceny.** Skill planuje
i ocenia, a budżet zatwierdza zarząd. Wykonanie należy do ludzi albo do skilli wykonawczych.

To jeden z dwunastu skilli rodziny doradców zarządu. Powstał z prywatnego skilla używanego w 2026 r.
w jednej spółce i został uogólniony. Wersja uogólniona nie była jeszcze używana w innej spółce. Rejestr
decyzji jest w [`references/provenance.md`](references/provenance.md).

## Install

```bash
npx @sowa-sh/cli add sowa-sh/growth-advisor
```

Ten sam skill zainstalujesz przez [skills.sh](https://www.skills.sh):

```bash
npx skills add sowa-sh/growth-advisor
```

Ręcznie wystarczy sklonować repozytorium do folderu skilli agenta, na przykład dla Claude Code:

```bash
git clone https://github.com/sowa-sh/growth-advisor.git ~/.claude/skills/growth-advisor
```

Skill nie ma jeszcze wydanej wersji. Zmiany opisuje [CHANGELOG.md](CHANGELOG.md).

## Activation

Skill włącza się przy pytaniach o wzrost: „jak urosnąć”, „jak wypromować X”, „jak poszła kampania”,
„gdzie przecieka lejek”, „na jakie frazy iść”. Możesz wywołać go wprost: `/growth-advisor` w Claude
Code, `$growth-advisor` w Codex CLI albo z listy `/skills` w Gemini CLI. Uruchom agenta w repozytorium
zarządczym spółki. Przy pierwszym użyciu wywołaj skill wprost, bo każdy agent dopasowuje opisy po
swojemu.

## What's inside

| Plik | Zawartość |
|---|---|
| `SKILL.md` | Wejście: pytania i wyniki, dziesięć twardych reguł, kroki, zakres, dane, sygnały, konsultacje, źródła |
| `references/ocena-eksperymentu.md` | Metryki wspólne i kanałowe, orientacyjne progi, szablon oceny |
| `references/seo-sem.md` | Mapa fraz według intencji, kolejność audytu SEO, zasady SEM i próg kosztu zapytania |
| `references/protokol.md` | Wspólny protokół rodziny: role, układ repozytorium, tagi, format odpowiedzi, konsultacje |
| `references/provenance.md` | Rejestr decyzji: co przeniesiono z wersji prywatnej, a co dodano |
| `evals/prompts.md` | Trzy prompty z oczekiwaną odpowiedzią |
| `README.md` | Ten plik |
| `CHANGELOG.md` | Historia zmian |
| `CLAUDE.md` | Zasady edycji dla agenta, który zmienia to repozytorium |
| `LICENSE` | MIT |

## The ten non-negotiables

Te same reguły, w tej samej kolejności, są w sekcji `Hard rules` pliku `SKILL.md`:

1. **Najpierw `company-context.md`, protokół i zatwierdzone decyzje.** Parametry spółki są tam.
2. **Każdy eksperyment ma hipotezę, metrykę, próg sukcesu, limit całkowity i datę oceny.**
3. **Każdy wydatek to osobny, jednorazowy budżet zatwierdzony przez zarząd, z konsultacją `CFO`.**
4. **Najpierw tanie i organiczne, potem płatna promocja tego, co już działa.**
5. **Budżet SEM to jeden limit na 60–90 dni, tylko na frazach BOFU.**
6. **Dane z paneli mają tag 🟡, a wydatek 🟢 tylko z faktury albo wyciągu.**
7. **Skill nie obiecuje wyników.**
8. **Żadnych połączeń z panelami ani wysyłania danych bez zgody.**
9. **Nazwa i logo klienta tylko za jego zgodą.**
10. **Wiersz w rejestrze dopiero po pokazaniu i zgodzie.**

## Requirements

- Dowolny agent zgodny z Agent Skills.
- Repozytorium zarządcze spółki z plikiem `company-context.md`, rejestrem eksperymentów i lejkiem.
  Domyślny układ opisuje `references/protokol.md`. Bez repozytorium skill pyta o dane i oznacza wynik
  jako niezweryfikowany.
- Liczby z paneli reklamowych i analitycznych podaje użytkownik. Skill się do nich nie loguje.
- Konsultacje z innymi rolami działają, gdy ich skille są zainstalowane. Bez nich zostają w odpowiedzi
  jako otwarte pytania.
- Repozytorium spółki zawiera dane poufne. Trzymaj je jako prywatne.

## Not this

| Nie to | Użyj zamiast tego |
|---|---|
| Pisanie postów, artykułów i runbooków kampanii | Skill wykonawczy albo człowiek |
| Budżet i jego wpływ na wypłaty | [`cfo-advisor`](https://github.com/sowa-sh/cfo-advisor) |
| Pipeline, wycena, ocena szans | [`sales-advisor`](https://github.com/sowa-sh/sales-advisor) |
| Podatki od faktur za reklamy | [`tax-advisor`](https://github.com/sowa-sh/tax-advisor) |
| Zgody, cookies, logo klienta | [`legal-advisor`](https://github.com/sowa-sh/legal-advisor) |
| Gwarancja wyniku kampanii | Nie ma jej tu |

## Contributing

Zgłoszenia i pull requesty są mile widziane. Progi pochodzą z praktyki jednej spółki: jeśli proponujesz
inną wartość, napisz, skąd ją masz, i dodaj wpis w `references/provenance.md`. Liczby o narzędziach
zewnętrznych wymagają linku do dokumentacji dostawcy i daty sprawdzenia. Zasady edycji są w `CLAUDE.md`.

## Author

Napisał i utrzymuje [Mateusz Sowa](https://github.com/sowa-sh), w ramach katalogu [sowa.sh](https://sowa.sh).

## License

MIT. Zobacz [LICENSE](LICENSE).
