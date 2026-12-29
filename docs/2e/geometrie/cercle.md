% Copyright 2026 Caroline Blank <caro@c-space.org>
% Copyright 2025 Nicolas Martignoni
% Copyright 2025 David Rueda
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{metadata}
page-break-force: 2
page-break-avoid-inside: 3
```

# Cercle

```{container} frame noprint instructor
{xopp}`Corrigés détaillés <corriges/cercle.xopp>`
```

## Théorie

### Équation du cercle

````{admonition} Définition
:class: note
Dans un repère orthonormé, le cercle $\Gamma$ de centre $C(x_0 ; y_0)$ et de
rayon $r > 0$ est l'ensemble des points $P(x ; y)$ du plan situés à la distance
$r$ du centre $C$.

```{math}
:class: align-center
P \in \Gamma \iff \| \overrightarrow{CP} \| = r.
```

L'équation cartésienne canonique du cercle est de la forme:

```{math}
:class: align-center
\Gamma: (x - x_0)^2 + (y-y_0)^2 = r^2
```

L'équation développée est de la forme:
```{math}
:class: align-center
\Gamma: x^2 + y^2 + ax + by + c = 0
```
````

```{jsxgraph} defCercle
:style: width: 40%; border: none;
```

```{container} frame noprint
# Exemple {num2}`exemple`

Le cercle centré en $C(1; 2)$ et de rayon $4$ a pour équation cartésienne
canonique

$$(x - 1)^2 + (y - 2)^2 = 4^2 \implies (x - 1)^2 + (y - 2)^2 = 16$$

L'équation développée est

$$
(x - 1)^2 + (y - 2)^2 &= 16\\
x^2 - 2x + 1 + y^2 - 4y + 4 &= 16\\
x^2 + y^2 - 2x - 4y - 11 &= 0
$$
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-eq-cercle-ex1>`.
```

```{admonition} Rappel - Complétition du carré
:class: tip
La complétion du carré est une méthode qui permet d'écrire un polynôme
$ax^2 + bx + c$ sous forme canonique $a(x - x_s) + y_s$. Elle est notamment
utilisée pour trouver le sommet $(x_s; y_s)$ d'une parabole.

Il faut touver pour quelles valeurs $x^2 - 6x + ... = (x + ...)^2$ sachant que
$-6x$ est le double produit.

$x^2 - 6x + 8 = x^2 - 6x {\color{green} + 9} {\color{red} - 9} + 8 = (x^2 - 6x + 9) - 9 + 8 = (x - 3)^2 - 1$
```

```{container} frame noprint
# Exemple {num2}`exemple`

Déterminez le centre et le rayon du cercle dont l'équation cartésienne est
$x^2 + y^2 + 6x - 2y + 14 = 0$.

Pour cela, il faut utiliser la complétition du carré.

$$
x^2 + y^2 + 6x - 2y + 6 &= 0 \qquad &|& \text{ réarranger}\\
x^2 + 6x + ...  + y^2 - 2y + ... + 6 &= 0 \qquad &|& \text{ compléter les carrés}\\
x^2 + 6x + 9 {\color{red} - 9}  + y^2 - 2y + 1 {\color{red} - 1} + 6 &= 0\\
(x^2 + 6x + 9) - 9  + (y^2 - 2y + 1) - 1 + 6 &= 0 \qquad &|& \text{ factoriser}\\
(x^2 + 3)^2 - 9  + (y^2 - 1)^2 - 1 + 6 &= 0 \qquad &|& \text{ réduire}\\
(x^2 + 3)^2   + (y^2 - 1)^2  - 4 &= 0 \qquad &|& + 4\\
(x^2 {\color{blue}+ 3})^2   + (y^2 {\color{green}- 1})^2 &= {\color{violet}4} \qquad &|& \text{ pour le rayon prendre la racine}
$$

Le centre est $C({\color{blue}-3}; {\color{green}1})$ et le rayon est de ${\color{violet}2}$.
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-eq-cercle-ex2>` et
{numref}`exercice %s<exercice:2-eq-cercle-ex3>`.
```


### Position relative d'une droite et d'un cercle

```{admonition} Propriétés
- Si $\delta(C,d) < r$, la droite $d$ coupe le cercle $\Gamma$ et il y a deux
  points d'intersection $I_1$ et $I_2$.
