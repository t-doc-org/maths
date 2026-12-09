% Copyright 2026 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{metadata}
page-break-force: 2
page-break-avoid-inside: 3
```

# Équations et inéquations quadratiques

```{container} frame noprint instructor
{xopp}`Corrigés détaillés équations quadratiques <corriges/equations-quadratiques.xopp>`

{xopp}`Corrigés détaillés inéquations quadratiques <corriges/inequations-quadratiques.xopp>`
```

## Équations quadratiques

````{admonition} Définition
:class: note
Une **équation du deuxième degré à une inconnue** $x$ est une équation du type

```{math}
:class: align-center
ax^2 + bx + c = 0
```
avec $a \text{, }b \text{ et c } \in \mathbb{R} \text{ et } a  \ne 0$
````

````{admonition} Théorème
:class: note
Toute équation quadratique donnée sous la forme $ax^2+bx+c=0$
peut être résolue à l'aide de la formule suivante

```{math}
:class: align-center
\underbrace{x_{1,2}}_{x_1 \text{ et }x_2}=\dfrac{-b \pm \sqrt{b^2-4ac}}{2a}
```

${x_1}$ et ${x_2}$ sont appelées les **racines** du trinôme.

L'expression sous la racine

```{math}
:class: align-center
\Delta=b^2-4ac
```
est appelée le **discriminant** et détermine le nombre de solutions d'une
équation quadratique:


:$\Delta>0$: L'équation a **deux solutions** réelles<br>
Le polynôme factorisé est de la forme: $ a(x - x_{1})(x - x_{2})$

:$\Delta=0$:L'équation a **une solution** réelle (solution double)<br>
Le polynôme factorisé est de la forme: $ a(x - x_{1})^2$

:$\Delta<0$: L'équation **n'a pas de solution** réelle<br>
Le polynôme ne peut pas être factorisé.


````

```{container} frame noprint
# Exemple {num2}`exemple`

Déterminez le nombre de solutions, les solutions et la forme factorisée des
équations suivantes:

{.lower-alpha-paren}
1.  $2x^2 + 6x - 8 = 0$<br>
    $a=2$, $b=6$ et $c=-8$<br>
    $ \Delta = b^2-4ac = 6^2-4 \cdot 2 \cdot (-8) = 36 + 64 = 100 \implies \sqrt{\Delta} = \sqrt{100} = 10$

    $x_{1,2}=\dfrac{-6 \pm 10}{2 \cdot 2} = \dfrac{-6 \pm 10}{4}$

    $x_1 = \dfrac{-6 + 10}{4} = \dfrac{4}{4} = {\color{orange}1}$<br>
    $x_2 = \dfrac{-6 - 10}{4} = -\dfrac{16}{4} = {\color{magenta}-4}$

    Cette équation possède deux solutions: $S = \{{\color{magenta}-4}; {\color{orange}1}\}$.

    Forme factorisée: ${\color{green}2}x^2 + 6x - 8 = {\color{green}2}(x -{\color{orange}1})(x-({\color{magenta}-4}))=2(x-1)(x+4)$
2.  $4x^2 + 2 = 4x$<br>
    Il faut d'abord tout mettre l'équation sous la bonne forme:
    $4x^2 -4x + 2 = 0$<br>

    $a=4$, $b=-4$ et $c=2$<br>
    $ \Delta = b^2-4ac = (-4)^2-4 \cdot 4 \cdot 2 = 16 - 32 = -16 < 0$.

    Cette équation n'a pas de solution: $S = \varnothing$

    La factorisation n'est pas possible.
3.  $\frac{3}{2}x^2 + 6x + 6 = 0$<br>
    Pour résoudre l'équation, il est préférable de se débarasser du dénominateur
    en multipliant les deux membres par $2$: $3x^2 + 12x + 12 = 0$

    $a=3$, $b=12$ et $c=12$<br>
    $ \Delta = b^2-4ac = 12^2-4 \cdot 3 \cdot 12 = 144 - 144 = 0$

    $x_{1}=-\dfrac{b}{2a} =-\dfrac{12}{2 \cdot 3} = -\dfrac{12}{6} = {\color{magenta}-2}$

    Cette équation possède une seule solution: $S = \{{\color{magenta}-2}\}$.

    Forme factorisée: ${\color{green}\frac{3}{2}}x^2 + 6x + 6 = {\color{green}\frac{3}{2}}(x -({\color{magenta}-2)})^2=\frac{3}{2}(x+2)^2$

    :Remarque: Pour la forme factorisée, il faut toujours prendre l'équation de
    départ.
