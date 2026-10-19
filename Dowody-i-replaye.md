# Dowody i replaye

**Język / Language:** **Polski** | [English](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Evidence-and-replays)

Wynik testu jest przypisany do konkretnego uruchomienia. Numer rewizji,
hash kodu i zestaw zależności pozwalają rozpoznać, czy oglądamy tę samą wersję.

## Co zachowujemy

- Zatwierdzony kontrakt i oczekiwania scenariusza.
- Źródła i hashe modułów produkcyjnych, Triggers, UI oraz danych.
- Prywatną mapę/moda i faktyczny MPQ użyty przez grę.
- Wynik natywnej kompilacji oraz eksport skompilowanego kodu.
- Bank główny, wszystkie fragmenty, zamknięty ślad zdarzeń i receipt tożsamości.
- Logi runtime, rzeczywiste wejście ESC/TAB/kliknięcia i obrazy właściwych scen.
- Nowy replay, wersję gry i identyfikację zależności.

MPQ sprawdzamy przez ponowny odczyt każdego pliku i porównanie bajtów.
Receipt wiąże mapę, moda i źródła; sam receipt nie dowodzi poprawnego zachowania.

## Bank musi być kompletny

Sprawdzamy zakres i ciągłość EventN, zamknięcie fragmentów, oczekiwane nazwy
prób oraz dokładne tagi, właścicieli, typy i czas. Nie wystarcza zgodna suma
anulowań: podwójne policzenie jednego dziecka i pominięcie innego mogłoby
dać tę samą sumę.

Duża macierz jest dzielona na zamknięte banki. Brakującego końca nie zastępujemy
ręcznym wpisaniem `Done=1`. Sonda, która się przerwała, pozostaje niepełna.

## Replay i obraz

Przed Rewind zamrażamy oryginalne banki i artefakty. Odtwarzanie może ponownie
wykonać skrypt i zmienić pliki wynikowe. Sprawdzamy przewijanie w obu kierunkach,
pauzę, prędkości, przełączanie perspektywy i wspólny przełącznik powiadomień.

Oglądamy nazwę, ikonę, kolor właściciela, liczbę, pozycję i czas ekspozycji.
Odczyt kontrolki nie zastępuje sprawdzenia przycięcia tekstu albo zasłonięcia UI.

## Statusy i historia

PASS oznacza spełnienie jawnego zakresu. FAIL zachowuje nieudany wynik,
a OPEN/UNVERIFIED wskazuje brak potrzebnego dowodu. Ręczny odbiór zaznaczamy
dopiero po jego rzeczywistym wykonaniu.

Naprawa nie zmienia dawnych FAIL na PASS. Nowy przebieg ma własne pliki
i rewizję. Tak samo zgoda na publikację nie zamyka automatycznie otwartego
testu wielu klientów ani ręcznego przeglądu.