- Si $\delta(C,d) = r$, la droite $d$ est tangente au cercle $\Gamma$ en un
  point de contact qui forme l'unique point d'intersection $T$.
- Si $\delta(C,d) > r$, la droite $d$ est extérieure au cercle $\Gamma$, ils
  n'ont aucun point commun.
```

````{list-grid} 1fr 1fr 1fr
- # $\delta(C,d) < r$
  ```{jsxgraph} intersection1
  :style: width: 90%; border: none;
  ```
- # $\delta(C,d) = r$
  ```{jsxgraph} intersection2
  :style: width: 90%; border: none;
  ```
- # $\delta(C,d) > r$
  ```{jsxgraph} intersection3
  :style: width: 90%; border: none;
  ```
````

```{container} frame noprint
# Exemple {num2}`exemple`

Soient le cercle d'équation $\Gamma: (x + 2)^2 + (y - 1) = 16$ et la droite
d'équation $d: x + y -3 = 0$, calculez la distance de la droite $d$ au centre
du cercle $C$.

Le cercle est de centre $C(-2; 1)$ et de rayon 4.

$$
\delta(C, d) &= \dfrac{|-2 + 1 -3|}{\sqrt{1^2 + 1^2}}\\
&= \dfrac{|-4|}{\sqrt{2}}\\
&= \dfrac{4}{\sqrt{2}} \cdot \dfrac{\sqrt{2}}{\sqrt{2}}\\
&= \dfrac{4\sqrt{2}}{2} = 2\sqrt{2} \simeq 2.83
$$

$\delta(C, d) < 4$, le droite coupe le cercle en deux points.
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-eq-cercle-ex4>` et
{numref}`exercice %s<exercice:2-eq-cercle-ex5>`.
```

```{container} frame noprint
# Exemple {num2}`exemple`

Calculez les points d'intersection du cercle d'équation
$\Gamma: (x + 2)^2 + (y - 1) = 16$ et de la droite d'équation
$d: x - 2y + 8 = 0$.

$$
\left\{
\begin{aligned}
     x + y - 3 &=  0  \\
     (x + 2)^2 + (y - 1)^2 &=  16
\end{aligned}
\right.
\Longleftrightarrow
\left\{
\begin{aligned}
     y &=  -x + 3  \\
     (x + 2)^2 + (-x + 3 - 1)^2 &=  16
\end{aligned}
\right.
$$

$$
(x + 2)^2 + (-x + 3 - 1)^2 &=  16\\
(x + 2)^2 + (-x + 2)^2 &=  16\\
x^2 + 4x + 4 + x^2 - 4x + 4 &=  16\\
2x^2 + 8 &=  16\\
2x^2 - 8 &=  0\\
2(x^2 - 4) &=  0\\
2(x^2 - 4) &=  0 \implies x_{1,2} = \pm 2
$$

$y_1 = -2 + 3 = 1 \implies I_1(2; 1)$<br>
$y_2 = -(-2) + 3 = 5 \implies I_2(-2; 5)$<br>
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-eq-cercle-ex6>` et
{numref}`exercice %s<exercice:2-eq-cercle-ex7>`.
```

### Tangente à un cercle

````{admonition} Définition
:class: note
L'équation de la  tangente au cercle $\Gamma$ de centre $C(x_0 ; y_0)$ et de
rayon $r > 0$ au point $T(x_1; y_1)$ est donnée par

```{math}
:class: align-center
(x_1-x_0)(x-x_0) + (y_1-y_0)(y-y_0) = r^2
```
````

```{jsxgraph} defTangente
:style: width: 80%; border: none;
```

```{container} frame noprint
# Exemple {num2}`exemple`

Soit le cercle $\Gamma: (x + 2)^2 + (y - 4)^2 = 25$, calculez la droite
tangente à ce cercle au point $T({\color{purple}2}; {\color{green}1})$.

Vérifiez que $T \in \Gamma$:<br>
$({\color{purple}2} + 2)^2 + ({\color{green}1} - 4)^2 = 4^2 + (-3)^2 = 16 + 9 = 25$ Correct.