```

```{container} frame instructor noprint
-> {numref}`exercice %s<exercice:1-equ-quad-ex1>`,
{numref}`exercice %s<exercice:1-equ-quad-ex2>`,
{numref}`exercice %s<exercice:1-equ-quad-ex3>`,
{numref}`exercice %s<exercice:1-equ-quad-ex4>`,
{numref}`exercice %s<exercice:1-equ-quad-ex5>` et
{numref}`exercice %s<exercice:1-equ-quad-ex6>`.
```


## Exercices

### Exercice {num2}`exercice:1-equ-quad-ex1`

Résolvez les équations suivantes et écrivez le polynôme sous forme factorisée.

{.lower-alpha-paren .columns-3}
1. $2x^2=50$
2. $4x^2-9x=0$
3. $x^2+6x=-9$
4. $-\frac{3}{4}x^2+\frac{5}{2}x=4$
5. $3x^2-48=0$
6. $4x^2+\frac{1}{4}x=5x-3$
7. $6x^2-x=2$
8. $4x^2+81=36x$
9. $6x^2-13x-5 = 0$


```{block} solution
{.lower-alpha-paren}
1. $S=\{5;-5\}$ et $P(x) = 2(x-5)(x+5)$
2. $S= \{0;\frac{9}{4}\}$ et $P(x) = 4x (x-\frac{9}{4})= x(4x-9)$
3. $S=\{-3\}$  et $P(x) = (x+3)^2$
4. $S=\varnothing$ et P(x) ne peut pas être factorisé.
5. $S=\{4;-4\}$ et $P(x) = 3(x-4)(x+4)$
6. $S=\varnothing$ et P(x) ne peut pas être factorisé.
7. $S= \{-\frac{1}{2};\frac{2}{3} \}$ et $P(x) = 6(x+\frac{1}{2})(x-\frac{2}{3}) = (2x+1)(3x-2)$
8. $S= \{\frac{9}{2} \}$  et $P(x) = 4(x-\frac{9}{2})^2= (2x-9)^2$
9. $S= \{-\frac{1}{3}; \frac{5}{2} \}$ et $P(x) = 6(x+\frac{1}{3})(x-\frac{5}{2}) = (3x+1)(2x-5)$
```

### Exercice {num2}`exercice:1-equ-quad-ex2`

Résolvez les équations suivantes.

{.lower-alpha-paren .columns-3}
1. $5x^2+13x=6$
2. $14x^2+28x+21=0$
3. $6x^2+10x+2=0$
4. $\frac{3}{2}x^2-4x-1=0$
5. $\frac{5}{3}x^2+3x+1=0$
6. $225x^2+210x+49=0$
7. $6x^2-8x-10=0$
8. $\frac{1}{2}x+2x^2=3x^2-\frac{5}{6}$
9. $100x^2+25x-200=0$


```{block} solution
{.lower-alpha-paren .columns-2}
1. $S=\{-3;\frac{2}{5}\}$
2. $S=\varnothing$
3. $S=\{\frac{-5 - \sqrt{13}}{6};\frac{-5 + \sqrt{13}}{6}\}$
4. $S=\{\frac{4 - \sqrt{22}}{3};\frac{4 + \sqrt{22}}{3}\}$
5. $S=\{\frac{-9 - \sqrt{21}}{10};\frac{-9 + \sqrt{21}}{10}\}$
6. $S=\{-\frac{7}{15}\}$
7. $S=\{\frac{2-\sqrt{19}}{3}; \frac{2+\sqrt{19}}{3}\}$
8. $S=\{\frac{3-\sqrt{129}}{12};\frac{3+\sqrt{129}}{12}\}$
9. $S=\{\frac{-1-\sqrt{129}}{8};\frac{-1+\sqrt{129}}{8}\}$
```

### Exercice {num2}`exercice:1-equ-quad-ex3`

En diminuant deux côtés parallèles d'un carré de $2\,cm$ et en prolongeant les
deux autres côtés de $5\,cm$, on obtient un rectangle dont l'aire vaut
$11\,cm^2$ de plus que celle du carré original. Quelle est la longueur du côté
du carré?


```{block} solution
La longueur du côté du carré mesure $7\,cm$.
```

### Exercice {num2}`exercice:1-equ-quad-ex4`

Quel nombre positif est de $48.75$ inférieur à son carré?


```{block} solution
Le nombre est $7.5$.
```

### Exercice {num2}`exercice:1-equ-quad-ex5`

Si on augmente de $30\,cm$ le rayon d'un cercle, son aire est triplée. Que vaut
le rayon initial?


```{block} solution
Le rayon inital mesure $40.981\,cm$.
```

### Exercice {num2}`exercice:1-equ-quad-ex6`

Résolvez les système suivants en utilisant la méthode de substitution.

{.lower-alpha-paren .columns-4}
1. $\begin{cases}x+y &= 7 \\ x \cdot y &= 12\end{cases}$
2. $\begin{cases}x-y &= 5 \\ x \cdot y &= -4\end{cases}$
3. $\begin{cases}x^2+y^2 &= 146 \\ x-y &= 6\end{cases}$
4. $\begin{cases}x^2+y^2 &= 13 \\ x^2-y^2 &= -5\end{cases}$


```{block} solution
{.lower-alpha-paren .columns-4}
1. $S=\{(3;4);(4;3)\}$
2. $S=\{(1;-4);(4;-1)\}$
3. $S=\{(-5;-11);(11;5)\}$
4. $S=\{(2;3);(2;-3);(-2;3);(-2;-3)\}$
```

### Challenge

La figure ci-dessous est composée d'un rectangle et d'un triangle équilatéral.
Le périmètre vaut $20\,cm$ et l'aire $15.732\,cm^2$. Que valent la longueur $l$
et la largeur $b$ du rectangle?

```{figure} images/figure1.png
:width: 30%
```

```{solution}
La longeur vaut $l = 7\,cm$ et la largeur $b = 2\,cm$.
```

## Inéquations quadratiques


````{admonition} Définition
:class: note
Une **inéquation de degré 2** est une inéquation qui peut être écrite sous la
forme

```{math}
:class: align-center
ax^2 + bx + c \geq 0
```
avec $a \text{, }b \text{ et c } \in \mathbb{R} \text{ et } a  \ne 0$
````

````{admonition} Marche à suivre - Résolution d'inéquations quadratiques
:class: note
1.  Utilisez les règles d'équivalence pour regrouper tous les termes dans le
    membre de gauche afin que celui de droite soit égal à $0$.
2.  Factorisez le polynôme.
3.  Étudiez le signe de chacun des facteurs dans un tableau et déterminez le
    signe du polynôme en appliquant la règle des signes.
4.  Notez l'ensemble des solutions S de l'inéquation.
````

```{container} frame noprint
# Exemple {num2}`exemple`

