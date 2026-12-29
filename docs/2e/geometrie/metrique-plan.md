% Copyright 2026 Caroline Blank <caro@c-space.org>
% Copyright 2025 Nicolas Martignoni
% Copyright 2025 David Rueda
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{metadata}
page-break-force: 2
page-break-avoid-inside: 3
```

# Questions métriques dans le plan

```{container} frame noprint instructor
{xopp}`Corrigés détaillés <corriges/metrique-plan.xopp>`
```

## Théorie

### Distance d'un point à une droite


````{admonition} Définition
:class: note
Soient $d$ une droite d'équation $ax + by + c = 0$ et $A$ un point de cette
droite et soit $P(x_0;y_0)$ un point du plan. La distance de $P$ à $d$ est
donnée par

```{math}
:class: align-center
\delta(P;d) = \dfrac{\bigl| \overrightarrow{AP} \cdot \vec{n} \bigr|}{\| \vec{n} \|} = \dfrac{\bigl| ax_0 + by_0 + c \bigr|}{\sqrt{a^2+b^2}},
```
où le vecteur $\vec{n} = \begin{pmatrix} a\\ b \end{pmatrix}$ est un **vecteur
normal** (orthogonal) à $d$.
````

```{jsxgraph} distance
:style: width: 80%; border: none;
```

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
render.proj = el => {
  return initBoard(el, [attrs.print, {
    boundingbox: [-3, 4.5, 9, -1],
    axis: false, grid: false,
    defaults: {
      segment: {dash: 2, strokeWidth: 1},
    },
  }], board => {
    const P = board.create('point', [6,1], {
      withLabel: true,
      name: `\\(P\\)`, label: {offset: [-10, -20]},
    });
    const B = board.create('point', [0, 0]);
    const A = board.create('point', [1, 3], {
      withLabel: true,
      name: `\\(A\\)`, label: {offset: [0, 10]},
    });
    const AP = board.create('arrow', [A, P], {
      name: `\\(\\overrightarrow{AP}\\)`,
      label: {position: '0.4fr left', distance: 0.5},
    });
    const PB = board.create('line', [P, B]);
    const Pd = board.create('orthogonalprojection', [A, PB], {
      name: `\\(P'\\)`, label: {offset: [-10, -20]},
    });
    board.create('line', [A, Pd], {dash: 3});
    const APd = board.create('line', [A, Pd], {
      name: '\\(d\\)', withLabel: true, label: {offset: [-20, -5]},
      dash: 3,
    });
    board.create('arrow', [P, B], {
      name: `\\(\\vec{n}\\)`,
      label: {position: '0.6fr left', distance: 2},
    });
  });
};
</script>

`````{admonition} Démonstration
:class: attention, dropdown
````{list-grid} 1fr 1fr
- $$
  \delta(P; d) &= \| \overrightarrow{PP'} \| \\
  &= \bigl\| \frac{\overrightarrow{PA} \cdot \vec{n}}{\| \vec{n} \|^2} \cdot \vec{n} \bigr\| \\
  &= \bigl\| \frac{\overrightarrow{PA} \cdot \vec{n}}{\| \vec{n} \|} \cdot \dfrac{\vec{n}}{\| \vec{n} \|} \bigr\| \\
  &= \frac{| \overrightarrow{PA} \cdot \vec{n} |}{\| \vec{n} \|} \\
  &= \frac{| \overrightarrow{AP} \cdot \vec{n} |}{\| \vec{n} \|} \\
  $$
- ```{jsxgraph} proj
  :style: width: 80%; border: none;
  ```
  $\dfrac{\vec{n}}{\| \vec{n} \|}$ est un vecteur unitaire, sa norme vaut $1$.
  $|\overrightarrow{PA} \cdot \vec{n}| = |\overrightarrow{AP} \cdot \vec{n}|$,
  car la valeur absolue ne tient pas compte du signe.
````
Soit $A(x_A; y_A)$.

$A \in d \implies d: ax_A + by_A + c = 0 \implies c = -(ax_A + by_A)$

$$\overrightarrow{AP} \cdot \vec{n} &= \begin{pmatrix}  x_0 - x_A\\ y_0 - y_A \end{pmatrix} \cdot \begin{pmatrix}  a\\ b \end{pmatrix} \\
&= (x_0-x_A) \cdot a + (y_0 - y_A) \cdot b \\
&= ax_0 - ax_A + by_0 - by_A \\
&= ax_0 + by_0 - (ax_A + by_A) \\
&= ax_0 + by_0 - c$$
`````

