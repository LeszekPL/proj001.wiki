Git notatnik

`git status` sprawdzenie stanu plików

`git add README` dodanie pliku do poczekalni - zmiany do zatwierdzenia

`git diff` co dokładnie zmieniłem.

`git diff --cached` albo `git diff --staged` - aby zobaczyć zawartość poczekalni, która trafi do repozytorium z najbliższym zatwierdzeniem, porówna zmiany z poczekalni z ostatnią migawką. Samo polecenie `git diff` nie pokazuje wszystkich zmian dokonanych od ostatniego zatwierdzenia — ­jedynie te, które nie trafiły do poczekalni. Może być to nieco mylące, ponieważ jeżeli wszystkie twoje zmiany są już w poczekalni, wynik `git diff` będzie pusty.

`git commit` - zatwierdzanie zmian. 

`git commit -v` - do komentarza trafią również poszczególne zmodyfikowane wiersze, pokazując, co dokładnie zrobiłem.

`git commit -m "opis zmiany"` - `git commit` od razu z komentarzem

`git commit -a -m "opis zmiany"` - `git commit` od razu z komentarzem i pominięciem `git add`

`git rm` - aby usunąć plik z Gita, należy go najpierw wyrzucić ze zbioru plików śledzonych, a następnie zatwierdzić zmiany. Dodatkowo usuwa plik z katalogu roboczego. Jeśli najpierw usuniemy plik z katalogu roboczego (`rm/delete`)
uruchomienie `git rm` doda do poczekalni operację usunięcia pliku. Przy kolejnej rewizji, plik zniknie i nie będzie dłużej śledzony. Jeśli zmodyfikowałeś go wcześniej i dodałeś już do indeksu oczekujących zmian, musisz wymusić usunięcie opcją `-f`. Spowodowane jest to wymogami bezpieczeństwa, aby uchronić cię przed usunięciem danych, które nie zostały jeszcze zapamiętane w żadnej migawce i które później nie będą mogły być odtworzone z repozytorium Gita.

`git rm --cached plik` - możliwość zachowywania plików w drzewie roboczym ale usuwania ich z poczekalni. Innymi słowy, możesz chcieć trzymać plik na dysku ale nie chcieć, żeby Git go dalej śledził.

`git mv file_from file_to` - przeniesienie plików, równoważne z 

`mv README.txt README`

`git rm README.txt`

`git add README`

`git log` - uruchomione bez argumentów, listuje zmiany zatwierdzone w repozytorium.

`git log -p -2` - pokazuje różnice wprowadzone z każdą rewizją. Opcja -2 ogranicza zbiór do dwóch ostatnich wpisów.

`git log --stat` - skrócone statystyki każdej z zatwierdzonych zmian

Pozostałe opcje:

`-p` 	Pokaż pod każdą zmianą powiązaną łatkę

`--stat` 	Pokaż pod każdą zmianą statystyki zmodyfikowanych plików

`--shortstat` 	Pokaż wyłącznie zmienione/wstawione/usunięte linie z polecenia --stat

`--name-only` 	Pokaż pod każdą zmianą listę zmodyfikowanych plików

`--name-status` 	Pokaż listę plików o dodanych/zmodyfikowanych/usuniętych informacjach.

`--abbrev-commit` 	Pokaż tylko pierwsze kilka znaków (zamiast 40-tu) sumy kontrolnej SHA-1.

`--relative-date` 	Pokaż datę w formacie względnym (np. 2 tygodnie temu)

`--graph` 	Pokaż graf ASCII gałęzi oraz historię scaleń obok wyniku.

`--pretty` 	Pokaż zatwierdzone zmiany w poprawionym formacie. Dostępne opcje obejmują oneline, short, full, fuller oraz format (gdzie określa własny format)

git log --since=2.weeks - ograiczenia czasowe  --since (od) oraz --until (do) 

git log --author pozwala wybierać po konkretnym autorze, 

git log --grep wyszukiwanie po słowach kluczowych zawartych w notkach zmian

-(n) 	Pokaż tylko ostatnie n rewizji.

--since, --after 	Ogranicza rewizje do tych wykonanych po określonej dacie.

--until, --before 	Ogranicza rewizje do tych wykonanych przed określoną datą.

--author 	Pokazuje rewizje, których wpis autora pasuje do podanego.


--committer 	Pokazuje jedynie te rewizje w których osoba zatwierdzająca zmiany pasuje do podanej.

git commit --amend - poprawka do ostaniej rewizji, jeśli chcemy. Aby poprawić wcześniejszą, błędną rewizję, wystarczy uruchomić git commit raz jeszcze, z opcją --amend. Jeśli nie wykonaliśmy żadnych zmian od ostatniej migawki to będzie możliwość zmiany komentarza.

`git reset HEAD plik` - usuwa plik z poczekalni podobnie jak `git rm --cached`, z tą różnicą, że `rm` można przekazywać pliki, katalogi lub wyrażenia globalne.

UWAGA !!! Używać tylko mając 100% pewności - lepiej użyć schowka `stash` albo gałęzi.
`git checkout -- plik` - cofnięcie wprowadzone modyfikacje czyli przywrócić plik do stanu w jakim był po ostatniej rewizji (lub początkowym sklonowaniu, lub jakkolwiek dostał się do katalogu roboczego)

