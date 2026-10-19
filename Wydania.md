# Wydania

**Język / Language:** **Polski** | [English](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Releases)

Battle.net dostarcza gotowy mod i jego zależności. GitHub dostarcza własne
źródła, narzędzia i paczkę integracyjną dla autora moda. ZIP integracyjny
nie jest samodzielnym dokumentem do uruchomienia w grze.

## Przed publikacją

Sprawdzamy zatwierdzony zakres, wynik potrzebnych testów i jawne ograniczenia.
Przygotowujemy oddzielną kopię wydania z produkcyjnym kodem, prawdziwymi
publicznymi zależnościami i właściwym opisem. Nie dołączamy prywatnych bridge,
sond, override danych ani ustawień debugowania.

Identyfikatory Battle.net odczytujemy z edytora. DocumentInfo i DocumentHeader
muszą wskazywać te same zależności. Po natywnym zapisie porównujemy kod
z kandydatem i kompilujemy pełny kontekst.

## Battle.net

Po zleceniu publikacji wysyłamy do dostępnych regionów. Nie zakładamy,
że taki sam kod będzie miał ten sam numer regionalny.

| Region | Nakładka po wydaniu 2026-10-19 | Popup Fix |
| --- | --- | --- |
| EU | 1.4 | 1.0 |
| US | 1.1 | 1.0 |
| KR / Azja | 1.1 | 1.0 |

Po wysłaniu sprawdzamy Complete 100%, a następnie Manage Published:
nazwę, wersję, autora, Public i Locked: No. Samo rozpoczęcie wysyłania
albo zielone Ready to publish nie oznacza zakończonej publikacji.

W tym wydaniu CN pozostaje niedostępne bez właściwego konta. Osobna prywatna
linia testowa nie jest publiczną aktualizacją i zachowuje własne ustawienia.

## GitHub

Pracujemy na osobnej kopii publicznego repozytorium. Eksport ma jawny
zestaw własnych plików; nie wypychamy całego lokalnego środowiska SC2,
kont, cache ani cudzych zasobów. Sprawdzamy generator po wypakowaniu,
sumy kontrolne i zgodność paczki ze źródłami.

Tworzymy commit, tag i opis końcowej zmiany. Po publikacji sprawdzamy,
że main/tag wskazują właściwy commit, wydanie ma odpowiedni status,
a pobrany załącznik jest bajtowo zgodny z przygotowanym ZIP-em.

Historycznych ZIP-ów i tagów nie nadpisujemy rutynowo. Dodanie testów do main
nie zmienia automatycznie paczki istniejącego wydania ani kodu moda na Battle.net.

Wiki utrzymujemy w zakładce Wiki tego repozytorium. Aktualizacje dokumentacji
publikujemy osobno od wydań kodu moda.
