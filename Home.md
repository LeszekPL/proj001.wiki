Git notatnik

`git status` sprawdzenie stanu plików

`git add README` dodanie pliku do poczekalni - zmiany do zatwierdzenia

`git diff` co dokładnie zmieniłem.

`git diff --cached` albo `git diff --staged` - aby zobaczyć zawartość poczekalni, która trafi do repozytorium z najbliższym zatwierdzeniem, porówna zmiany z poczekalni z ostatnią migawką. Samo polecenie `git diff` nie pokazuje wszystkich zmian dokonanych od ostatniego zatwierdzenia — ­jedynie te, które nie trafiły do poczekalni. Może być to nieco mylące, ponieważ jeżeli wszystkie twoje zmiany są już w poczekalni, wynik `git diff` będzie pusty.

`git commit` - zatwierdzanie zmian. 

`git commit -v` - do komentarza trafią również poszczególne zmodyfikowane wiersze, pokazując, co dokładnie zrobiłem.

`git commit -m "opis zmiany"` - `git commit` od razu z komentarzem

`git commit -a -m "opis zmiany"` - `git commit` od razu z komentarzem i pominięciem `git add`

`git rm` - aby usunąć plik z Gita, należy go najpierw wyrzucić ze zbioru plików śledzonych, a następnie zatwierdzić zmiany. Dodatkowo usuwa plik z katalogu roboczego.

