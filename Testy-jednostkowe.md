# Testy jednostkowe — bez zależności zewnętrznych

**Język / Language:** **Polski** | [English](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Unit-tests)

W publicznym repozytorium:

```bash
python3 -m unittest discover -s tests/unit -v
```

Wystarczą Python 3.12+ i lokalna kopia repozytorium. Nie potrzeba gry,
zależności Obs++/GameHeart, mpqcli ani logowania. Ten zestaw jest przeznaczony do CI.

## Co sprawdzamy

Zestaw 159 testów obejmuje generator, rejestrację biblioteki, zachowanie kodu przy
usuwaniu marginesu XML, pakowanie i niezmienność wcześniejszych wyjść.
Pozostałe testy sprawdzają protokoły dowodów: odczyt banków, kompletność śladów,
tożsamość próby, timery, kolejność fragmentów, hash źródła i artefaktów.

Sprawdzamy też same narzędzia przygotowania scenariuszy i protokół ESC/TAB.
W testach jednostkowych operacje UI są symulowane; testy nie wysyłają
rzeczywistych naciśnięć klawiszy.

## Dlaczego używamy uszkodzonych danych

Poprawny przykład protokołu powinien przejść. Następnie test usuwa rzeczywiste
pole albo zmienia tag, właściciela, ikonę, liczbę zdarzeń lub czas. Walidator
musi odrzucić taki materiał. Chroni to przed fałszywym zaliczeniem testu funkcjonalnego
na podstawie samego `Done=1` lub zgodnych liczników.

Syntetyczny bank jest przykładem formatu, nie nagraniem gry. Nawet kompletne
159/159 nie potwierdza, że natywny callback SC2 występuje przy anulowaniu.
Tego dowodzi osobny test funkcjonalny.

## Publiczny i lokalny zakres

Lokalny pakiet implementacyjny obejmował również testy launchera, sesji
edytora i ustawień środowiska. Publiczny zestaw skupia się na źródłach moda
i narzędziach, które da się uruchomić po zwykłym sklonowaniu repozytorium.
Liczby testów obu zestawów nie muszą być identyczne.
