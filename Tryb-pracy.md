# Tryb pracy

**Język / Language:** **Polski** | [English](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Workflow)

Pracujemy nad konkretnym zachowaniem obserwowanym w grze. Użytkownik określa
oczekiwany wynik i ważne decyzje produktu; agent odtwarza problem, bada kod,
przygotowuje zmianę i zbiera dowody. Rytm odbiorów ustalamy dla zadania.
Przy pakiecie pełnych anulowań wybraliśmy pracę autonomiczną i jeden odbiór
użytkownika po przygotowaniu całości.

## 1. Zgłoszenie zapisujemy w repozytorium

Zachowujemy oryginalną listę błędów, opis sceny i replay z czasem gry.
Rozdzielamy obserwację od przypuszczenia: „brak alertu” jest obserwacją,
a „nie działa przy jednym Tech Labie” może być hipotezą. Pytamy o metodę
anulowania, zajętość popupów i inne warunki, jeżeli zmieniają diagnozę.

Replay zachowuje historyczny zestaw moda. Służy do potwierdzenia starego
zachowania; nie podmieniamy mu cache, żeby udawał test nowej poprawki.

## 2. Najpierw odtwarzamy cały zgłoszony zakres

Sprawdzamy osobne drogi zdarzenia: ESC, przycisk, rodzic i dziecko addonu,
aktywna i oczekująca kolejka, powtarzany proces i różni właściciele.
W przypadku morfów rozszerzenie zakresu wymagało inwentaryzacji procesów
przed zmianą produkcyjnego kodu.

Przykład: problem Tech Labów wynikał z drogi anulowania przez budynek,
a nie z samej liczby addonów. Przypisanie przyczyny do liczby bez sprawdzenia
zdarzeń prowadziłoby do poprawki niewłaściwego mechanizmu.

## 3. Ustalamy kontrakt i plan

Decyzje produktu zapisujemy przed implementacją. W tym pakiecie dotyczyły
m.in. A/B/A → A×2, B, braku limitu wieku oczekującej grupy, podpisów addonów,
zakresu przemian i liczenia warp-inów po śmierci źródła zasilania.

Używaliśmy etapów research → plan → implementacja. Narzędzia 10x pomagały
utrzymywać plan, kryteria i postęp; same ich nazwy nie są dowodem wykonania.
Każda faza ma określony wynik i sposób sprawdzenia. Kryteria automatyczne
oddzielamy od odbiorów ręcznych.

## 4. Implementujemy małymi fazami

Źródło prawdy to własne moduły Galaxy. Generator utrzymuje zgodność Triggers
i skryptu biblioteki. Nowe wykrywanie zdarzeń podłączamy do wspólnej kolejki;
nie zmieniamy przy okazji ekonomii, balansu ani zasad zwycięstwa.

Przy pracy autonomicznej agent realizuje zatwierdzony zakres i rozwiązuje
rutynowe szczegóły samodzielnie. Zmiana oczekiwanego zachowania wymaga
aktualizacji kontraktu. Wyraźne polecenie zatrzymania przerywa dalszą pracę.

## 5. Sprawdzamy narzędzia i grę

Testy jednostkowe sprawdzają generator i protokoły dowodów. Testy funkcjonalne
sprawdzają rzeczywistą zależność oraz scenariusze w SC2. Każda ważna próba
wiąże źródła, prywatną mapę/moda, kompilację, banki, logi i replay. Układ UI
oglądamy w rzeczywistym kliencie; odczyt tekstu kontrolki nie zastępuje obrazu.

Plan danego zadania określa kolejność kontroli w fazach i końcowego zestawu
regresji. Nie powtarzamy wszystkich długich prób po samej zmianie dokumentacji.
Nowy kod, niezgodność plików lub błąd wymagają odpowiedniej ponownej walidacji.

## 6. Zachowujemy wyniki i ograniczenia

Nieudana historyczna próba pozostaje FAIL. Nowy PASS otrzymuje nową rewizję
i własny materiał. Niepełny bank, brak obrazu lub brak testu ról opisujemy
wprost. Wyjątek zaakceptowany dla jednej sceny nie zwalnia pozostałych bramek.

## 7. Odbiór i wydanie są osobnymi krokami

Użytkownik dostaje gotowy pakiet i konkretne pozostałe punkty ręczne.
Publikację wykonujemy po zleceniu. Samo wydanie nie zmienia otwartego
odbioru ręcznego w PASS. Po wysłaniu odczytujemy wpis z serwera i sprawdzamy
wersję, autora, ustawienia oraz zawartość paczki.

Zmiany wiki także przygotowujemy do przeczytania przed publikacją.