```{container} frame noprint
# Exemple {num2}`exemple`

Soit la droite $d$ d'équation $d: 3x + 4y - 5 = 0$, calculez la distance de la
droite au point $P(-2; 1)$.

$$
\delta(P;d) &= \dfrac{\bigl| ax_0 + by_0 + c \bigr|}{\sqrt{a^2+b^2}} \\
&= \dfrac{\bigl| 3 \cdot (-2) + 4 \cdot 1 - 5 \bigr|}{\sqrt{3^2+4^2}} \\
&= \dfrac{\bigl| -6 + 4 - 5 \bigr|}{\sqrt{9+16}} \\
&= \dfrac{\bigl| -7 \bigr|}{\sqrt{25}} \\
&= \dfrac{7}{5} = 1.4
$$
```

```{container} frame noprint
# Exemple {num2}`exemple`

Soit la droite d sous forme paramétrique
$d: \left\{
    \begin{aligned}
         x &=   3 - \lambda   \\
         y &=  1 + 2\lambda
    \end{aligned}
    \right.
$, calculez la distance de la droite $d$ au point $P(2; 0)$.

$\overrightarrow{OA} = \begin{pmatrix}  3\\ 1 \end{pmatrix}$

$\overrightarrow{AP} = \begin{pmatrix}  2 - 3\\ 0 - 1 \end{pmatrix} = \begin{pmatrix} -1\\ -1 \end{pmatrix}$

$\overrightarrow{d} = \begin{pmatrix}  -1\\ 2 \end{pmatrix}$

Un vecteur normal à $\vec{d}$ est $\vec{n} = \begin{pmatrix}  -d_2\\ d_1 \end{pmatrix} = \begin{pmatrix}  -2\\ -1 \end{pmatrix}$

$$\delta(P;d) &= \dfrac{\bigl| \overrightarrow{AP} \cdot \vec{n} \bigr|}{\| \vec{n} \|} \\
&=\dfrac{\bigl| \begin{pmatrix} -1\\ -1 \end{pmatrix} \cdot \begin{pmatrix}  -2\\ -1 \end{pmatrix} \bigr|}{\sqrt{(-2)^2 + (-1)^2}} \\
&= \dfrac{\bigl| -1 \cdot (-2) + (-1) \cdot (-1)|}{\sqrt{4 + 1}} \\
&= \dfrac{3}{\sqrt{5}} = \dfrac{3\sqrt{5}}{5} \simeq 1.34 \\
$$
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-metr-plan-ex1>`,
{numref}`exercice %s<exercice:2-metr-plan-ex2>`,
{numref}`exercice %s<exercice:2-metr-plan-ex3>`,
{numref}`exercice %s<exercice:2-metr-plan-ex4>`,
{numref}`exercice %s<exercice:2-metr-plan-ex5>` et
{numref}`exercice %s<exercice:2-metr-plan-ex6>`.
```

### Bissectrices de deux droites

````{admonition} Définition
:class: note
Soient $d_1$ et $d_2$ deux droites sécantes, d'équations
$d_1: a_1x + b_1y + c_1 = 0$ et $d_2: a_2x + b_2y + c_2 = 0$.
Les équations des bissectrices de $d_1$ et $d_2$ sont données par

```{math}
:class: align-center
\dfrac{a_1x + b_1y + c_1}{\sqrt{a_1^2+b_1^2}} = \pm \dfrac{a_2x + b_2y + c_2}{\sqrt{a_2^2+b_2^2}}
```
````

```{jsxgraph} bissectrices
:style: width: 50%; border: none;
```

```{container} frame noprint
# Exemple {num2}`exemple`

