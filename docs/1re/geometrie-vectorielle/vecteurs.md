% Copyright 2026 Caroline Blank <caro@c-space.org>
% Copyright 2025 Nicolas Martignoni
% Copyright 2025 David Rueda
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{metadata}
page-break-force: 2
page-break-avoid-inside: 3
```

# Vecteurs

```{container} frame noprint instructor
{xopp}`Corrigés détaillés <corriges/vecteurs.xopp>`
```

## Représentation d'un vecteur

```{admonition} Définition
:class: note
Un **vecteur** est un segment de droite orienté (une flèche). Il est défini par
une **longueur** (distance entre l'origine et l'extrémité de la flèche), une
**direction** (représentée par la droite sur laquelle se trouve la flèche) et un
**sens** (sens de la flèche).
```

````{container} frame
# Exemple {num2}`exemple:1-vect-1`

```{list-grid} 1fr 1fr
- Voici plusieurs représentations du même vecteur $\vec{v}$. En effet, tous ces
  vecteurs ont la même direction, le même sens et la même longueur.

- ```{jsxgraph} vecteurs1
  :style: width: 90%; border: none;
  ```
````

````{container} frame
# Exemple {num2}`exemple`

```{list-grid} 1fr 1fr
- Un vecteur peut être défini par un point de départ, ici $A$, et un point
  d'arrivée, $B$. Voici plusieurs représentations du vecteur
  $\overrightarrow{AB}$.

- ```{jsxgraph} vecteurs2
  :style: width: 90%; border: none;
  ```
````

`````{admonition} Propriétés
:class: note

# Somme de deux vecteurs
````{list-grid} 1fr 1fr
  - $\vec{a} + \vec{b} =  \vec{b} + \vec{a}$
  - ```{jsxgraph} somme
    :style: width: 90%; border: none;
    ```
````

# Vecteur opposé
````{list-grid} 1fr 1fr
  - Le vecteur opposé au $\vec{a}$ est $-\vec{a}$. Il a la même longueur et la
    même direction que $\vec{a}$, mais est de sens opposé.
    $\vec{a} + (-\vec{a}) =  \vec{0}$<br>
    $\vec{0}$ est le vecteur nul, sa longueur vaut $0$.
  - ```{jsxgraph} oppose
    :style: width: 90%; border: none;
    ```
````
# Différence de deux vecteurs

$\vec{a} - \vec{b} =  \vec{a} + (-\vec{b})$
```{jsxgraph} difference
:style: width: 80%; border: none;
```

# Produit d'un vecteur par un nombre réel $r$

$r \cdot (\vec{a} + \vec{b}) =  r \cdot \vec{a} + r \cdot \vec{b}$
```{jsxgraph} produit
:style: width: 80%; border: none;
```
`````

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:1-vect-ex1>`,
{numref}`exercice %s<exercice:1-vect-ex2>`,
{numref}`exercice %s<exercice:1-vect-ex3>`,
{numref}`exercice %s<exercice:1-vect-ex4>`,
{numref}`exercice %s<exercice:1-vect-ex5>` et
{numref}`exercice %s<exercice:1-vect-ex6>`.
```


<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
const battrs = [attrs.screen, {
  boundingBox: [-5, 5, 4, -2],
  axis: false,
  pan: {enabled: false}, zoom: {enabled: false}, showFullscreen: true,
  defaults: {
    arrow: {highlight: true,fixed: false},
  },
}];
render.vecteurs1 = el => {
  return initBoard(el, battrs, board => {
    board.create('arrow', [[0, 0], [3,2]], {name: `\\(\\vec{v}\\)`});
    board.create('arrow', [[-4,-1], [-1,1]], {name: `\\(\\vec{v}\\)`});
    board.create('arrow', [[-5, 1], [-2,3]], {name: `\\(\\vec{v}\\)`});
    board.create('arrow', [[-2,2], [1,4]], {name: `\\(\\vec{v}\\)`});
  });
};
render.vecteurs2 = el => {
  return initBoard(el, battrs, board => {
    const A = board.create('point', [-3, -1], {
      name: `\\(A\\)`, withLabel: true, label: {offset: [-20, 0]}, size: 1,
    });
    const B = board.create('point', [1,0], {
      name: `\\(B\\)`, withLabel: true, label: {offset: [0, 10]}, size: 1,
    });
    board.create('arrow', [A, B], {
      name: `\\(\\overrightarrow{AB}\\)`, label: {position: '0.45fr right'},
    });
    board.create('arrow', [[-1,2], [3,3]], {
      name: `\\(\\overrightarrow{AB}\\)`, label: {position: '0.45fr right'},
    });
    board.create('arrow', [[-4,3], [0,4]], {
      name: `\\(\\overrightarrow{AB}\\)`, label: {position: '0.45fr right'},
    });
  });
};
render.somme = el => {
  return initBoard(el, [attrs.print, {
    boundingBox: [0, 7, 9, 0],
    axis: false,
    }], board => {
    const A = board.create('point', [1, 1]);
    const B = board.create('point', [3, 5]);
    const C = board.create('point', [8, 6]);
    const D = board.create('point', [6, 2]);
    board.create('arrow', [A, B], {
      name: `\\(\\vec{a}\\)`,
      label: {position: '0.5fr left', offset: [-5, 0]},
    });
    board.create('arrow', [B, C], {
      name: `\\(\\vec{b}\\)`,
      label: {position: '0.5fr left', offset: [-10, -5]},
    });
    board.create('arrow', [A, C], {
      name: `\\(\\vec{a}+\\vec{b}\\)`,
      label: {position: '0.5fr left', offset: [-5, -10]},
    });
    board.create('arrow', [A, D], {
      name: `\\(\\vec{b}\\)`,
      label: {position: '0.5fr right', offset: [0, 0]},
      dash: 2,
    });
    board.create('arrow', [D, C], {
      name: `\\(\\vec{a}\\)`,
      label: {position: '0.5fr right', offset: [0, -8]},
      dash: 2,
    });
    board.create('arrow', [A, C], {
      name: `\\(\\vec{b}+\\vec{a}\\)`,
      label: {position: '0.5fr right', offset: [0, 0]},
    });
  });
};
render.oppose = el => {
  return initBoard(el, [attrs.print, {
    boundingBox: [0, 7, 9, 0],
    axis: false,
    }], board => {
    board.create('arrow', [[1, 1], [3,5]], {
      name: `\\(\\vec{a}\\)`, label: {position: '0.45fr right'},
    });
    board.create('arrow', [[7, 6], [5, 2]], {
      name: `\\(-\\vec{a}\\)`, label: {position: '0.55fr left'},
    });
  });
};
render.difference = el => {
  return initBoard(el, [attrs.print, {
    boundingBox: [0, 9, 18, 0],
    axis: false,
    }], board => {
    const A = board.create('point', [9, 6]);
    const B = board.create('point', [17, 8]);
    const C = board.create('point', [1, 4]);
    const D = board.create('point', [14, 1]);
    board.create('arrow', [A, B], {
      name: `\\(\\vec{b}\\)`,
      label: {position: '0.5fr left', offset: [-5, 0]},
    });
    board.create('arrow', [A, C], {
      name: `\\(-\\vec{b}\\)`,
      label: {position: '0.5fr right', offset: [-10, -5]},
    });
    board.create('arrow', [D, A], {
      name: `\\(\\vec{a}\\)`,
      label: {position: '0.5fr right', offset: [5, 0]},
      dash: 2,
    });
    board.create('arrow', [D, C], {
      name: `\\(\\vec{a}-\\vec{b}\\)`,
      label: {position: '0.5fr left', offset: [0, 0]},
    });
  });
};
render.produit = el => {
  return initBoard(el, [attrs.print, {
    boundingBox: [0, 8, 18, 0],
    axis: false,
    }], board => {
    board.create('arrow', [[1, 2], [5, 4]], {
      name: `\\(\\vec{a}\\)`,
      label: {position: '0.5fr right', offset: [-5, 0]},
    });
    board.create('arrow', [[2, 4], [4, 5]], {
      name: `\\(\\frac{1}{2}\\vec{a}\\)`,
      label: {position: '0.5fr left', offset: [-10, -5]},
    });
    board.create('arrow', [[3, 1], [15, 7]], {
      name: `\\(3\\vec{a}\\)`,
      label: {position: '0.5fr left', offset: [5, 0]},
    });
    board.create('arrow', [[16, 5],[8, 1]], {
      name: `\\(-2\\vec{a}\\)`,
      label: {position: '0.5fr left', offset: [0, 0]},
    });
  });
};
</script>

## Exercices

### Exercice {num2}`exercice:1-vect-ex1`

````{list-grid} 4fr 3fr
- La figure ci-contre représente un hexagone régulier.

  {.lower-alpha-paren}
  1.  Exprimez les vecteurs $\vec{c}$, $\vec{d}$ et $\vec{e}$ par les vecteurs
      $\vec{a}$ et $\vec{b}$.
  2.  Exprimer les vecteurs $\vec{a}$, $\vec{b}$ et $\vec{c}$ par les vecteurs
      $\vec{d}$ et $\vec{e}$.
- ```{figure} images/hexagone.png
  :width: 60%
  ```
````

```{block} solution
{.lower-alpha-paren .columns-2}
1. $\vec{c}=-\vec{b}$, $\vec{d}=-\vec{a}$, $\vec{e}=\vec{b}-\vec{a}$
2. $\vec{a}=-\vec{d}$, $\vec{b}=\vec{e}-\vec{d}$, $\vec{c}=\vec{d}-\vec{e}$
```

### Exercice {num2}`exercice:1-vect-ex2`

Soient les vecteurs $\vec{a}$, $\vec{b}$, $\vec{c}$ et $\vec{d}$.
```{figure} images/operations.png
:width: 70%
```
Tracez les vecteurs suivants dans votre cahier en utilisant le quadrillage.

{.lower-alpha-paren .columns-3}
1. $\vec{a}+2\vec{b}$
2. $2\vec{a}-\vec{b}-\dfrac{1}{2}\vec{c}$
3. $\vec{a}-(\vec{b}-2\vec{d})$
4. $\vec{a}+2\vec{b}-\vec{c}$
5. $\vec{a}-(\vec{b}+\vec{d})$
6. $2\vec{c}+(\vec{a}-\vec{b})$
7. $\vec{b}-2(\vec{a}+\vec{0})$
8. $2\vec{c}-(\vec{a}-\vec{d})$

```{block} solution
{.lower-alpha-paren .columns-2}
1.  5 unités vers la gauche et 6 vers le bas
2.  13 unités vers la gauche et 6 vers le haut
3.  15 unités vers la gauche et 6 vers le haut
4.  11 unités vers la gauche et 10 vers le bas
5.  6 unités vers le haut.
6.  7 unités vers la droite et 14 vers le haut
7.  10 unités vers la droite et 8 vers le bas
8.  12 unités vers la droite et 6 vers le haut
```

### Exercice {num2}`exercice:1-vect-ex3`

Soient les vecteurs $\vec{b}$ et $\vec{c}$ de l'{numref}`exercice %s<exercice:1-vect-ex2>`,
tracez le vecteur $\vec{r}$ pour que

{.lower-alpha-paren .columns-2}
1. $\vec{b}+\vec{r}=\vec{c}$
2. $\vec{b}-\vec{r}=\vec{c}$

```{block} solution
Correction en commun.
```

### Exercice {num2}`exercice:1-vect-ex4`

Certains des vecteurs ci-dessous peuvent être représentés comme somme d'autres
vecteurs, par exemple $\vec{h}+\vec{a}=\vec{g}$. Déterminez au moins 5 autres
sommes (ou différences) possibles.

```{figure} images/sommes.png
:width: 70%
```

```{block} solution
{.lower-alpha-paren}
Quelques solutions possibles: $\vec{b}+\vec{e}=\vec{c}$, $\vec{c}+\vec{f}=\vec{j}$,
$\vec{a}+\vec{e}=\vec{i}$, $\vec{b}+\vec{f}=\vec{d}$, $\vec{k}+\vec{a}=\vec{d}$
```

### Exercice {num2}`exercice:1-vect-ex5`

Résolvez cet exercice en faisant un dessin à l'échelle.<br>
La direction propre des avions est souvent déviée par des vents forts. C'est
pour cela que la direction propre ne correspond pas à la direction réelle de
vol. À $1500\,m$ d'altitude un vent souffle parallèle au sol en direction du
nord-est avec une vitesse de $150\,km/h$. À ce moment-là, un avion vole à cette
même altitude. La vitesse propre de l'avion est de $450\,km/h$.

{.lower-alpha-paren}
1.  Déterminez la direction ainsi que la vitesse de vol réelle de l'avion si le
    fuselage de l'avion pointe en direction du nord.
2.  Déterminez la direction propre de l'avion pour avoir une direction réel de
    vol vers le nord.

```{block} solution
{.lower-alpha-paren .columns-2}
1. env. $566\,km/h$ et $11^{\circ} NE$
2. env. $13.5^{\circ} NO$
```

### Exercice {num2}`exercice:1-vect-ex6`

Un fleuve d'une largueur de $30$ m doit être traversé avec un petit bateau à
moteur. Le bateau possède une vitesse de $5$ m/s et le courant du fleuve est
$1$ m/s. Dans quelle direction doit naviguer le bateau pour traverser le fleuve
le plus directement (pour avoir une traversée de distance minimale).

```{block} solution
Le bateau doit naviger avec un angle de $101.5^{\circ}$ par rapport au sens du
courant.
```

{.page-break}
## Composantes d'un vecteur

`````{admonition} Définition
:class: note