Résolvez $x^2 + 4 \geq 5x$.

1.  Mettez tous les termes dans le même membre:
    $$x^2 + 4 &\geq 5x \qquad &| -5x\\
    x^2 -5x + 4 &\geq 0$$
2.  Factorisez le trinôme avec la méthode de décomposition (somme-produit):
    $x^2 -5x + 4 = (x-4)(x-1)$
3.  Étudiez le signe de $(x-4)(x-1)$:

    {.lower-alpha-paren}
    1.  Calculez les zéros en résolvant
        $(x-4)(x-1) = 0 \implies x_1 = {\color{red}4}$ et $x_2 = {\color{orange}1}$
    2.  Faites un tableau de signes:
        ```{flex-table} function-table
        |$x$|{.l .w}$\tiny-\;\infty$|${\color{orange}1}$|{.w}|${\color{red}4}$|{.r .w}$\tiny+\;\infty$
        |$(x-4)$|$-$||$-$|$0$|$+$
        |$(x-1)$|$-$|$0$|$+$||$+$
        |$(x-4)(x-1) {\color{violet}\geq 0}$|${\color{violet}+}$|${\color{violet}0}$|$-$|${\color{violet}0}$|${\color{violet}+}$
        ```
4.  Le polynôme est positif ou nul de $-\infty$ à $1$ compris et de $4$ compris
    à $+\infty$:<br>
    $S = ]-\infty; 1] \cup [4; +\infty[$

```

```{container} frame instructor noprint
-> {numref}`exercice %s<exercice:1-inequ-quad-ex1>` et
{numref}`exercice %s<exercice:1-inequ-quad-ex2>`
```

```{container} frame
# Remarque

Pour résoudre une inéquation du second degré dont la factorisation n'est pas
évidente:

1.  Calculez les zéros du polynôme.
2.  Écrivez le polynôme factorisé en utilisant:
    - $a(x - x_1)(x-x_2)$ si le polynôme à deux zéros,
    - $a(x-x_1)^2$ si le polynôme a un seul zéro.

```

```{container} frame noprint
# Exemple {num2}`exemple`

{.lower-alpha-paren}

1.  Résolvez $5x^2 -3x - 2 \leq 0$.

    Zéros du polynôme:<br>
    $a = 5$, $b = -3$ et $c = -2$<br>
    $\Delta = (-3)^2 - 4 \cdot 5 \cdot (-2) = 9 + 40 = 49 \implies \sqrt{\Delta} = \sqrt{49} = 7$

    $x_{1,2} = \dfrac{3 \pm 7}{2 \cdot 5} = \dfrac{3 \pm 7}{10}$

    $x_1 = \dfrac{3 + 7}{10} = \dfrac{10}{10} = {\color{orange}1}$<br>
    $x_2 = \dfrac{3 - 7}{10} = -\dfrac{4}{10} = {\color{magenta}-\dfrac{2}{5}}$

    Factorisation: ${\color{green}5}x^2 -3x - 2 = {\color{green}5}(x - {\color{orange}1})(x - ({\color{magenta}-\dfrac{2}{5}})) = 5(x-1)(x + \dfrac{2}{5})$

    Tableau de signes:
    ```{flex-table} function-table
    |$x$|{.l .w}$\tiny-\;\infty$|${\color{magenta}-\dfrac{2}{5}}$|{.w}|${\color{orange}1}$|{.r .w}$\tiny+\;\infty$
    |${\color{green}5}$|$+$||$+$||$+$
    |$(x-1)$|$-$||$-$|$0$|$+$
    |$(x + \dfrac{2}{5})$|$-$|$0$|$+$||$+$
    |$5(x-1)(x + \dfrac{2}{5}) {\color{violet}\leq 0}$|$+$|${\color{violet}0}$|${\color{violet}-}$|${\color{violet}0}$|$+$
    ```
    $S = \left[-\dfrac{2}{5}; 1 \right]$

2.  Résolvez $-9x^2 -30x > 25$.

    Mettez tous les termes dans le même membre: $-9x^2 -30x -25 > 0$

    Zéros du polynôme:<br>
    $a = -9$, $b = -30$ et $c = -25$<br>
    $\Delta = (-30)^2 - 4 \cdot (-9) \cdot (-25) = 900 - 900 = 0$

    $x_1 = \dfrac{30}{2 \cdot (-9)} = -\dfrac{30}{18} = {\color{orange}-\dfrac{5}{3}}$

    Factorisation: ${\color{green}-9}x^2 -30x -25 = {\color{green}-9}(x - ({\color{orange}-\dfrac{5}{3}}))^2 = -9(x +\dfrac{5}{3})^2$

    Tableau de signes:
    ```{flex-table} function-table
    |$x$|{.l .w}$\tiny-\;\infty$|${\color{orange}-\dfrac{5}{3}}$|{.r .w}$\tiny+\;\infty$
    |${\color{green}-9}$|$-$||$-$
    |$(x +\dfrac{5}{3})$|$-$|$0$|$+$
    |$(x +\dfrac{5}{3})$|$-$|$0$|$+$
    |$-9(x +\dfrac{5}{3})^2 {\color{violet}> 0}$|$-$|$0$|$-$
    ```
    $S = \varnothing$
```


```{container} frame instructor noprint
-> {numref}`exercice %s<exercice:1-inequ-quad-ex3>`,
{numref}`exercice %s<exercice:1-inequ-quad-ex4>`,
{numref}`exercice %s<exercice:1-inequ-quad-ex5>` et
{numref}`exercice %s<exercice:1-inequ-quad-ex6>`.
```

{.page-break}
## Exercices

### Exercice {num2}`exercice:1-inequ-quad-ex1`

Résolvez les inéquations suivantes.

{.lower-alpha-paren .columns-2}
1. $(x-2)(x+6) < 0$
2. $(2-5x)(x-3) \geq 0$
3. $(x-2)(x+4)(1-x) \geq 0$
4. $(x+7)(2x+1)(3-x) < 0$
5. $x^3-4x \geq 0$
6. $(2x-5)(3x+4)(1-2x) \geq 0$


```{block} solution
{.lower-alpha-paren .columns-2}
1. $S=]-6;2[$
2. $S=[\frac{2}{5};3]$
3. $S=]-\infty; -4] \cup[1;2]$
4. $S=]-7;-\frac{1}{2}[\cup]3; +\infty[$
5. $S=[-2;0]\cup[2;+\infty[$
5. $S=]-\infty;-\frac{4}{3}]\cup[\frac{1}{2};\frac{5}{2}]$
```

### Exercice {num2}`exercice:1-inequ-quad-ex2`

Résolvez les inéquations suivantes en factorisant au moyen des identités
remarquables, en décomposant le trinôme (somme-produit) ou en regroupant.

{.lower-alpha-paren .columns-2}
1. $x^2+4 \geq 5x$
2. $(2x+1)(5-3x) > 0$
3. $3x^2-7x \leq 2x^2-12$
4. $(x-2)(5x+7)>(2x-3)(x-2)$
5. $x^3-9x < 0$
6. $(2x+1)(x-2)-4x^2+1 \leq 0$


```{block} solution
{.lower-alpha-paren .columns-2}
1. $S=]-\infty;1] \cup [4;+\infty[$
2. $S=]-\frac{1}{2};\frac{5}{3}[$
3. $S=[3; 4]$
4. $S=]-\infty;-\frac{10}{3}[\cup]2; +\infty[$
5. $S=]-\infty;-3[\cup]0;+3[$
6. $S=]-\infty;-1]\cup[-\frac{1}{2};+\infty[$
```

### Exercice {num2}`exercice:1-inequ-quad-ex3`

Résolvez les inéquations suivantes.

{.lower-alpha-paren .columns-2}
1. $4x^2 + 7x -2 \geq 0$
2. $5x^2 + 13x -6 > 0$
3. $x^2 \leq -4x-2$
4. $x^2 + 6x + 5 > 2x^2 + 8x - 10$
5. $ 4x^2 + 81 < 36x$
6. $24x + 9 \geq -16x^2$


```{block} solution
{.lower-alpha-paren .columns-2}
1. $S=]-\infty;-2] \cup [\frac{1}{4};+\infty[$
2. $S=]-\infty;-3[ \cup ]\frac{2}{5};+\infty[$
3. $S=[-2-\sqrt{2}; -2+\sqrt{2}]$
4. $S=]-5; 3[$
5. $S= \varnothing$
6. $S=\mathbb{R}$
```

### Exercice {num2}`exercice:1-inequ-quad-ex4`

Résolvez les inéquations suivantes.

{.lower-alpha-paren .columns-2}
1. $9x^2 + 6x -2 \leq 0$
2. $x^2 < 3x - 1$
3. $16x^2 -40x + 25 > 0$
4. $-7x^2 + 5x > -2$
5. $ 3x^2 < 7$
6. $2x - 1 \geq -2x^2$


```{block} solution
{.lower-alpha-paren .columns-2}
1. $S=[\frac{-1-\sqrt{3}}{3};\frac{-1+\sqrt{3}}{3}]$
2. $S=]\frac{3-\sqrt{5}}{2};\frac{3+\sqrt{5}}{2}[$
3. $S=\mathbb{R} \setminus \left \{\frac{5}{4} \right\} = ]-\infty; \frac{5}{4}[ \cup ]\frac{5}{4}; +\infty[$
4. $S=]-\frac{2}{7}; 1[$
5. $S=]-\frac{\sqrt{21}}{3};\frac{\sqrt{21}}{3}[$
6. $S=]-\infty; \frac{-1-\sqrt{3}}{2}] \cup [\frac{-1+\sqrt{3}}{2}; +\infty[$
```

### Exercice {num2}`exercice:1-inequ-quad-ex5`

````{list-grid} 1fr 1fr
-   Sur la figure ci-contre, $AB=4\,cm$, $M$ est un point mobile sur le segment
    $AB$. $AMNP$ Et $MBQR$ sont des carrés.

    Que vaut $AM$ pour que la surface constituée par les deux carrés soit supérieure
    ou égale à $10\,cm^2$?
-   ```{figure} images/inequation1.png
    :width: 65%
    ```
````

```{block} solution
$S=[0;1]\cup[3;4]$ et donc $AM$ doit mesurer entre 0 et 1 cm ou entre 3 et 4 cm.
```

### Exercice {num2}`exercice:1-inequ-quad-ex6`

````{list-grid} 1fr 1fr
-   $ABCD$ est un carré dont les coté mesurent $10\,cm$. G est un point du
    segment $AD$. Les points $E$, $F$, $G$, $H$ et $I$ sont placés de telle
    manière que $AEFG$ et $FHCI$ soient des carrés.

    Que vaut $AG$ pour que la surface grisée soit strictement inférieure à
    $58\,cm^2$?
-   ```{figure} images/inequation2.png
    :width: 50%
    ```
````

```{block} solution
$S=]3;7[$ et donc $AG$ doit mesurer plus de 3 cm, mais moins de 7 cm.
```


## Solutions

```{blocks} solution
:class: allow-break-inside
```