Soient deux droites $d_1: 4x + 3y + 2 = 0$ et
$d_2: y = -\dfrac{3}{4}x + \dfrac{1}{8}$,
déterminez les équations des bissectrices $b_1$ et $b_2$ de ces deux droites.

Pour appliquer le théorème précédent, il est nécessaire d'utiliser les équations
cartésiennes implicites.

$$
d_2: \quad &y = -\dfrac{3}{4}x + \dfrac{1}{8}\\
&8y = -6x + 1\\
&6x + 8y - 1 = 0
$$

L'équation $b_1$:
$$
\dfrac{4x + 3y + 2}{\sqrt{4^2+3^2}} &= \dfrac{6x + 8y - 1}{\sqrt{6^2+8^2}}\\
\dfrac{4x + 3y + 2}{\sqrt{25}} &= \dfrac{6x + 8y - 1}{\sqrt{100}}\\
\dfrac{4x + 3y + 2}{5} &= \dfrac{6x + 8y - 1}{10}\\
2(4x + 3y + 2) &= 6x + 8y - 1\\
8x + 6y + 4 &= 6x + 8y - 1\\
b_1: \quad\quad 2x - 2y + 5 &= 0
$$

L'équation $b_2$:
$$
\dfrac{4x + 3y + 2}{\sqrt{4^2+3^2}} &= -\dfrac{6x + 8y - 1}{\sqrt{6^2+8^2}}\\
\dfrac{4x + 3y + 2}{\sqrt{25}} &= -\dfrac{6x + 8y - 1}{\sqrt{100}}\\
\dfrac{4x + 3y + 2}{5} &= -\dfrac{6x + 8y - 1}{10}\\
2(4x + 3y + 2) &= -(6x + 8y - 1)\\
8x + 6y + 4 &= -6x - 8y + 1\\
b_2: \quad\quad 14x + 14y + 3 &= 0
$$
```

```{container} frame noprint instructor
-> {numref}`exercice %s<exercice:2-metr-plan-ex7>`,
{numref}`exercice %s<exercice:2-metr-plan-ex8>` et
{numref}`exercice %s<exercice:2-metr-plan-ex9>`.
```

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');

attrs.page = [attrs.screen, {
  axis: false, grid: false,
  defaults: {
    point: {label: {anchorX: 'middle', anchorY: 'top'}},
    angle: {withLabel: false, radius: 0.3, fillOpacity: 0},
    segment: {withLabel: false, strokeWidth: 1},
  },
}];

render.distance = el => {
  return initBoard(el, [attrs.page, {
    boundingbox: [-3, 5, 12, -2],
  }], board => {
    const A = board.create('point', [0, 0], {
      withLabel: true, name: `\\(A\\)`,
      label: {offset: [0, 0]},
    });
    const P = board.create('point', [5, 2], {
      withLabel: true, name: `\\(P\\)`,
      highlight: true, fixed: false, size: 1, strokewidth: 1,
      highlightStrokeWidth: 14, highlightStrokeOpacity: 0.2,
      highlightStrokeColor: JXG.palette.blue, highlightFillColor: JXG.palette.blue
    });
    const d = board.create('line', [A, [3, -0.5]], {
      name: '\\(d\\)', withLabel: true,
      label: {anchorX: 'middle', anchorY: 'top', position: '0.02fr left'},
    });
    const AP = board.create('arrow', [A, P], {withLabel: false});
    const Pd = board.create('orthogonalprojection', [P, d], {
      name: '\\(P\'\\)', label: {offset: [0, -5]},
    });
    board.create('segment', [P, Pd], {
      withLabel: true, name: '\\(\\delta(P;d)\\)', label: {offset: [5, -5]},
    });
    board.create('angle', [P, Pd, A]);
    const N1 = board.create('point', [10, 1], {
      fixed: false, highlight: true,
      size: 8, strokewidth: 0, fillOpacity: 0, highlightStrokeWidth: 0,
      highlightFillOpacity: 0.7,
    });
    const N2 = board.create('orthogonalprojection', [N1, d], {
      size: 0, withLabel: false,
    });
    board.create('arrow', [N2, N1], {
      name: '\\(\\vec{n}\\)', label: {position: '0.4fr right'},
    });
  });
};

render.bissectrices = el => {
  return initBoard(el, [attrs.page, attrs.nonInteractive, {
    boundingbox: [-3, 5, 8, -2],
    axis: false, grid: false,
    defaults: {
      line: {withLabel: true},
      orthogonalprojection: {size: 0, withLabel: false},
    },
  }], board => {
    const O = board.create('point', [0, 0]);
    const A = board.create('point', [-2, 0.3]);
    const B = board.create('point', [-2, -1]);
    const C = board.create('point', [4, -0.6]);
    const d1 = board.create('line', [O, A], {
      name: '\\(d_1\\)', label: {offset: [0, 10]},
    });
    const d2 = board.create('line', [O, B], {
      name: '\\(d_2\\)', label: {offset: [0, -5]},
    });
    const b1 = board.create('bisector', [A, O, B], {
      dash: 3, strokeWidth: 2, name: '\\(b_1\\)', label: {offset: [0, 10]},
    });
    const b2 = board.create('bisector', [B, O, C], {
      dash: 3, strokeWidth: 2, name: '\\(b_2\\)',
      label: {position: '0.1fr right', offset: [15, 0]},
    });
    const l = board.create('line', [[5, 0], [4, 4]], {
      strokeWidth: 0, withLabel: false,
    });
    const P = board.create('intersection', [b1, l], {
      withLabel: true, size: 1, name: '\\(P\\)', label: {offset: [8, 0]},
    });
    const Pd1 = board.create('orthogonalprojection', [P, d1]);
    const l1 = board.create('segment', [P, Pd1]);
    board.create('ticks', [l1],
                 {ticksDistance: 0.75, face: '|', minorTicks: 0});
    board.create('angle', [P, Pd1, O]);
    const Pd2 = board.create('orthogonalprojection', [P, d2]);
    const l2 = board.create('segment', [P, Pd2]);
    board.create('ticks', [l2], {ticksDistance: 0.75, minorTicks: 0});
    board.create('angle', [O, Pd2, P]);
  });
};
</script>

## Exercices

### Exercice {num2}`exercice:2-metr-plan-ex1`

Dans le plan sont donnés l'équation d'une droite $d$ et un point $P$.
Calculez la distance du point $P$ à la droite $d$.

{.columns-2  .lower-alpha-paren}
1. $d: y = -2x + 4$; $P(-7;-5)$
2. $d: 3x + 2y - 1 = 0$; $P(4;2)$
3. $d: \begin{pmatrix}x\\y\end{pmatrix} = \begin{pmatrix}2\\6\end{pmatrix} + \lambda \cdot \begin{pmatrix}2\\1\end{pmatrix}$; $P(6;-1)$
4. $d: y = -x + 4$; $P(5;2)$
5. $d: x = 2$; $P(-1;1)$
6. $d: y = x - 4$; $P(6;-4)$

```{block} solution
{.columns-3  .lower-alpha-paren}
1.  $\dfrac{23\sqrt{5}}{5} \approx 10.29$
2.  $\dfrac{15\sqrt{13}}{13} \approx 4.16$
3.  $\dfrac{18\sqrt{5}}{5} \approx 8.05$
4.  $\dfrac{3\sqrt{2}}{2} \approx 2.12$
5.  $3$
6.  $3\sqrt{2} \approx 4.24$
```

### Exercice {num2}`exercice:2-metr-plan-ex2`

Calculez l'aire d'un carré dont l'un des sommets est $A(2;-5)$ et dont l'un des
côtés a pour support la droite $d: x = 2y + 7$.

```{block} solution
$5$
```

### Exercice {num2}`exercice:2-metr-plan-ex3`

Calculez l'aire d'un rectangle connaissant le sommet $A(-2;1)$ et les équations
des droites formant deux côtés non parallèles: $3x = 2y + 5$ et
$4x + ay + 14 = 0$.

```{block} solution
$6$
```

### Exercice {num2}`exercice:2-metr-plan-ex4`

Calculez la distance qui sépare les droites d'équation $4x - 3y = 8$ et
$8x = 6y$, après avoir vérifié leur parallélisme.
Déterminez l'équation de la droite $d$ située à équidistance de ces deux droites.

```{block} solution
$\dfrac{8}{5}$; $ \quad d: 4x - 3y = 4$
```

### Exercice {num2}`exercice:2-metr-plan-ex5`

Déterminez les équations des droites situées à distance $1$ de la droite
$4x - 3y = 8$.

```{block} solution
$4x - 3y - 13 = 0$; $ \quad 4x - 3y - 3 = 0$
```

### Exercice {num2}`exercice:2-metr-plan-ex6`

Calculez la distance au point $P$ de la droite $d$ passant par $A$ et $B$, puis
calculez les coordonnées de la projection orthogonale $P'$ de $P$ sur la droite
$d$ et enfin celles de l'image $P''$ de $P$ par la symétrie d'axe $d$ pour

{.columns-2  .lower-alpha-paren}
1. $A(1; 2)$, $B(4; 6)$ et $P (2; 1)$;
2. $A(-1; 6)$, $B(4; -6)$ et $P (3; 2)$.

```{block} solution
{.lower-alpha-paren}
1. $\delta(P,d) = \dfrac{7}{5}$; $ \qquad P'\Bigl(\dfrac{22}{25};\dfrac{46}{25}\Bigr)$; $ \qquad P''\Bigl({-\dfrac{6}{25}};\dfrac{67}{25}\Bigr)$
2. $\delta(P,d) = \dfrac{28}{13}$; $ \qquad P'\Bigl(\dfrac{171}{169};\dfrac{198}{169}\Bigr)$; $ \qquad P''\Bigl({-\dfrac{165}{169}};\dfrac{58}{169}\Bigr)$
```

### Exercice {num2}`exercice:2-metr-plan-ex7`

Calculez les équations des bissectrices des droites d'équations ci-dessous.

{.lower-alpha-paren}
1. $x + 2y = 7$ et $4x - 2y - 9 = 0$
2. $2x = 3y + 5$ et $4y = 6x + 7$
3. Axe $Oy$ et $y = \dfrac{4}{3}x$
4. $x = 3y - 5$ et $\left\{ \begin{aligned}
     x &= -4 -  \lambda \\
     y &=  3 - 3\lambda
  \end{aligned}\right.$

```{block} solution
{.lower-alpha-paren}
1.  $b_1: 2x - 6y + 5 = 0$; $ \qquad b_2: 6x + 2y - 23 = 0$
2.  $b_1: 2x + 2y + 17 = 0$; $ \qquad b_2: 10x - 10y - 3 = 0$
3.  $b_1: y = 3x$; $ \qquad b_2: y = -\dfrac{x}{3}$
4.  $b_1: y = -x - 5$; $ \qquad b_2: y = x + 5$
```

### Exercice {num2}`exercice:2-metr-plan-ex8`

Soient les droites $d_1: y = x$ et $d_2: 3x + 4y - 12 = 0$, déterminez un point
de $d_1$ situé à la même distance de $d_2$ et de l'axe $Ox$.

```{block} solution
$(1;1)$ ou $(6;6)$
```

### Exercice {num2}`exercice:2-metr-plan-ex9`

Déterminez les équations des bissectrices intérieures du triangle $ABC$, avec
$A(-5;-5)$, $B(-5;10)$ et $C(15;-5)$.

```{block} solution
$x - y = 0$; $ \qquad 2x + y = 0$; $ \qquad x + 3y = 0$
```

### Challenge

Calculez les coordonnées du centre et le rayon du cercle inscrit dans le
triangle dont les côtés sont formés par les droites d'équation
```{math}
:class: align-center
3y = 4x + 24, \quad 12x + 5y = 33 \quad \text{et} \quad 3x + 4y + 11 = 0.
```

```{solution}
Centre: $C\left(-\dfrac{11}{10}; \dfrac{17}{10}\right)$; rayon: $r = \dfrac{29}{10}$
```

## Solutions

```{blocks} solution
:class: allow-break-inside
```