````{list-grid} 1fr 1fr
- Le **vecteur position** $\overrightarrow{OP}$ d'un point $P(x_p;y_p)$ est le
  vecteur qui représente la translation de l'origine vers le point $P$. Le
  vecteur position correspondant, ainsi que tous les vecteurs de même longueur,
  de même direction et de même sens, s'écrit
  $\overrightarrow{OP}=\begin{pmatrix} x_p\\ y_p \end{pmatrix}$.

  $x_p$ et $y_p$ sont les **composantes** du vecteur $\overrightarrow{OP}$.
- ```{jsxgraph} vectPos
  :style: width: 90%; border: none;
  ```
````
`````

````{container} frame noprint
# Exemple {num2}`exemple`

Reprenons les vecteurs de l'{numref}`exemple%s<exemple:1-vect-1>`,
$\vec{v} = \begin{pmatrix} 3\\ 2\\ \end{pmatrix}$.

```{jsxgraph} vect1
:style: width: 50%; border: none;
```
````

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:1-vect-ex7>` et
{numref}`exercice %s<exercice:1-vect-ex8>`.
```

````{admonition} Théorème
:class: note
Soient deux points $A(a_1;a_2)$ et $B(b_1;b_2)$ alors

```{math}
:class: align-center
\overrightarrow{AB} = \begin{pmatrix} b_1-a_1 \\ b_2-a_2 \end{pmatrix}
```
````

`````{admonition} Démonstration
:class: attention, dropdown
````{list-grid} 1fr 1fr
-   $$\overrightarrow{AB} &= - \overrightarrow{OA} + \overrightarrow{OB} \\
     &= \overrightarrow{OB} - \overrightarrow{OA} \\
     &= \begin{pmatrix} b_1 \\ b_2 \end{pmatrix} - \begin{pmatrix}a_1 \\ a_2 \end{pmatrix} \\
     &= \begin{pmatrix} b_1-a_1 \\ b_2-a_2 \end{pmatrix}
     $$
-   ```{jsxgraph} vect5
    :style: width: 80%; border: none;
    ```
````
`````

````{container} frame noprint
# Exemple {num2}`exemple`

Soient trois points $A(4; -3)$, $B(0, 7)$ et $C(-5; 6)$.

$\overrightarrow{AB} = \begin{pmatrix} 0 \\ 7 \end{pmatrix} - \begin{pmatrix} 4 \\ -3 \end{pmatrix} = \begin{pmatrix} 0-4 \\ 7-(-3) \end{pmatrix} = \begin{pmatrix} -4 \\ 10 \end{pmatrix}$

$\overrightarrow{AC} = \begin{pmatrix} -5 \\ 6 \end{pmatrix} - \begin{pmatrix} 4 \\ -3 \end{pmatrix} = \begin{pmatrix} -5-4 \\ 6-(-3) \end{pmatrix} = \begin{pmatrix} -9 \\ 9 \end{pmatrix}$

$\overrightarrow{BC} = \begin{pmatrix} -5 \\ 6 \end{pmatrix} - \begin{pmatrix} 0 \\ 7 \end{pmatrix} = \begin{pmatrix} -5-0 \\ 6-7 \end{pmatrix} = \begin{pmatrix} -5 \\ -1 \end{pmatrix}$

$\overrightarrow{BA} = \begin{pmatrix} 4 \\ -3 \end{pmatrix} - \begin{pmatrix} 0 \\ 7 \end{pmatrix} = \begin{pmatrix} 4-0 \\ -3-7 \end{pmatrix} = \begin{pmatrix} 4 \\ -10 \end{pmatrix}$

Remarque: $\overrightarrow{AB} = -\overrightarrow{BA}$
````

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:1-vect-ex9>`.
```

````{admonition} Propriétés
:class: note
```{list-grid} 1fr 1fr
- # Somme de deux vecteurs
  $\vec{a} + \vec{b} = \begin{pmatrix} a_1\\ a_2\\ \end{pmatrix} + \begin{pmatrix} b_1\\ b_2\\ \end{pmatrix} = \begin{pmatrix} a_1 + b_1\\ a_2 + a_2\\ \end{pmatrix}$
- # Différence de deux vecteurs
  $\vec{a} - \vec{b} = \begin{pmatrix} a_1\\ a_2\\ \end{pmatrix} - \begin{pmatrix} b_1\\ b_2\\ \end{pmatrix} = \begin{pmatrix} a_1 - b_1\\ a_2 - a_2\\ \end{pmatrix}$
- # Vecteur opposé
  Si $\vec{a} = \begin{pmatrix} a_1\\ a_2\\ \end{pmatrix}$, alors $-\vec{a} = \begin{pmatrix} -a_1\\ -a_2\\ \end{pmatrix}$
- # Vecteur nul
  $\vec{0} = \begin{pmatrix} 0\\ 0\\ \end{pmatrix}$
```
# Produit d'un vecteur par un nombre réel $r$

$r \cdot \vec{a} =  r \cdot \begin{pmatrix} a_1\\ a_2\\ \end{pmatrix} = \begin{pmatrix} r \cdot a_1\\ r \cdot a_2\\ \end{pmatrix}$
````

````{container} frame noprint
# Exemple {num2}`exemple`

Soient $\vec{a} = \begin{pmatrix} 5\\ -7\\ \end{pmatrix}$,
$\vec{b} = \begin{pmatrix} -1\\ 4\\ \end{pmatrix}$ et $r = 3$.

- $\vec{a} + \vec{b} = \begin{pmatrix} 5\\ -7\\ \end{pmatrix} + \begin{pmatrix} -1\\ 4\\ \end{pmatrix} = \begin{pmatrix} 5 + (-1)\\ -7 + 4\\ \end{pmatrix} = \begin{pmatrix} 4\\ -3\\ \end{pmatrix}$

- $\vec{a} - \vec{b} = \begin{pmatrix} 5\\ -7\\ \end{pmatrix} - \begin{pmatrix} -1\\ 4\\ \end{pmatrix} = \begin{pmatrix} 5 - (-1)\\ -7 - 4\\ \end{pmatrix} = \begin{pmatrix} 5 + 1\\ -7 - 4\\ \end{pmatrix} =\begin{pmatrix} 6\\ -11\\ \end{pmatrix}$

- $-\vec{a} = \begin{pmatrix} -5\\ -(-7)\\ \end{pmatrix} = \begin{pmatrix} -5\\ 7\\ \end{pmatrix}$

- $r \cdot \vec{a} = 3 \cdot \begin{pmatrix} 5\\ -7\\ \end{pmatrix} = \begin{pmatrix} 3 \cdot 5\\ 3 \cdot (-7)\\ \end{pmatrix} = \begin{pmatrix} 15\\ -21\\ \end{pmatrix}$.
````

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:1-vect-ex10>`,
{numref}`exercice %s<exercice:1-vect-ex11>`,
{numref}`exercice %s<exercice:1-vect-ex12>` et
{numref}`exercice %s<exercice:1-vect-ex13>`.
```

`````{admonition} Définition
:class: note
Deux vecteurs $\vec{u}$ et $\vec{v}$ sont **colinéaires**, s'il existe un nombre
réel $k$ tel que $\vec{u}=k\cdot \vec{v}$.

