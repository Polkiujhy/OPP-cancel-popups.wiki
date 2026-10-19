# Observer PlusPlus — osobna naprawiona zależność

**Język / Language:** **Polski** | [English](https://github.com/Polkiujhy/OPP-cancel-popups/wiki/Observer-PlusPlus)

Oryginalny Observer PlusPlus jest autorstwa **nice__username / ESLMaps**.
Nasza nakładka korzysta z jego funkcji i z GameHeart.

## Co wymagało poprawki

BattleReport używa dwóch slotów statystyk: 0 i 1. Właściciele jednostek mają
numery graczy 1 i 2. Przy przerwanym warp-inie neutralny sprawca 16 uruchamiał
gałąź, która przekazywała numer właściciela do funkcji oczekującej slotu.
Dla właściciela 2 prowadziło to do indeksu poza zakresem.

Poprawka przelicza właściciela przez `owner-1`, zachowuje zwykły kredyt walki,
stosuje spójną regułę Banelingów przed licznikami i odrzuca niepoprawne sloty.
Raport oraz jego trigger pozostają włączone. Nie zmieniamy właścicieli,
sprawców śmierci ani natywnego zdarzenia anulowania.

## Gotowy mod

**Observer PlusPlus - Popup Fix 1.0** jest opublikowany na EU, US i KR,
wszędzie Public / Unlocked. Aktualny OPP Cancel Popups już wskazuje tę zależność.
Gra pobiera ją przy uruchomieniu gotowego moda.

Przy własnej integracji wybieramy Popup Fix zamiast starego Obs++.
Nie dodajemy obu kopii bibliotek równocześnie. Sama nakładka popupów
nie naprawia oryginalnej zależności.

## Co jest na GitHub

Publikujemy własny patcher, manifest obsługiwanego wejścia i krótkie fragmenty
poprawki. Pełny Obs++, jego Galaxy/Triggers, grafiki i MPQ zależności nie są
częścią GitHuba ani ZIP-a integracyjnego.

Patcher jest dla autora lokalnych komponentów. Wymaga dokładnych SHA256,
odmawia nieznanej lub już naprawionej wersji i tworzy nową kopię. Transformacja
obejmuje zarówno Triggers, jak i Galaxy, aby zapis edytora zachował naprawę.
Zgodność XML nie zastępuje natywnej regeneracji i kompilacji.

Naprawę sprawdzamy przez rzeczywiste zgony i dokładne delty obu slotów.
Samo wyłączenie callbacku albo brak komunikatu o błędzie nie zalicza testu.
