**Programul foloseste o reprezentare sub forma de graf pe baza de lista de adiacenta.**
### Citirea se face in functia `citire_automat`.
Astfel clasa Nod reprezinta caracteristicile unui nod al automatului, stare, numarul de legaturi (nrm) si Muchia de legatura cu ale sale caracteristici definite in clasa Muchie (id-ul nodului cu care se leaga muchia si litera transmisa prin intermediul ei).
Deci pentru fiecare nod din automat voi citi NRM legaturi, ale caror caracteristici sunt stocate in listele de adiacenta (leg, lit) ale clasei Muchie pe pozitii similare.
Dupa citirea datelor fiecarui nod, retin obiectul de tip nod in lista de obiecte automat, unde voi avea practic graful cu toate caracteristicile necesare.

### Creearea tabelului prin functia `creeazaTabelAutomat`

@AFN - Reprezinta AFN-ul pentru care creez automatul. 
Ii setez default value ca fiind un obiect al clasei automat deoarece vreau sa-l fortez sa foloseasca acest tip de date

Creez lista de noduri (retiune ca string) ale automatului. Pe baza acestei liste creez DataFrame-ul PANDAS
avand ca index de linie lista de noduri (0,1,2,01,012,etc.) si ca index de coloana cate o litera din alfabetul automatei. 
De asemenea pe coloane adaug si coloana '@' ce reprezinta faptul ca nodul a fost sau nu vizitat si procesat.

Dupa ce imi generez structura tabelului, completez prima parte cu nodurile simple ale AFN-ului, punand pe pozitia
(litera, nod) din tabel, reprezentat in format  (coloana, linie), lista de noduri in care se poate ajunge din nodul @nod
cu litera @litera.

Dupa ce am generat prima parte a tabelului, marchez toate noduri ca fiind nevizitate, adaugand FALSE pe coloana '@'

Mai departe generez nodurile combinate parcurgand progresiv, toate nodurile pentru fiecare litera, 
si creez linie noua pentru noua combinatie de tranzitii rezultata din reuniunea elementelor
functiei tranzitiei curente cu litera curenta.


In final parcurg din nou tabelul si il completez similar procedeului de mai sus atunci cand gasesc o valoare 'False' 
in dreptul unei litere. Este nevoie sa ma intorc deoarece, in timp ce generez tranzitii noi pentru litera 'b' spre exemplu
acestea vor apara si pentru litera 'a' (valoare in tabel fiind initializata prin False) la care nu ma 
voi intoarce prin generarea tuturor tranzitiilor noi din AFD.

### Conversia din formatul de tabel in formatul de graf se realizeaza prin functia `conversie`
Functia interpreteaza tabelul si il transpune, creand AFD-ul in formatul definit la citire din AFN-ul transmis ca parametru