Des vecteurs colinéaires ont la même direction, ils sont donc parallèles.
`````

````{container} frame noprint
# Exemple {num2}`exemple`

Soient $\vec{u} = \begin{pmatrix} 1\\ 3\\ \end{pmatrix}$,
$\vec{v} = \begin{pmatrix} 2\\ 6\\ \end{pmatrix}$ et
$\vec{w} = \begin{pmatrix} -1\\ 4\\ \end{pmatrix}$.

$\vec{u}$ et $\vec{v}$ sont colinéaires, car
$2 \cdot \begin{pmatrix} 1\\ 3\\ \end{pmatrix} = \begin{pmatrix} 2\\ 6\\ \end{pmatrix}$

$\vec{w}$ n'est pas colinéaires à $\vec{u}$:

Si c'était le cas, il existerait $k$, tel que
$\begin{pmatrix} 1\\ 3\\ \end{pmatrix} = k \cdot \begin{pmatrix} -1\\ 4\\ \end{pmatrix}$

En regardant les premières coordonnées: $1 = k \cdot (-1) \implies k = -1$<br>
En regardant les deuxièmes coordonnées: $3 = k \cdot 4 \implies k = \dfrac{3}{4}$<br>
Ce qui n'est pas possible.
````

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:1-vect-ex14>`.
```

````{admonition} Définition
:class: note
Soient les vecteurs $\vec{u}= \begin{pmatrix} u_1\\ u_2 \end{pmatrix}$ et
$\vec{v}= \begin{pmatrix} v_1\\ v_2 \end{pmatrix}$. Le **déterminant** de
$\vec{u}$ et $\vec{v}$ est le nombre réel

```{math}
:class: align-center
Det(\vec{u}, \vec{v}) = \begin{vmatrix} u_1 & v_1 \\ u_2 & v_2 \end{vmatrix} = u_1v_2 - u_2v_1
```
````

````{admonition} Théorème
:class: note
Soient deux vecteurs $\vec{u}$ et $\vec{v}$.

```{math}
:class: align-center
\vec{u} \text{ et } \vec{v} \text{ sont colinéaires } \iff Det(\vec{u}, \vec{v}) = 0
```
````

`````{container} frame noprint
# Exemple {num2}`exemple`

{.lower-alpha-paren}
1.  ````{list-grid} 1fr 1fr
    - Soient les vecteurs $\vec{u} = \begin{pmatrix} -3 \\2 \\ \end{pmatrix}$ et
      $\vec{v} = \begin{pmatrix} 6 \\-4 \\ \end{pmatrix}$.

      $$Det(\vec{u}, \vec{v}) &= \begin{vmatrix} -3 & 6 \\ 2 & -4 \end{vmatrix} \\
      &= -3 \cdot (-4) - 2 \cdot 6 = 12 - 12 = 0$$

      $\vec{u}$ et $\vec{v}$ sont colinéaires.
    - ```{jsxgraph} vect3
      :style: width: 80%; border: none;
      ```
    ````
2.  ````{list-grid} 1fr 1fr
    - Soient les vecteurs $\vec{u} = \begin{pmatrix} 1\\4 \\ \end{pmatrix}$ et
      $\vec{v} = \begin{pmatrix} 5 \\2 \\ \end{pmatrix}$.

      $$Det(\vec{u}, \vec{v}) &= \begin{vmatrix} 1 & 5 \\ 4 & 2 \end{vmatrix} \\
      &= 1 \cdot 2 - 4 \cdot 5 = 2 - 20 =  -18 \neq 0$$

      $\vec{u}$ et $\vec{v}$ ne sont pas colinéaires.
    - ```{jsxgraph} vect4
      :style: width: 80%; border: none;
      ```
    ````
`````

`````{container} frame
# Remarque

La notation des composantes d'un vecteur est toujours liée à une base du plan
(un couple de vecteurs non colinéaires). La base utilisée habituellement dans
le plan est composée des vecteurs:

```{math}
:class: align-center
\vec{e_1} = \begin{pmatrix} 1 \\0 \\ \end{pmatrix} \text { et }
\vec{e_2} = \begin{pmatrix} 0 \\1 \\ \end{pmatrix}
```

Soit $\vec{v} = 3 \cdot \vec{e_1} + 2 \cdot \vec{e_2} = \begin{pmatrix} 3\\ 2\\ \end{pmatrix}$.

````{list-grid} 1fr 1fr
- # Base du plan
  ```{jsxgraph} exBase1
  :style: width: 70%; border: none;
  ```
- # Base orthonormée du plan
  ```{jsxgraph} exBase2
  :style: width: 70%; border: none;
  ```