Le centre du cercle est $C(-2; 4)$.

Selon la définition ci-dessus:

$$
({\color{purple}2} - (-2))(x - (-2)) + ({\color{green}1} - 4)(y - 4) &= 25\\
4(x + 2) - 3(y - 4) &= 25\\
4x + 8 - 3y + 12 &= 25\\
4x - 3y - 5 &= 0
$$

L'équation de la tangente au cercle au point $T(2; 1)$ est $4x - 3y - 5 = 0$.
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-eq-cercle-ex8>` et
{numref}`exercice %s<exercice:2-eq-cercle-ex9>`.
```

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');

function cercle(board) {
  const O = board.create('point', [0, 0], {
    name: `\\(C(x_0;y_0)\\)`,
    label: {offset: [-5, -5]},
  });
  const c = board.create('circle', [O, 3], {
    name: `\\(\\Gamma\\)`, label: {offset: [5, 5]},
  });
  return {c, O};
}

attrs.page = [attrs.screen, {
    boundingbox: [-4.5, 4.5, 4.5, -4.5],
    pan: {enabled: false}, zoom: {enabled: false}, showFullscreen: true,
    axis: false, grid: false,
    defaults: {
        line: {withLabel: true, strokeWidth: 2},
        segment: {dash: 3},
        point: {
          withLabel: true, size: 1,
          label: {anchorY:'top', anchorx: 'middle'}
        },
        angle: {withLabel: false, radius: 0.3, fillOpacity: 0},
        circle: {
          withLabel: true, strokeColor: JXG.palette.black,
              label: {strokeColor: JXG.palette.black}
        },
    },
}];

render.defCercle = el => {
  return initBoard(el, [attrs.screen, attrs.page], board => {
    const {c, O} = cercle(board);
    const p = board.create('glider', [Math.cos(0), Math.sin(0), c], {
      name: `\\(P\\)`, label: {offset: [10, 10]},
    });
    board.create('segment', [O, p], {
      name: `\\(r\\)`, label: {offset: [0, 10]},
  });
});
};

render.intersection1 = el => {
  return initBoard(el, [attrs.nonInteractive, attrs.page], board => {
    const {c, O} = cercle(board);
    board.create('segment', [O, [3, 0]], {
      name: `\\(r\\)`, label: {offset: [0, 10]},
    });
    const d = board.create('line', [[-2, 1.5], [3, -1]], {
      name: `\\(d\\)`, label: {offset: [0, 0]},
    });
    board.create('intersection', [c, d, 1], {
      name: `\\(I_1\\)`, label: {offset: [-16, 5]},
    });
    board.create('intersection', [c, d, 0], {
      name: `\\(I_2\\)`, label: {offset: [5, -5]},
    });
  });
};

render.intersection2 = el => {
  return initBoard(el, [attrs.nonInteractive, attrs.page], board => {
    const {c, O} = cercle(board);
    board.create('segment', [O, [3, 0]], {dash: 3,
      name: `\\(r\\)`, label: {offset: [0, 10]},
    });
    const x = -1;
    const y = Math.sqrt(3 * 3 - x * x);
    const T = board.create('point', [x, y], {
      name: `\\(T\\)`, label: {offset: [0, 20]},
    });
    const r = board.create('segment', [[0, 0], T], {
      name: `\\(r\\)`, label: {offset: [10, 0]},
    });
    const d = board.create('perpendicular', [r, T], {
      name: `\\(d\\)`, label: {offset: [0, 0]},
    });
    board.create('angle', [d, r, [-3,2.5], [0,0]]);
  });
};

render.intersection3 = el => {
  return initBoard(el, [attrs.nonInteractive, attrs.page], board => {
    const {c, O} = cercle(board);
    board.create('segment', [O, [3, 0]], {
      name: `\\(r\\)`, label: {offset: [0, 10]},
    });
    const d = board.create('line', [[-3, 2], [0, 4]], {
      name: `\\(d\\)`, label: {offset: [0, 0]},
    });
  });
};

