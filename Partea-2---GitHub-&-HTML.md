## GitHub

Pentru a lucra cu GitHub, avem nevoie să ne instalăm: 
- Git: https://www.git-scm.com/
- GitHub Desktop: https://desktop.github.com/

## Aplicația 1 - Labirint de link-uri construit în echipă

Vom construi în echipă un proiect cu multe pagini HTML, în care fiecare pagină are link-uri către alte câteva pagini din proiect. La început exersăm fiecare separat. Apoi vom forma echipe și fiecare echipă își va crea un repository (proiect) nou pe https://github.com/ și în care vor fi invitați toți membrii echipei.

**Exemplu:** Harta Timisoarei - creeăm urmatoarele fișiere, toate în acelasi folder:

Fișierul `opera.html`:
```
<a href="libertatii.html">Mergi catre Piata Libertatii</a>
<br>
<a href="catedrala.html">Mergi catre Catedrala</a>
<br>
<a href="700.html">Mergi catre Piata 700</a>
```

Fișierul `libertatii.html`:
```
<a href="opera.html">Mergi catre Piata Operei</a>
<br>
<a href="700.html">Mergi catre Piata 700</a>
```

Fișierul `catedrala.html`:
```
<a href="opera.html">Mergi catre Piata Operei</a>
```

Fișierul `700.html`:
```
<a href="opera.html">Mergi catre Piata Operei</a>
<br>
<a href="libertatii.html">Mergi catre Piata Libertatii</a>
```