````
`````

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:1-vect-ex15>`,
{numref}`exercice %s<exercice:1-vect-ex16>`,
{numref}`exercice %s<exercice:1-vect-ex17>`,
{numref}`exercice %s<exercice:1-vect-ex18>` et
{numref}`exercice %s<exercice:1-vect-ex19>`.
```


<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
const battrs = [attrs.screen, {
  boundingBox: [-5, 5, 4, -2],
  pan: {enabled: false}, zoom: {enabled: false}, showFullscreen: true,
  defaults: {arrow: {highlight: true,fixed: false},},
  }];
render.vectPos = el => {
  return initBoard(el, [attrs.print, {
      boundingBox: [-0.5, 3.5, 5.5, -0.5],
      defaultAxes: {
        x: {ticks: {
          drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0
        }},
        y: {ticks: {
          drawLabels: false,insertTicks: false, ticksDistance: 1, minorTicks: 0
        }},
      },
    }], board => {
    const x = 4;
    const y = 3;
    const O = board.create('point', [0, 0], {
      name: `\\(O\\)`, withLabel: true, label: {offset: [-20, 0]},
    });
    const P = board.create('point', [x, y], {
      name: `\\(P(x_p; y_p)\\)`, withLabel: true, label: {offset: [0, 10]},
    });
    board.create('arrow', [O, P], {
      name: `\\(\\overrightarrow{OP}\\)`,
      label: {position: '0.5fr left', offset: [0, 0]},
    });
    const xp = board.create('point', [x, 0], {
      name: `\\(x_p\\)`, withLabel: true,
      label: {offset: [-2, -2], anchorX: 'middle', anchorY: 'top',},
    });
    const yp =board.create('point', [0, y], {
      name: `\\(y_p\\)`, withLabel: true,
      label: {offset: [-10, 0], anchorY: 'middle', anchorX: 'right',},
    });
    board.create('segment', [P, xp], {dash: 2,});
    board.create('segment', [P, yp], {dash: 2,});
  });
};
render.vect1 = el => {
  return initBoard(el, battrs, board => {
    board.create('arrow', [[0, 0], [3,2]], {name: `\\(\\vec{v}\\)`});
    board.create('arrow', [[-4,-1], [-1,1]], {name: `\\(\\vec{v}\\)`});
    board.create('arrow', [[-5, 1], [-2,3]], {name: `\\(\\vec{v}\\)`});
    board.create('arrow', [[-2,2], [1,4]], {name: `\\(\\vec{v}\\)`});
  });
};
render.vect3 = el => {
  return initBoard(el, [attrs.print, {boundingBox: [-4, 3, 7, -5],
    }], board => {
    board.create('arrow', [[0, 0], [-3,2]], {
      name: `\\(\\vec{u}\\)`, label: {position: '0.45fr right', offset: [0, -5]},
    });
    board.create('arrow', [[0,0], [6,-4]], {
      name: `\\(\\vec{v}\\)`, label: {position: '0.45fr right', offset: [0, -5]},
    });
  });
};
render.vect4 = el => {
  return initBoard(el, [attrs.print, {boundingBox: [-2, 5, 7, -1],
    }], board => {
    board.create('arrow', [[0, 0], [1,4]], {
      name: `\\(\\vec{u}\\)`, label: {position: '0.5fr right'},
    });
    board.create('arrow', [[0,0], [5,2]], {
      name: `\\(\\vec{v}\\)`, label: {position: '0.5fr right'},
    });
  });
};
render.vect5 = el => {
  return initBoard(el, [attrs.print, {boundingBox: [-2, 4, 5, -1],
    axis: true,
    defaultAxes: {
      x: {
        withLabel: false,
        ticks: {
          drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0,
        },
      },
      y: {
        withLabel: false,
        ticks: {
          drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0,
        },
      },
    },
    }], board => {
    const O = board.create('point', [0, 0], {
      name: `\\(O\\)`, withLabel: true,
      label: {anchorX: 'right', anchorY: 'top', offset: [-5, -5]},
    });
    const A = board.create('point', [4, 1], {
      name: `\\(A\\)`, withLabel: true,
      label: {anchorY: 'middle', offset: [0, 0]},
    });
    const B = board.create('point', [-1, 3], {
      name: `\\(B\\)`, withLabel: true,
      label: {anchorX: 'middle', anchorY: 'bottom', offset: [0, 0]},
    });
    board.create('arrow', [O, A], {
      name: `\\(\\overrightarrow{OA}\\)`,
      label: {position: '0.45fr left', offset: [0, -10]},
      dash: 2,
    });
    board.create('arrow', [O, B], {
      name: `\\(\\overrightarrow{OB}\\)`,
      label: {position: '0.45fr left', offset: [-5, 0]},
      dash: 2,
    });
    board.create('arrow', [A, B], {
      name: `\\(\\overrightarrow{AB}\\)`,
      label: {position: '0.5fr right', offset: [-10, -5]},
    });
  });
};
render.exBase1 = el => {
  return initBoard(el, [attrs.print, {boundingBox: [-2, 4, 4, -2],
    axis: false, grid: false,
      defaults: {
        parallel: {strokeOpacity: 0.1},
      },
    }],  board => {
    const incl = 6;
    const Ox = board.create('axis', [[0, 0], [incl, 1]], {
      ticks: {
        drawLabels: false, insertTicks: false, ticksDistance: 0, minorTicks: 0,
      },
    });
    const Oy = board.create('axis', [[0, 0], [1, incl]], {
      ticks: {
        drawLabels: false, insertTicks: false, ticksDistance: 0, minorTicks: 0},
    });
    const alpha = Math.atan(1/incl);
    const beta = Math.PI/2 - alpha;
    const a = 1;
    const b = 1;
    const e1 = [a * Math.cos(alpha), a * Math.sin(alpha)];
    const e2 = [b * Math.cos(beta), b * Math.sin(beta)];

    for (let i = -3; i < 5; i ++) {
      board.create('parallel', [Ox, [e1[0] + i * e2[0], e1[1] + i * e2[1]]]);
      board.create('parallel', [Oy, [i * e1[0] + e2[0], i * e1[1] +e2[1]]]);
    }

    board.create('arrow', [[0, 0], [e1[0],e1[1]]], {
      name: `\\(\\vec{e_1}\\)`,
      label: {position: '0.4fr right', offset: [0, -3]},
    });
    board.create('arrow', [[0,0], [e2[0], e2[1]]], {
      name: `\\(\\vec{e_2}\\)`, label: {offset: [-3, 0]},
    });
    board.create('arrow', [[0,0], [3*e1[0]+2*e2[0], 3*e1[1]+2*e2[1]]], {
      name: `\\(\\vec{v}\\)`,
    });
  });
};
render.exBase2 = el => {
  return initBoard(el, [attrs.print, {boundingBox: [-2, 4, 4, -2],
    defaultAxes: {
      x: {
        withLabel: false,
        ticks: {
          drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0,
        },
      },
      y: {
        withLabel: false,
        ticks: {
          drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0,
        },
      },
    },
  }], board => {
    board.create('arrow', [[0, 0], [1,0]], {
      name: `\\(\\vec{e_1}\\)`,
      label: {position: '0.5fr right', offset: [0, -3]},
    });
    board.create('arrow', [[0,0], [0,1]], {
      name: `\\(\\vec{e_2}\\)`, label: {offset: [-3, 0]},
    });
    board.create('arrow', [[0,0], [3,2]], {name: `\\(\\vec{v}\\)`});
  });
};
</script>

{.page-break}
## Exercices

### Exercice {num2}`exercice:1-vect-ex7`

Tracez trois représentants des vecteurs suivants dans un système d'axes.

{.lower-alpha-paren .columns-3}
1. $\vec{a} = \begin{pmatrix} 4 \\4 \\ \end{pmatrix}$
2. $\vec{b} = \begin{pmatrix} 2 \\-3 \\ \end{pmatrix}$
3. $\vec{c} = \begin{pmatrix} -2 \\-5 \\ \end{pmatrix}$

```{block} solution
{.lower-alpha-paren}
Contrôle individuel.
```

### Exercice {num2}`exercice:1-vect-ex8`

Tracez les points $A(2;-3)$, $B(1;4)$ et $C(-1;-2)$ dans un système d'axes et
déterminez les composantes des vecteurs suivants.

{.lower-alpha-paren .columns-4}
1. $\overrightarrow{AB}$
2. $\overrightarrow{BC}$
3. $\overrightarrow{CA}$
4. $\overrightarrow{BA}$

```{block} solution
{.lower-alpha-paren .columns-3}
1. $\overrightarrow{AB}= \begin{pmatrix} -1\\ 7\\ \end{pmatrix}$
2. $\overrightarrow{BC}= \begin{pmatrix} -2\\ -6\\ \end{pmatrix}$
3. $\overrightarrow{CA}= \begin{pmatrix} 3\\ -1\\ \end{pmatrix}$
4. $\overrightarrow{BA}= \begin{pmatrix} 1\\ -7\\ \end{pmatrix}$
```

### Exercice {num2}`exercice:1-vect-ex9`

Déterminez, par calcul, les composantes du vecteur $\overrightarrow{AB}$.

{.lower-alpha-paren .columns-2}
1. $A(6;-2)$ et $B(1;5)$
2. $A(2;7)$ et $B(-3;-3)$
3. $A(-4;1)$ et $B(5;5)$
4. $A(4.5;6.5)$ et $B(10.5;5.5)$

```{block} solution
{.lower-alpha-paren .columns-2}
1. $\overrightarrow{AB}=\begin{pmatrix} -5\\ 7\\ \end{pmatrix}$
2. $\overrightarrow{AB}=\begin{pmatrix} -5\\ -10\\ \end{pmatrix}$
3. $\overrightarrow{AB}=\begin{pmatrix} 9\\ 4\\ \end{pmatrix}$
4. $\overrightarrow{AB}=\begin{pmatrix} 6\\ -1\\ \end{pmatrix}$
```

### Exercice {num2}`exercice:1-vect-ex10`

Soient les vecteurs $\vec{a}=\begin{pmatrix} 4.5\\ -3\\ \end{pmatrix}$,
$\vec{b}=\begin{pmatrix} -7\\ 6\\ \end{pmatrix}$ et
$\vec{c}=\begin{pmatrix} 1\\ 2\\ \end{pmatrix}$, déterminez les vecteurs
suivants:

{.lower-alpha-paren .columns-3}
1.  $\vec{a}+3\vec{c}=$
2.  $\vec{c}-4\vec{a}=$
3.  $\vec{a}+\vec{c}+\vec{b}=$
4.  $5\vec{b}+3\vec{a}=$
5.  $\vec{a}-\vec{a}=$
6.  $6\vec{a}-3\vec{c}+\vec{b}=$

```{block} solution
{.lower-alpha-paren .columns-6}
1. $\begin{pmatrix} 7.5\\ 3\\ \end{pmatrix}$
2. $\begin{pmatrix} -17\\ 14\\ \end{pmatrix}$
3. $\begin{pmatrix} -1.5\\ 5\\ \end{pmatrix}$
4. $\begin{pmatrix} -21.5\\ 21\\ \end{pmatrix}$
5. $\begin{pmatrix} 0\\ 0\\ \end{pmatrix}$
6. $\begin{pmatrix} 17\\ -18\\ \end{pmatrix}$
```

### Exercice {num2}`exercice:1-vect-ex11`

Soit la translation donnée par le vecteur
$\vec{t}=\begin{pmatrix} 4 \\-1 \\ \end{pmatrix}$ et le quadrilatère $ABCD$ avec
les sommets $A(4;3)$, $B(-5;1)$, $C(-3;-5)$ et $D(3;-5)$.

{.lower-alpha-paren}
1.  Déterminez, par calcul, les sommets de l'image $A'B'C'D'$ du quadrilatère
    $ABCD$ par la translation $\vec{t}$.
2. Contrôler votre résultat en traçant le quadrilatère $ABCD$ et son image
    $A'B'C'D'$ obtenue par la translation $\vec{t}$.

```{block} solution
{.lower-alpha-paren .columns-2}
1. $A'(8;2)$, $B'(-1;0)$, $C'(1;-6)$ et $D'(7;-6)$
2. Contrôle individuel.
```

{.avoid-break-inside}
### Exercice {num2}`exercice:1-vect-ex12`

Une translation déplace le triangle $ABC$ vers le triangle $A'B'C'$. Les points
$A(0;-2)$, $B(4;0)$, $C(3;3)$ et $A'(-5;2)$ sont donnés.

{.lower-alpha-paren}
1.  Déterminez, par calcul, le vecteur de translation $\vec{t}$.
2.  Déterminez, par calcul, les coordonnées de $B'$ et $C'$.


```{block} solution
{.lower-alpha-paren .columns-2}
1. $\vec{t}=\begin{pmatrix} -5\\ 4\\ \end{pmatrix}$
2. $B'(-1;4)$ et $C'(-2;7)$.
```

### Exercice {num2}`exercice:1-vect-ex13`

Dans un parallélogramme $ABCD$ sont donnés les points $A$, $B$ et $C$.
Déterminez le point $D$ ainsi que le point d'intersection des diagonales $E$.

{.lower-alpha-paren}
1. $A(-2;-5)$, $B(3;-1)$ et $C(0;4)$
2. $A(-4;-4)$, $B(4;-2)$ et $C(6;7)$


```{block} solution
{.lower-alpha-paren .columns-2}
1. $D(-5;0)$ et $E(-1;-0.5)$
2. $D(-2;5)$ et $E(1;1.5)$
```

### Exercice {num2}`exercice:1-vect-ex14`

Déterminez si les vecteurs sont colinéaires, c'est-à-dire, trouvez $k$ tel
que $\vec{u} = k \cdot \vec{v}$.

{.lower-alpha-paren .columns-2}
1.  $\vec{u} = \begin{pmatrix} 3\\ 9\\ \end{pmatrix}$ et
    $\vec{v} = \begin{pmatrix} -1\\ -3\\ \end{pmatrix}$
2.  $\vec{u} = \begin{pmatrix} 2\\ -1\\ \end{pmatrix}$ et
    $\vec{v} = \begin{pmatrix} 1\\ -2\\ \end{pmatrix}$

```{block} solution
{.lower-alpha-paren .columns-2}
1. colinéaires
2. non colinéaires
```

### Exercice {num2}`exercice:1-vect-ex15`

Calculez le déterminant pou déterminer si les vecteurs suivants sont
colinéaires.

```{list-grid} 1fr 1fr 1fr
- $\vec{a} = \begin{pmatrix} \frac{21}{2}\\ -15 \end{pmatrix}$
- $\vec{b} = \begin{pmatrix} -\frac{7}{12}\\ \frac{5}{6} \end{pmatrix}$
- $\vec{c} = \begin{pmatrix} \frac{8}{3}\\ -4 \end{pmatrix}$
```


```{block} solution
$\vec{a}$ et $\vec{b}$ sont colinéaires.
```

### Exercice {num2}`exercice:1-vect-ex16`

Déterminez parmi les vecteurs ci-dessous ceux qui sont colinéaires.

```{list-grid} 1fr 1fr 1fr 1fr
- $\vec{f}=\begin{pmatrix} 1\\ 3\\ \end{pmatrix}$
- $\vec{m}=\begin{pmatrix} 6\\ -4\\ \end{pmatrix}$
- $\vec{g}=\begin{pmatrix} 0\\ -1\\ \end{pmatrix}$
- $\vec{n}=\begin{pmatrix} 1\\ -\frac{3}{2}\\ \end{pmatrix}$
- $\vec{h}=\begin{pmatrix} -2\\ 3\\ \end{pmatrix}$
- $\vec{o}=\begin{pmatrix} -\frac{1}{9}\\ -\frac{1}{3}\\ \end{pmatrix}$
- $\vec{l}=\begin{pmatrix} 2\\ 6\\ \end{pmatrix}$
- $\vec{p}=\begin{pmatrix} 0\\ \frac{2}{3}\\ \end{pmatrix}$
```

```{block} solution
$\vec{f}$, $\vec{l}$ et $\vec{o}$ sont colinéaires.<br>
$\vec{p}$ et $\vec{g}$ sont colinéaires.<br>
$\vec{h}$ et $\vec{n}$ sont colinéaires.
```

### Exercice {num2}`exercice:1-vect-ex17`

Les vecteurs suivants sont donnés:

```{list-grid} 1fr 1fr 1fr 1fr
- $\vec{v_1}=\begin{pmatrix} -1\\ 3\\ \end{pmatrix}$
- $\vec{v_2}=\begin{pmatrix} 5\\ 3\\ \end{pmatrix}$
- $\vec{v_3}=\begin{pmatrix} 0\\ -2\\ \end{pmatrix}$ et
- $\vec{v_4}=\begin{pmatrix} 3\\ 4\\ \end{pmatrix}$.
```

Isolez le vecteur $\vec{v}$ dans les équations suivantes et déterminez ses
composantes.

{.lower-alpha-paren .columns-2}
1. $\vec{v}+2\vec{v_2}-5\vec{v_1}=\vec{0}$
2. $\frac{5}{3}\vec{v}+\frac{3}{2}\vec{v_4}=\vec{v_3}-2\vec{v_2}$

```{block} solution
{.lower-alpha-paren .columns-2}
1. $\vec{v}=\begin{pmatrix} -15\\ 9\\ \end{pmatrix}$
2. $\vec{v}=\begin{pmatrix} -\frac{87}{10}\\ -\frac{42}{5}\\ \end{pmatrix}$
```

### Exercice {num2}`exercice:1-vect-ex18`

{.lower-alpha-paren}
1. Représentez les vecteurs suivants, dont les composantes sont données
    relativement à la base $B = (\vec{e_1}, \vec{e_2})$.

    ```{list-grid} 1fr 1fr 1fr 1fr
    - $\vec{a}=\begin{pmatrix} 2\\ 0\\ \end{pmatrix}$
    - $\vec{b}=\begin{pmatrix} 1\\ 3\\ \end{pmatrix}$
    - $\vec{c}=\begin{pmatrix} -2\\ -1\\ \end{pmatrix}$
    - $\vec{d}=\begin{pmatrix} 0\\ -3\\ \end{pmatrix}$
    ```
2. Représentez
    $\vec{v} = \vec{d} - \vec{c}$ et  $\vec{w}= \dfrac{3}{2}\vec{a} + \dfrac{1}{3}\vec{d}$.


```{figure} images/base.png
:width: 70%
```

```{block} solution
{.lower-alpha-paren .columns-2}
1. Comparez avec votre voisin.
2. $\vec{v}=\begin{pmatrix} 2\\ -2\\ \end{pmatrix}$
   $\vec{w}=\begin{pmatrix} 3\\ -1\\ \end{pmatrix}$