render.defTangente = el => {
  return initBoard(el, [attrs.page, {
    boundingbox: [-8, 5, 8, -4],
  }], board => {
    const rayon = 3;
    const O = board.create('point', [0, 0], {
      name: `\\(C\\)`,
      label: {offset: [-5, -5]},
    });
    const c = board.create('circle', [O, rayon], {
      name: `\\(\\Gamma\\)`, label: {offset: [5, 5]},
    });
    let T = board.create('glider', [-1, 2, c], {
      name: `\\(T\\)`, label: {offset: [-15, 15]},
    });
    const r = board.create('segment', [[0, 0], T], {
      name: `\\(r\\)`, label: {offset: [10, 0]},
    });
    const d = board.create('perpendicular', [r, T], {
      name: `\\(d\\)`, label: {position: '0.1fr left', offset: [0, 0]},
    });
    board.create('angle', [d, r, [-3,2.5], [0,0]]);
  });
};
</script>

## Exercices

### Exercice {num2}`exercice:2-eq-cercle-ex1`

Déterminez l'équation cartésienne canonique, puis développée des cercles de
centre $C$ et de rayon $r$ donnés.

{.columns-2  .lower-alpha-paren}
1. $C(1;-3)$ et $r = 4$
2. $C(-2;4)$ et $r = \sqrt{7}$
3. $C(0;0)$ et $r = 3$
4. $C(-1;2)$ et $r = 3\sqrt{5}$

```{block} solution
{.lower-alpha-paren}
1.  $(x-1)^2 + (y+3)^2 = 16 \iff x^2 - 2x + y^2 + 6y - 6 = 0$
2.  $(x+2)^2 + (y-4)^2 = 7 \iff x^2 + 4x + y^2 - 8y + 13 = 0$
3.  $x^2 + y^2 = 9 \iff x^2 + y^2 - 9 = 0$
4.  $(x+1)^2 + (y-2)^2 = 45 \iff x^2 + 2x + y^2 - 4y - 40 = 0$
```

### Exercice {num2}`exercice:2-eq-cercle-ex2`

Les équations suivantes représentent-elles des cercles? Si oui, déterminez leur
centre $C$ et leur rayon $r$.

{.columns-2  .lower-alpha-paren}
1. $x^2 + y^2 - 2x + 4y = 20$
2. $x^2 + y^2 - 2x + 4y + 14 = 0$
3. $x^2 + y^2 + 4x - 2y + 5 = 0$
4. $x^2 + y^2 + 3xy + 2y - 10 = 0$
5. $x^2 + y^2 + x = 0$
6. $x^2 + y^2 + 2x - 6y - 6 = 0$

```{block} solution
{.lower-alpha-paren .columns-2}
1.  $C(1;-2)$ et $r=5$
2.  Figure vide
3.  $C(-2;1)$ et $r=0$ (c'est un point)
4.  Pas un cercle
5.  $C(-\frac{1}{2};0)$ et $r=\dfrac{1}{2}$
6.  $C(-1;3)$ et $r=4$
```

### Exercice {num2}`exercice:2-eq-cercle-ex3`

Donnez l'équation cartésienne du cercle

{.lower-alpha-paren}
1.  de centre $C(2;-3)$ et de rayon $7$;
2.  de centre $C(6;-8)$ et passant par l'origine;
3.  de diamètre $AB$, avec $A(3;2)$ et $B(-1;6)$;
4.  de centre $C(1;-1)$ et tangent à la droite d'équation $5x + 9 = 12y$;
5.  passant par $A(3;1)$ et $B(-1;3)$ et dont le centre est sur la droite
    d'équation $3x = y + 2$;

```{block} solution
{.lower-alpha-paren .columns-2}
1. $(x-2)^2 + (y+3)^2 = 49$
2. $(x-6)^2 + (y+8)^2 = 100$
3. $(x-1)^2 + (y-4)^2 = 8$
4. $(x-1)^2 + (y+1)^2 = 4$
5. $(x-2)^2 + (y-4)^2 = 10$
```

### Exercice {num2}`exercice:2-eq-cercle-ex4`

Soient le point $A(3;9)$ et le cercle
$\Gamma$ d'équation $x^2 + y^2 - 26x + 30y + 313 = 0$. Quelle est la position de
$A$ par rapport à $\Gamma$? Déterminez la plus courte distance de $A$ à $\Gamma$.

