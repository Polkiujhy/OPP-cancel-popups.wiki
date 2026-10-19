# Architektura i źródła

**Język / Language:** **Polski** | [English](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Architecture)

W publicznym repozytorium edytujemy `source/*.galaxy`. Kolejność siedmiu modułów
określa `tools/galaxy_sources.json`.

| Moduł | Odpowiedzialność |
| --- | --- |
| opp_popup_ui | Trzy wiersze, wspólna kolejka, grupowanie, nazwa/ikona i timery. |
| opp_events | Anulowane budowy, w tym powiązanie dziecka addonu z rodzicem. |
| opp_prism | Konkretne warp-iny, ich generacje i źródła zasilania. |
| opp_units | Aktywne i oczekujące jednostki oraz badania w kolejce. |
| opp_research | Integracja z istniejącymi powiadomieniami GameHeart. |
| opp_morphs | Próby przemian Morph/MorphPlacement i ich zakończenia. |
| opp_bootstrap | Jednorazowa inicjalizacja modułów. |

## Wykrywanie i prezentacja

Adapter ustala, czy konkretna próba rzeczywiście została anulowana.
Dopiero wtedy przekazuje właściciela, kategorię, typ, nazwę i ikonę do UI.
Kolejka wspólnie grupuje wpisy po właścicielu, kategorii i ID katalogowym.
Nowe zdarzenie aktywnej grupy odnawia timer; oczekująca grupa zachowuje
pierwsze miejsce w kolejce. Wygaśnięcie kończy bieżący licznik.

Zniszczenie producenta nie oznacza anulowania całej jego kolejki.
Warp-in jest szczególnym przypadkiem: utrata źródła zasilania może wywołać
rzeczywiste Construct Cancel konkretnego dziecka. Sama śmierć Prisma/Pylona
nie wystarcza. Zachowane drugie pole daje zero anulowań.

## Triggers i Galaxy

```bash
python3 tools/generate_mod.py
python3 tools/generate_mod.py --check
```

Generator tworzy `files/Triggers` oraz dwa pliki `LibC0DEC0DE*.galaxy`.
Triggers zawiera pełny CustomScript, z którego edytor może odtworzyć Galaxy.
Nie utrzymujemy ręcznie dwóch różnych implementacji tej samej biblioteki.
Rejestracja `CGame/TriggerLibs Id="C0DEC0DE"` musi odpowiadać ID biblioteki.

Przy zapisie w edytorze formatowanie może się zmienić. Porównujemy odzyskany
kod i faktyczny wynik kompilacji, zamiast oceniać poprawność po samym XML.
Test marginesu XML chroni przed usuwaniem początkowych znaków kodu przez edytor.

## UI i zależności

Nakładka korzysta z GameHeart, ale ma własny kontener `OPPCancelStack`
i kolejkę. Stałe kotwice nie zależą od liczby alertów robotnic.
Adapter badań zachowuje trwające badanie i GH Denied, unikając podwójnego
alertu anulowania. Odbiorcy pozostają obserwatorami/sędziami.

Bridge, sztuczne wypełnianie wierszy i override danych służą jedynie
prywatnym próbom. Nie należą do produkcyjnego zestawu źródeł.