```

### Exercice {num2}`exercice:1-vect-ex19`

Les points $P$, $Q$ et $R$ ci-dessous sont-ils alignés?

{.lower-alpha-paren .columns-2}
1. $P(5;2)$, $Q(6;-3)$ et $R(7;8)$
2. $P(5;-6)$, $Q(3;8)$ et $R(-1;36)$


```{block} solution
{.lower-alpha-paren .columns-2}
1. non
2. oui
```


{.page-break}
## Norme d'un vecteur

```{admonition} Définition
:class: note
La longueur d'un vecteur $\vec{v}$ est appelée la **norme** du vecteur
$\vec{v}$, notée $\|\vec{v}\|$.
```

````{admonition} Théorème
:class: note
Soit $\vec{v} = \begin{pmatrix} v_1\\ v_2\\ \end{pmatrix}$.
Dans un repère orthonormé,

```{math}
:class: align-center
\| \vec{v} \| = \sqrt{v_1^2 + v_2^2}
```
````

```{container} frame noprint
# Exemple {num2}`exemple`

Soient les vecteurs $\vec{u} = \begin{pmatrix} 3\\ 5\\ \end{pmatrix}$,
$\vec{v} = \begin{pmatrix} -4\\ 7\\ \end{pmatrix}$ et
$\vec{w} = \begin{pmatrix} -5\\ 0\\ \end{pmatrix}$

$\| \vec{u} \| = \sqrt{3^2 + 5^2} = \sqrt{9 + 25} = \sqrt{34} \simeq 5.8$

$\| \vec{v} \| = \sqrt{(-4)^2 + 7^2} = \sqrt{16 + 49} = \sqrt{65} \simeq 8.1$

$\| \vec{w} \| = \sqrt{(-5)^2 + 0^2} = \sqrt{25} = 5$
```

```{admonition} Définition
:class: note
Un **vecteur unitaire** est un vecteur de norme 1.
```

```{container} frame noprint
# Exemple {num2}`exemple`

{.lower-alpha-paren}
1.  Soient les vecteur $\vec{u} = \begin{pmatrix} 1\\ 0\\ \end{pmatrix}$,
    $\vec{v} = \begin{pmatrix} \frac{1}{2}\\ \frac{\sqrt{3}}{2}\\ \end{pmatrix}$
    et $\vec{w} = \begin{pmatrix} 3\\ 4\\ \end{pmatrix}$, lesquels sont unitaires?

    $\vec{u}$ est un vecteur unitaire: $\| \vec{u} \| = \sqrt{1^2 + 0^2} = \sqrt{1} = 1$

    $\vec{v}$ est un vecteur unitaire: $\|\vec{v}\| = \sqrt{\left(\frac{1}{2}\right)^2 + \left(\frac{\sqrt{3}}{2}\right)^2} = \sqrt{\dfrac{1}{4} + \dfrac{3}{4}} = \sqrt{\dfrac{4}{4}} = \sqrt{1} = 1$

    $\vec{w}$ n'est pas un vecteur unitaire: $\|\vec{w}\| = \sqrt{3^2 + (-4)^2} = \sqrt{9 + 16} = \sqrt{25} = 5 \neq 1$
2.  Comment rendre $\vec{w}$ unitaire?

    Il suffit de diviser chacune des composantes par sa norme.

    $\vec{w}_{\text{unitaire}} = \dfrac{1}{\|\vec{w}\|} \cdot \vec{w}= \dfrac{1}{5} \cdot \begin{pmatrix} 3\\ -4\\ \end{pmatrix}= \begin{pmatrix} \frac{3}{5}\\ -\frac{4}{5}\\ \end{pmatrix}$

    Vérification:<br>
    $\|\vec{w}_{\text{unitaire}}\| = \sqrt{\left(\dfrac{3}{5}\right)^2 + \left(-\dfrac{4}{5}\right)^2} = \sqrt{\dfrac{9}{25} + \dfrac{16}{25}} = \sqrt{\dfrac{25}{25}}= \sqrt{1} = 1$
```

````{admonition} Théorème
:class: note
La distance entre deux points $A(x_A; y_A)$ et $B(x_B, y_B)$, notée $\delta(A, B)$ est la norme de $\overrightarrow{AB}$:

```{math}
:class: align-center
\delta(A, B) = \| \overrightarrow{AB} \| = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2}
```
````

```{container} frame noprint
# Exemple {num2}`exemple`

Soient deux points $A(5; -6)$ et $B(7; 1)$.

$\delta(A, B) = \sqrt{(7-5)^2 + (1 - (-6))^2} = \sqrt{2^2 + 7^2} = \sqrt{4 + 49} = \sqrt{53} \simeq 7.3$
```

````{admonition} Théorème
:class: note
Le milieu du segment $AB$, noté $M$ est:

```{math}
:class: align-center
M(\dfrac{x_A + x_B}{2};\dfrac{y_A + y_B}{2})
```
````

`````{admonition} Démonstration
:class: attention, dropdown
````{list-grid} 1fr 1fr
-   $$\overrightarrow{OM} &= \overrightarrow{OA} + \dfrac{1}{2}\overrightarrow{AB} \\
     &= \begin{pmatrix} x_A \\ y_A \end{pmatrix} + \dfrac{1}{2}\begin{pmatrix} x_B - x_A \\ y_B - y_A \end{pmatrix}  \\
     &= \begin{pmatrix} x_A + \dfrac{x_B - x_A}{2} \\ y_A + \dfrac{y_B - y_A}{2} \end{pmatrix}\\
     &= \begin{pmatrix} \dfrac{2x_A + x_B - x_A}{2} \\  \dfrac{2y_A + y_B - y_A}{2} \end{pmatrix}\\
     &= \begin{pmatrix} \dfrac{x_A + x_B}{2} \\  \dfrac{y_A + y_B}{2} \end{pmatrix}\\
     $$