```{block} solution
Le point est à l'extérieur du cercle et $d = 17$
```

### Exercice {num2}`exercice:2-eq-cercle-ex5`

Déterminez si la droite et le cercle d'équations données se coupent, sont
tangents ou ne se touchent pas.

{.lower-alpha-paren}
1. $y = 2x - 3$;  $\quad x^2 + y^2 - 3x + 2y = 3$
2. $x - 2y - 1 = 0$; $\quad x^2 + y^2 - 8x + 2y + 12 = 0$
3. $y = x + 10$; $\quad x^2 + y^2 = 1$

```{block} solution
{.lower-alpha-paren .columns-3}
1.  Ils se coupent
2.  Ils sont tangents
3.  Ils ne se touchent pas
```

### Exercice {num2}`exercice:2-eq-cercle-ex6`

Calculez les points d'intersection du cercle et de la droite d'équations données.

{.lower-alpha-paren}
1. $x^2 + y^2 = 25$; $\quad 2x - y - 5 = 0$
2. $x^2 + y^2 - 4x - 6y - 12 = 0$; $\quad 3x - 4y - 19 = 0$

```{block} solution
{.lower-alpha-paren .columns-2}
1.  $(0;-5)$ et $(4;3)$
2.  $(5;-1)$
```

### Exercice {num2}`exercice:2-eq-cercle-ex7`

Calculez les points d'intersection du cercle d'équation
$x^2 + y^2 + 15x - 12y + 36 = 0$ avec les axes de coordonnées.

```{block} solution
$(-12;0)$; $(-3;0)$; $(0;6)$
```

### Exercice {num2}`exercice:2-eq-cercle-ex8`

Vérifiez que le point $T$ est sur le cercle d'équation $\Gamma$, puis déterminez
l'équation de la tangente $d$ à $\Gamma$ passant par $T$.

{.lower-alpha-paren}
1. $T(2;-2)$;  $\quad \Gamma: (x-1)^2 + (y+3)^2 = 2$
2. $T(1;-2)$; $\quad \Gamma: x^2 + y^2 = 5$
3. $T(-3;1)$; $\quad \Gamma: x^2 + y^2 - 2x + 4y = 20$
4. $T(-3;0)$; $\quad \Gamma: x^2 + y^2 + 4x - 4y + 3 = 0$

```{block} solution
{.lower-alpha-paren .columns-2}
1.  $d: x + y = 0$
2.  $d: x - 2y - 5 = 0$
3.  $d: 4x - 3y + 15 = 0$
4.  $d: x + 2y + 3 = 0$
```

### Exercice {num2}`exercice:2-eq-cercle-ex9`

Montrez que les cercles d'équation $x^2 + y^2 = 49$ et
$x^2 + y^2 - 6x - 8y + 21 = 0$ sont tangents en un point $T$ à déterminer.

```{block} solution
$T\left(\dfrac{21}{5};\dfrac{28}{5}\right)$
```

### Challenge {nump}`challenge`

Donnez l'équation cartésienne du cercle

{.lower-alpha-paren}
1.  tangent à la droite d'équation $x + y = 4$ en $T(1;3)$ et dont le centre est
    sur l'axe $Ox$;
2.  passant par $A(-1;5)$, $B(-2;-2)$ et $C(5;5)$.

```{solution}
{.lower-alpha-paren .columns-2}
1. $(x+2)^2 + y^2 = 18$
2. $(x-2)^2 + (y-1)^2 = 25$
```

### Challenge {nump}`challenge`

Déterminez les équations des cercles qui ont leur centre sur la droite
$4x - 5y = 3$ et qui sont tangents aux deux droites d'équations

$$t_1: 2x = 3y + 10 \quad \text{ et } \quad t_2: 2y = 3x + 5$$

```{solution}
$(x-2)^2 + (y-1)^2 = \dfrac{81}{13} \quad$ et
$(x+8)^2 + (y+7)^2 = \dfrac{25}{13}$
```


## Solutions

```{blocks} solution
:class: allow-break-inside
```
