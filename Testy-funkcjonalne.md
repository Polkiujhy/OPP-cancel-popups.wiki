# Testy funkcjonalne — z zależnościami

**Język / Language:** **Polski** | [English](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Functional-tests)

Testy funkcjonalne sprawdzają rzeczywiste elementy integracji. Oddzielamy działanie
patchera na cudzych komponentach od zachowania Galaxy w silniku SC2.

## Patcher i MPQ

Trzy testy w `tests/functional` wymagają zgodnego nienaprawionego Obs++
i lokalnego mpqcli. Ścieżki wskazują `OPP_OBSERVER_SOURCE` i `OPP_MPQCLI`.
Brak zależności jest błędem przygotowania, a nie pominiętym zielonym testem.

Testy sprawdzają transformację rzeczywistych Triggers i Galaxy, niezmienność
innych elementów, każdy plik MPQ, odmowę ponownego patcha i zmianę hashy.
Pracują na wyjściach tymczasowych i nie nadpisują zainstalowanego moda.
To nie jest test meczu ani UI.

## Próba w SC2

Wymaga gry, edytora, zgodnych zależności i odrębnego prywatnego dokumentu.
Scenariusze Galaxy i ich bridge są w `tests/functional/scenarios`.
Narzędzie `prepare_functional_source.py` składa źródło wybranego scenariusza,
przygotowuje oczekiwania i nadaje bankom unikalną rewizję. Nadal trzeba
zbudować prywatny dokument, skompilować go i uruchomić w edytorze.

| Obszar | Przykładowa bramka |
| --- | --- |
| Kolejka | A/B/A, oczekiwanie ponad 10 s, pełne wiersze, wrap-around i overflow. |
| Addony | Wszystkie sześć typów, anulowanie przez rodzica lub dziecko, fizyczne ESC/TAB i podpisy. |
| Morfy | Macierz procesów, dodatnie i ujemne kontrole, ponawianie i retencja prób. |
| Warp-in | Zamknięcie lub śmierć źródeł, alternatywne zasilanie, mieszana utrata źródeł i deduplikacja dziecka. |
| BattleReport | Obaj właściciele, zwykła walka, neutralny sprawca, Baneling i Remove. |
| Regresja mieszana | Kilka adapterów i właścicieli, dokładne liczby, timery i GH Denied. |

## Warunki, które łatwo pomylić

`UnitIssueOrder=true` znaczy, że rozkaz został przyjęty. Nie dowodzi wykonania
anulowania. Wymagamy rzeczywistego zdarzenia silnika oraz zgodnej tożsamości
obiektu i próby. Ability Complete nie zastępuje Construct Cancel.

Stockowe Warpable ma `Cancelable=0`. Prywatna kontrola dodatnia używa jawnego
override `Cancelable=1`, a odrębna stockowa próba sprawdza zachowanie ESC bez
tej zmiany. Nie wysyłamy override w produkcyjnym modzie i nie przedstawiamy
go jako dostępnej możliwości ręcznego anulowania zwykłego warp-inu.

Bank oraz odczyty kontrolek pomagają ocenić UI, ale wygląd sprawdzamy
w replayu. Wspólny mecz kilku klientów jest potrzebny do potwierdzenia ról.
Sztuczny podgląd fixture nie dowodzi roli prawdziwego obserwatora.