-   ```{jsxgraph} vect6
    :style: width: 80%; border: none;
    ```
````
`````

```{container} frame noprint
# Exemple {num2}`exemple`

Soient deux points $A(3; 7)$ et $B(-4; 5)$.

$M = \left (\dfrac{3 + (-4)}{2}; \dfrac{7 + 5}{2} \right) = (-\frac{1}{2}; 6)$
```

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
const battrs = [attrs.print, {
  boundingBox: [-2, 5, 5, -1],
  axis: false,
  pan: {enabled: false}, zoom: {enabled: false}, showFullscreen: true,
  defaults: {arrow: {highlight: true,fixed: false},},
  }];
render.vect6 = el => {
  return initBoard(el, battrs, board => {
    const O = board.create('point', [0, 0], {
      name: `\\(O\\)`, withLabel: true,
      label: {anchorX: 'right', anchorY: 'top', offset: [-5, -5]},
    });
    const A = board.create('point', [4, 1], {
      name: `\\(A\\)`, withLabel: true,
      label: {anchorY: 'middle', offset: [0, 0]},
    });
    const B = board.create('point', [-1, 3], {
      name: `\\(B\\)`, withLabel: true,
      label: {anchorX: 'middle', anchorY: 'bottom', offset: [0, 0]},
    });
    const D = board.create('point', [3, 4]);
    const M = board.create('point', [1.5, 2], {
      name: `\\(M\\)`, withLabel: true,
      label: {anchorX: 'middle', anchorY: 'bottom', offset: [0, 0]},
    });
    board.create('arrow', [O, A], {
      name: `\\(\\overrightarrow{OA}\\)`,
      label: {position: '0.45fr right', offset: [0, 0]},
    });
    board.create('arrow', [O, B], {
      name: `\\(\\overrightarrow{OB}\\)`,
      label: {position: '0.45fr left', offset: [-5, 0]},
    });
    board.create('arrow', [O, M], {
      name: `\\(\\overrightarrow{OM}\\)`,
      label: {position: '0.5fr left', offset: [0, 0]},
    });
    board.create('segment', [A, B], {dash: 2});
    board.create('segment', [A, D], {dash: 2});
    board.create('segment', [B, D], {dash: 2});
  });
};

</script>

<!--
````{admonition} Définition
:class: note
Soient les vecteurs $\vec{u}= \begin{pmatrix} u_1\\ u_2 \end{pmatrix}$ et
$\vec{v}= \begin{pmatrix} v_1\\ v_2 \end{pmatrix}$. Le **déterminant** de
$\vec{u}$ et $\vec{v}$ est le nombre réel

```{math}
:class: align-center
Det(\vec{u}, \vec{v}) = \begin{vmatrix} u_1 & v_1 \\ u_2 & v_2 \end{vmatrix} = u_1v_2 - u_2v_1
```
````

````{admonition} Théorème
:class: note
Soient deux vecteurs $\vec{u}$ et $\vec{v}$.

```{math}
:class: align-center
 \vec{u} \text{ et } \vec{v} \text{ sont colinéaires } \iff Det(\vec{u}, \vec{v}) = 0
```
````

`````{container} frame noprint
# Exemple {num2}`exemple`

{.lower-alpha-paren}
1.  ````{list-grid} 1fr 1fr
    - Soient les vecteurs $\vec{u} = \begin{pmatrix} -3 \\2 \\ \end{pmatrix}$ et
      $\vec{v} = \begin{pmatrix} 6 \\-4 \\ \end{pmatrix}$.

      $$Det(\vec{u}, \vec{v}) &= \begin{vmatrix} -3 & 6 \\ 2 & -4 \end{vmatrix} \\
      &= -3 \cdot (-4) - 2 \cdot 6 = 12 - 12 = 0$$

      $\vec{u}$ et $\vec{v}$ sont colinéaires.
    - ```{jsxgraph} vecteurs3
      :style: width: 80%;
      ```
    ````
2.  ````{list-grid} 1fr 1fr
    - Soient les vecteurs $\vec{u} = \begin{pmatrix} 1\\4 \\ \end{pmatrix}$ et
      $\vec{v} = \begin{pmatrix} 5 \\2 \\ \end{pmatrix}$.

      $$Det(\vec{u}, \vec{v}) &= \begin{vmatrix} 1 & 5 \\ 4 & 2 \end{vmatrix} \\
      &= 1 \cdot 2 - 4 \cdot 5 = 2 - 20 =  -18 \neq 0$$

      $\vec{u}$ et $\vec{v}$ ne sont pas colinéaires.
    - ```{jsxgraph} vecteurs4
      :style: width: 80%;
      ```
    ````
`````

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-vect-ex1>`
```

```{admonition} Définition
:class: note
Un couple $(\vec{e_1}; \vec{e_2})$ constitué des vecteurs non colinéaires
$\vec{e_1}$ et $\vec{e_2}$ est appelé une **base** du plan vectoriel.
La base est dite **orthonormée** si les vecteurs $\vec{e_1}$ et $\vec{e_2}$ sont
orthogonaux et ont la même norme.

Un repère du plan est un couple $(O,\vec{e_1},\vec{e_2})$, où $O$ est un point
et $(\vec{e_1}; \vec{e_2})$ une base.
Le repère est dit **orthonormé** si la base est orthonormée.
```

````{admonition} Définition
:class: note
Tout vecteur $\vec{v}$ du plan peut être décomposé en deux **composantes**
par rapport à la base $(\vec{e_1};\vec{e_2})$.

```{math}
:class: align-center
\vec{v} = a \cdot \vec{e_1} + b \cdot \vec{e_2} = \begin{pmatrix} a\\ b\\ \end{pmatrix}
```
où $a$ et $b$ sont des nombres réels.
````

`````{container} frame
### Exemple {num2}`exemple`

$\vec{v} = 3 \cdot \vec{e_1} + 2 \cdot \vec{e_2} = \begin{pmatrix} 3\\ 2\\ \end{pmatrix}$

````{list-grid} 1fr 1fr
- # Base du plan
  ```{jsxgraph} base
  :style: width: 80%;
  ```
- # Base orthonormée du plan
  ```{jsxgraph} baseOrthonormée
  :style: width: 80%;
  ```
````
`````

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
const battrs = [attrs.screen, attrs.nonInteractive, {
  boundingBox: [-2, 4, 4, -2],
  pan: {enabled: false}, zoom: {enabled: false}, showFullscreen: true,
  axis: false, grid: false,
  defaults: {
    parallel: {strokeOpacity: 0.1},
  },
}];
render.base = el => {
  return initBoard(el, battrs, board => {
    const incl = 6;
    const Ox = board.create('axis', [[0, 0], [incl, 1]], {
      ticks: {
        drawLabels: false, insertTicks: false, ticksDistance: 0, minorTicks: 0,
      },
    });
    const Oy = board.create('axis', [[0, 0], [1, incl]], {
      ticks: {
        drawLabels: false, insertTicks: false, ticksDistance: 0, minorTicks: 0},
    });
    const alpha = Math.atan(1/incl);
    const beta = Math.PI/2 - alpha;
    const a = 1;
    const b = 1;
    const e1 = [a * Math.cos(alpha), a * Math.sin(alpha)];
    const e2 = [b * Math.cos(beta), b * Math.sin(beta)];

    for (let i = -3; i < 5; i ++) {
      board.create('parallel', [Ox, [e1[0] + i * e2[0], e1[1] + i * e2[1]]]);
      board.create('parallel', [Oy, [i * e1[0] + e2[0], i * e1[1] +e2[1]]]);
    }

    board.create('arrow', [[0, 0], [e1[0],e1[1]]], {
      name: `\\(\\vec{e_1}\\)`,
      label: {position: '0.4fr right', offset: [0, -3]},
    });
    board.create('arrow', [[0,0], [e2[0], e2[1]]], {
      name: `\\(\\vec{e_2}\\)`, label: {offset: [-3, 0]},
    });
    board.create('arrow', [[0,0], [3*e1[0]+2*e2[0], 3*e1[1]+2*e2[1]]], {
      name: `\\(\\vec{v}\\)`,
    });
  });
};
</script>

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
const battrs = [attrs.screen, attrs.nonInteractive, {
  boundingBox: [-2, 4, 4, -2],
  pan: {enabled: false}, zoom: {enabled: false}, showFullscreen: true,
  defaultAxes: {
    x: {
      withLabel: false,
      ticks: {
        drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0,
      },
    },
    y: {
      withLabel: false,
      ticks: {
        drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0,
      },
    },
  },
  defaults: {
  },
}];
render.baseOrthonormée = el => {
  return initBoard(el, battrs, board => {
    board.create('arrow', [[0, 0], [1,0]], {
      name: `\\(\\vec{e_1}\\)`,
      label: {position: '0.5fr right', offset: [0, -3]},
    });
    board.create('arrow', [[0,0], [0,1]], {
      name: `\\(\\vec{e_2}\\)`, label: {offset: [-3, 0]},
    });
    board.create('arrow', [[0,0], [3,2]], {name: `\\(\\vec{v}\\)`});
  });
};
</script>

````{admonition} Théorème
:class: note
Soient un repère $(O;\vec{e_1};\vec{e_2})$ du plan et deux points $A(a_1;a_2)$
et $B(b_1;b_2)$. Les composantes du vecteur $\overrightarrow{AB}$ sont

```{math}
:class: align-center
\overrightarrow{AB} = \overrightarrow{OB} - \overrightarrow{OA} =
\begin{pmatrix} b_1\\ b_2\\ \end{pmatrix} - \begin{pmatrix} a_1\\ a_2\\ \end{pmatrix} &= \begin{pmatrix} b_1 - a_1\\ b_2 - a_2\\ \end{pmatrix}\\
```
````

`````{container} frame noprint
# Exemple {num2}`exemple`

````{list-grid} 1fr 1fr
- Soient les points $A(4;1)$ et $B(-2;3)$.

  Les composantes des vecteurs positions de $A$ et $B$ sont:

  $\overrightarrow{OA} = \begin{pmatrix} 4\\ 1\\ \end{pmatrix}$ et
  $\overrightarrow{OB} = \begin{pmatrix} -2\\ 3\\ \end{pmatrix}$

  Les composantes du vecteur $AB$ sont:
  $$\overrightarrow{AB} &= \overrightarrow{OB} - \overrightarrow{OA}\\
   &= \begin{pmatrix} -2\\ 3\\ \end{pmatrix} - \begin{pmatrix} 4\\ 1\\ \end{pmatrix} = \begin{pmatrix} -2 - 4\\ 3 - 1\\ \end{pmatrix} = \begin{pmatrix} -6\\ 2\\ \end{pmatrix}$$
- ```{jsxgraph} composantes
  :style: width: 80%;
  ```
````
`````

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-vect-ex2>`,
{numref}`exercice %s<exercice:2-vect-ex3>` et
{numref}`exercice %s<exercice:2-vect-ex4>`
```

````{admonition} Théorème
:class: note
Soient trois points $A$, $B$ et $C$ du plan.

1.  $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC} \quad$ (relation de Chasles)
2.  $\overrightarrow{AB} = -\overrightarrow{BA}$
3.  $\overrightarrow{AB} = \overrightarrow{AO} + \overrightarrow{OB} = \overrightarrow{OB} - \overrightarrow{OA}$
````

`````{container} frame noprint
# Exemple {num2}`exemple`

````{list-grid} 1fr 1fr 1fr
-   # $\overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC} \quad$
    ```{jsxgraph} chasles
    :style: width: 80%;
    ```
-   # $\overrightarrow{AB} = -\overrightarrow{BA}$
    ```{jsxgraph} oppose1
    :style: width: 80%;
    ```
-   # $\overrightarrow{AB} = \overrightarrow{AO} + \overrightarrow{OB}$
    ```{jsxgraph} vecteur
    :style: width: 80%;
    ```
````
`````

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
const battrs = [attrs.screen, {
  boundingBox: [-1, 8, 8, -1],
  pan: {enabled: false}, zoom: {enabled: false}, showFullscreen: true,
  axis: false,
  defaultAxes: {
    x: {
      withLabel: false,
      ticks: {
        drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0,
      },
    },
    y: {
      withlabel: false,
      ticks: {
        drawLabels: false, insertTicks: false, ticksDistance: 1, minorTicks: 0,
      }
    },
  },
  defaults: {
    arrow: {
      label: {position: '0.5fr left', distance: 1.2, },
    },
    point: {
      withLabel: false, fixed: false, highlight: true,
      size: 8, strokewidth: 0, fillOpacity: 0, highlightStrokeWidth: 0,
      highlightFillOpacity: 0.7,
    },
  },
}];
render.composantes = el => {
  return initBoard(el, [battrs, attrs.print, {
    axis: true,
    boundingBox: [-3, 4, 5, -1],
  }],
  board => {
    const O = board.create('point', [0, 0], {
      withLabel: true, name: `\\(O\\)`,
      label: {offset: [-15, -12]},
    });
    const A = board.create('point', [4, 1], {
      withLabel: true, name: `\\(A\\)`,
    });
    const B = board.create('point', [-2, 3], {
      withLabel: true, name: `\\(B\\)`,
    });
    board.create('arrow', [O, A], {
      name: `\\(\\overrightarrow{OA}\\)`,
      label: {position: '0.5fr right', offset: [0, 0]},
    });
    board.create('arrow', [O, B], {
      name: `\\(\\overrightarrow{OB}\\)`,
      label: {offset: [-5, 0], position: '0.5fr left'}
    });
    board.create('arrow', [A, B], {
      name: `\\(\\overrightarrow{AB}\\)`,
      label: {offset: [0, 0], position: '0.5fr right'},
    });
  });
};
render.exOppose1 = el => {
  return initBoard(el, [battrs, attrs.print, {
    axis: true,
    boundingBox: [-1, 4, 6, -4],
  }],
  board => {
    const O = board.create('point', [0, 0], {
      withLabel: true, name: `\\(O\\)`,
      label: {offset: [-15, -12]},
    });
    const A = board.create('point', [4, -3], {
      withLabel: true, name: `\\(A\\)`, label: {offset: [-12, -10]},
    });
    const B = board.create('point', [1, 3], {
      withLabel: true, name: `\\(B\\)`, label: {offset: [-15, 5]},
    });
    const D = board.create('point', [5, 0]);
    board.create('arrow', [D, B], {
      name: `\\(-\\overrightarrow{OA}\\)`, dash: 3,
      label: {position: '0.5fr right', offset: [0, 0]},
    });
    board.create('arrow', [A, D], {
      name: `\\(\\overrightarrow{OB}\\)`, dash: 3,
      label: {offset: [0, 0], position: '0.5fr right'}
    });
    board.create('arrow', [A, B], {
      name: `\\(\\overrightarrow{AB}\\)`, strokeColor: JXG.palette.red,
      label: {offset: [0, 0], position: '0.45fr left', strokeColor: JXG.palette.red},
    });
  });
};
render.exOppose2 = el => {
  return initBoard(el, [battrs, attrs.print, {
    axis: true,
    boundingBox: [-1, 4, 6, -4],
  }],
  board => {
    const O = board.create('point', [0, 0], {
      withLabel: true, name: `\\(O\\)`,
      label: {offset: [-15, -12]},
    });
    const A = board.create('point', [4, -3], {
      withLabel: true, name: `\\(A\\)`, label: {offset: [-12, -10]},
    });
    const B = board.create('point', [1, 3], {
      withLabel: true, name: `\\(B\\)`, label: {offset: [-15, 5]},
    });
    const D = board.create('point', [5, 0]);
    board.create('arrow', [B, D], {
      name: `\\(\\overrightarrow{OA}\\)`, dash: 3,
      label: {position: '0.5fr left', offset: [0, 0],},
    });
    board.create('arrow', [D, A], {
      name: `\\(-\\overrightarrow{OB}\\)`, dash: 3,
      label: {offset: [0, 0], position: '0.5fr left',}
    });
    board.create('arrow', [B, A], {
      name: `\\(\\overrightarrow{AB}\\)`, strokeColor: JXG.palette.red,
      label: {offset: [0, 0], position: '0.55fr right', strokeColor: JXG.palette.red},
    });
  });
};
render.exChasles = el => {
  return initBoard(el, [battrs, attrs.print, {
    axis: true,
    boundingBox: [-1, 5, 5, -4],
  }],
  board => {
    const O = board.create('point', [0, 0], {
      withLabel: true, name: `\\(O\\)`,
      label: {offset: [-15, -12]},
    });
    const A = board.create('point', [4, -3], {
      withLabel: true, name: `\\(A\\)`, label: {offset: [-12, -10]},
    });
    const B = board.create('point', [1, 3], {
      withLabel: true, name: `\\(B\\)`, label: {offset: [-15, 5]},
    });
    const C = board.create('point', [2, 4], {
      withLabel: true, name: `\\(C\\)`, label: {offset: [0, 5]},
    });
    board.create('arrow', [A, B], {
      name: `\\(\\overrightarrow{AB}\\)`, dash: 3,
      label: {position: '0.45fr left', offset: [0, 0],},
    });
    board.create('arrow', [B, C], {
      name: `\\(\\overrightarrow{BC}\\)`, dash: 3,
      label: {offset: [0, 0], position: '0.45fr left',}
    });
    board.create('arrow', [A, C], {
      name: `\\(\\overrightarrow{AC}\\)`, strokeColor: JXG.palette.red,
      label: {offset: [0, 0], position: '0.5fr right', strokeColor: JXG.palette.red},
    });
  });
};
render.chasles = el => {
  return initBoard(el, battrs, board => {
    const p1 = board.create('point', [0, 1]);
    const p2 = board.create('point', [4, 7]);
    const p3 = board.create('point', [6, 0]);
    board.create('arrow', [p1, p2], {
      name: `\\(\\overrightarrow{AB}\\)`, label: {offset: [0, 0]},
    });
    board.create('arrow', [p2, p3], {
      name: `\\(\\overrightarrow{BC}\\)`, label: {offset: [0, 0]},
    });
    board.create('arrow', [p1, p3], {
      name: `\\(\\overrightarrow{AC}\\)`, label: {offset: [0, 0]},
    });
  });
};
render.oppose1 = el => {
  return initBoard(el, battrs, board => {
    const p1 = board.create('point', [0, 3]);
    const p2 = board.create('point', [6, 7]);
    board.create('arrow', [p1, p2], {
      name: `\\(\\overrightarrow{AB}\\)`, label: {offset: [0, 0]},
    });
    const d = [1, -2];
    board.create('arrow', [() => [p2.X() + d[0], p2.Y() + d[1]],
                           () => [p1.X() + d[0], p1.Y() + d[1]]], {
      name: `\\(\\overrightarrow{BA}\\)`, label: {offset: [0, 0]},
    });
  });
};
render.vecteur = el => {
  return initBoard(el, [battrs, {
    axis: true,
    defaults: {arrow: {label: {position: '0.5fr right'}}},
  }], board => {
    const p1 = board.create('point', [0, 0], {size: 0, fixed: true});
    const p2 = board.create('point', [7, 1]);
    const p3 = board.create('point', [3, 6]);
    board.create('arrow', [p2, p1], {
      name: `\\(\\overrightarrow{AO}\\)`, label: {offset: [0, 0]},
    });
    board.create('arrow', [p1, p3], {
      name: `\\(\\overrightarrow{OB}\\)`, label: {offset: [0, 0]},
    });
    board.create('arrow', [p2, p3], {
      name: `\\(\\overrightarrow{AB}\\)`, label: {offset: [0, 0]},
    });
  });
};
</script>

`````{container} frame noprint
# Exemple {num2}`exemple`

Soient les points $A(4;-3)$, $B(1;3)$ et $C(2; 4)$.

Les vecteurs positions sont:

$\overrightarrow{OA} = \begin{pmatrix} 4\\ -3\\ \end{pmatrix}$,
$\overrightarrow{OB} = \begin{pmatrix} 1\\ 3\\ \end{pmatrix}$ et
$\overrightarrow{OC} = \begin{pmatrix} 2\\ 4\\ \end{pmatrix}$

{.lower-alpha-paren}
1.  $\overrightarrow{AB} = - \overrightarrow{BA}$

    ````{list-grid} 1fr 1fr
    -   $$\overrightarrow{AB} &= \overrightarrow{OB} - \overrightarrow{OA} \\
        &= \begin{pmatrix} 1\\ 3\\ \end{pmatrix} - \begin{pmatrix} 4\\ -3\\ \end{pmatrix} = \begin{pmatrix} 1 - 4\\ 3 - (-3)\\ \end{pmatrix} = \begin{pmatrix} -3\\ 6\\ \end{pmatrix}$$

    -   ```{jsxgraph} exOppose1
        :style: width: 60%;
        ```
    -   $$\overrightarrow{BA} &= \overrightarrow{OA} - \overrightarrow{OB} \\
        &= \begin{pmatrix} 4\\ -3\\ \end{pmatrix} - \begin{pmatrix} 1\\ 3\\ \end{pmatrix} = \begin{pmatrix} 4 - 1\\ -3 - 3\\ \end{pmatrix} = \begin{pmatrix} 3\\ -6\\ \end{pmatrix}$$
    -   ```{jsxgraph} exOppose2
        :style: width: 60%;
        ```
    ````

2.  $\overrightarrow{AB} + \overrightarrow{BC} =  \overrightarrow{AC}$

    ````{list-grid} 1fr 1fr
    -   $$\overrightarrow{AB} + \overrightarrow{BC} &= \begin{pmatrix} -3\\ 6\\ \end{pmatrix} + \left(\begin{pmatrix} 2\\ 4\\ \end{pmatrix} - \begin{pmatrix} 1\\ 3\\ \end{pmatrix}\right)\\
        &= \begin{pmatrix} -3\\ 6\\ \end{pmatrix} + \begin{pmatrix} 1\\ 1\\ \end{pmatrix} \\
        &= \begin{pmatrix} -3 + 1\\ 6 + 1\\ \end{pmatrix} = \begin{pmatrix} -2\\ 7\\ \end{pmatrix}$$

        $$\overrightarrow{AC} &= \overrightarrow{OC} - \overrightarrow{OA}\\
         &= \begin{pmatrix} 2\\ 4\\ \end{pmatrix} - \begin{pmatrix} 4\\ -3\\ \end{pmatrix} = \begin{pmatrix} 2 - 4\\ 4 - (-3)\\ \end{pmatrix} = \begin{pmatrix} -2\\ 7\\ \end{pmatrix}$$

    -   ```{jsxgraph} exChasles
        :style: width: 60%;
        ```
    ````
`````

```{admonition} Définition
:class: note
La longueur d'un vecteur $\vec{v}$ est appelée la **norme** du vecteur
$\vec{v}$, notée $\|\vec{v}\|$.
```

````{admonition} Théorème
:class: note
Soit $\vec{v} = \begin{pmatrix} v_1\\ v_2\\ \end{pmatrix}$.
Dans un repère orthonormé,

```{math}
:class: align-center
\| \vec{v} \| = \sqrt{v_1^2 + v_2^2}
```
````

```{container} frame noprint
# Exemple {num2}`exemple`

Soit le vecteur $\vec{v} = \begin{pmatrix} -4\\ 7\\ \end{pmatrix}$

$\| \vec{v} \| = \sqrt{(-4)^2 + 7^2} = \sqrt{16 + 49} = \sqrt{65} \simeq 8.1$
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-vect-ex5>` et
{numref}`exercice %s<exercice:2-vect-ex6>`
```

```{admonition} Définition
:class: note
Un **vecteur unitaire** est un vecteur de norme 1.
```

```{container} frame noprint
# Exemple {num2}`exemple`

{.lower-alpha-paren}
1.  Soient les vecteur $\vec{u} = \begin{pmatrix} 1\\ 0\\ \end{pmatrix}$,
    $\vec{v} = \begin{pmatrix} \dfrac{1}{2}\\ \dfrac{\sqrt{3}}{2}\\ \end{pmatrix}$
    et $\vec{w} = \begin{pmatrix} 3\\ 4\\ \end{pmatrix}$, lesquels sont unitaires?

    $\vec{u}$ est un vecteur unitaire: $\| \vec{u} \| = \sqrt{1^2 + 0^2} = \sqrt{1} = 1$

    $\vec{v}$ est un vecteur unitaire: $\|\vec{v}\| = \sqrt{\left(\dfrac{1}{2}\right)^2 + \left(\dfrac{\sqrt{3}}{2}\right)^2} = \sqrt{\dfrac{1}{4} + \dfrac{3}{4}} = \sqrt{\dfrac{4}{4}} = \sqrt{1} = 1$

    $\vec{w}$ n'est pas un vecteur unitaire: $\|\vec{w}\| = \sqrt{3^2 + (-4)^2} = \sqrt{9 + 16} = \sqrt{25} = 5 \neq 1$
2.  Comment rendre $\vec{w}$ unitaire?

    Il suffit de diviser chacune des composantes par sa norme.

    $\vec{w}_{\text{unitaire}} = \dfrac{1}{\|\vec{w}\|} \cdot \vec{w}= \dfrac{1}{5} \cdot \begin{pmatrix} 3\\ -4\\ \end{pmatrix}= \begin{pmatrix} \dfrac{3}{5}\\ -\dfrac{4}{5}\\ \end{pmatrix}$

    Vérification:<br>
    $\|\vec{w}_{\text{unitaire}}\| = \sqrt{\left(\dfrac{3}{5}\right)^2 + \left(-\dfrac{4}{5}\right)^2} = \sqrt{\dfrac{9}{25} + \dfrac{16}{25}} = \sqrt{\dfrac{25}{25}}= \sqrt{1} = 1$

```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-vect-ex7>` et
{numref}`exercice %s<exercice:2-vect-ex8>`
```

````{admonition} Définition
:class: note
Soient $\vec{u}$ et $\vec{v}$ des vecteurs dans un repère orthonormé du plan et
$\lambda \in \mathbb{R}$.

```{math}
:class: align-center
\vec{u} + \vec{v} &= \begin{pmatrix} u_1\\ u_2\\ \end{pmatrix} + \begin{pmatrix} v_1\\ v_2\\ \end{pmatrix} &&= \begin{pmatrix} u_1 + v_1\\ u_2 + v_2\\ \end{pmatrix}\\
\lambda \cdot \vec{u} &= \lambda \cdot \begin{pmatrix} u_1\\ u_2\\ \end{pmatrix}
&&= \begin{pmatrix} \lambda u_1\\ \lambda u_2\\ \end{pmatrix}
```
````

```{container} frame noprint
### Exemple {num2}`exemple`

Soient les vecteur $\vec{u} = \begin{pmatrix} 4\\ -5\\ \end{pmatrix}$ et
$\vec{v} = \begin{pmatrix} -2\\ -3\\ \end{pmatrix}$.

$\vec{u} + \vec{v} = \begin{pmatrix} 4\\ -5\\ \end{pmatrix} + \begin{pmatrix} -2\\ -3\\ \end{pmatrix} = \begin{pmatrix} 4 + (-2)\\ -5 + (-3)\\ \end{pmatrix} = \begin{pmatrix} 2\\ -8\\ \end{pmatrix}$

$-2 \cdot \vec{u} = -2 \cdot \begin{pmatrix} 4\\ -5\\ \end{pmatrix} = \begin{pmatrix} -8\\ 10\\ \end{pmatrix}$
```

```{admonition} Propriétés de l'addition vectorielle
:class: note
Soient $\vec{u}$, $\vec{v}$ et $\vec{w}$ des vecteurs.

1.  $\vec{u} + \vec{v} = \vec{v} + \vec{u}$
2.  $\vec{u} + \vec{0} = \vec{0} + \vec{u} = \vec{u}$
3.  $\vec{u} + (-\vec{u}) = \vec{0}$
4.  $\big( \vec{u} + \vec{v} \big) + \vec{w} = \vec{u} + \big( \vec{v} + \vec{w} \big)$
```

```{admonition} Propriétés de la multiplication par un scalaire
:class: note
Soient $\vec{u}$ et $\vec{v}$ des vecteurs, $\lambda$ et $\mu \in \mathbb{R}$.

1.  $\lambda \cdot (\vec{u} + \vec{v}) = \lambda \cdot\vec{u} + \lambda \cdot\vec{v}$
2.  $(\lambda + \mu) \cdot \vec{u} = \lambda \cdot \vec{u} + \mu \cdot \vec{u}$
3.  $\lambda \cdot (\mu\vec{u}) =  (\lambda \mu) \cdot \vec{u}$
4.  $1 \cdot \vec{u} = \vec{u} \quad$ et $\quad(-1) \cdot \vec{u} = -\vec{u}$
5.  $\lambda \cdot (-\vec{u}) = (-\lambda) \cdot \vec{u} = -(\lambda \vec{u})$
6.  $0 \cdot \vec{u} = \vec{0}$
7.  $\lambda \cdot \vec{0} = \vec{0}$
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:1-vect-ex1>`.
```
 -->



## Solutions

```{blocks} solution
:class: allow-break-inside
```
