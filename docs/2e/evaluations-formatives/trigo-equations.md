% Copyright 2026 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

# Trigonométrie 2

```{include} /_import/informatique/_include/entete-examen.export.md
```
```{class} align-center
**Détails des calculs obligatoires. Attention au soin.\
Réponse sous forme de valeur exacte simplifiée.\
Calculatrice et formulaires et tables autorisés.**
```
---

## Question {nump}`question`{points}`5`

La fonction $\cos(x)$ est représentée ci-dessous.

{.lower-alpha-paren}
1.  Représentez le plus précisément possible $g(x) = \cos(\dfrac{x}{2})$.

    ```{jsxgraph} exCos
    :style: width: 100%; border: none;
    ```
2.  Déterminez la période de $g(x)$
    {vspace}`2lh`
3.  Déterminez l'ensemble des zéros de $g(x)$.
    {vspace}`2lh`

````{solution}
{.lower-alpha-paren}
1.  ```{jsxgraph} exCosSol
    :style: width: 100%; border: none;
    ```
2.  La période de $f(x)$ est $4\pi$.
3.  $S = \left\{\pi + k \cdot 2\pi \mid k \in \mathbb{Z} \right\}$
````

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
const battrs = [attrs.screen, attrs.nonInteractive, {
    boundingBox: [-10, 3.5, 10, -3.5],
    grid: {majorStep: [Math.PI / 4, 0.5]},
    defaultAxes: {
        x: {ticks: {scale: Math.PI, scaleSymbol: 'π'}},
        y: {ticks: {minorTicks: 1}},
    },
}];
render.exCos = el => {
  return initBoard(el, battrs, board => {
    board.create('functiongraph', [x => Math.cos(x)], {withLabel: false});
  });
};
render.exCosSol = el => {
  return initBoard(el, battrs, board => {
    board.create('functiongraph', [x => Math.cos(x)], {
      dash: 2, withLabel: false
    });
    board.create('functiongraph', [x => Math.cos(x / 2)], {
      name: '\\(\\cos(\\frac{x}{2})\\)',
      label: {position: '0.75fr right'}
    });
  });
};
</script>

## Question {nump}`question`{points}`12`

Résolvez les équations suivantes (solutions exactes).

{.lower-alpha-paren .vsep-2}
1.  $\cos(\alpha) = -\dfrac{\sqrt{3}}{2}$
2.  $\tan(\alpha + 60^\circ) - 1 = 0$
3.  $\sin(3x) =  \sin(\dfrac{\pi}{3} + x)$
4.  $\tan(2x - \dfrac{\pi}{4}) = \sqrt{3}$
5.  $\sin(x) - \cos(3x) = 0$
6.  $2\cos^2(x) = 1 + \sin(x)$



`````{solution}
{.lower-alpha-paren .vsep-2}
1.  $\cos(\alpha) = -\dfrac{\sqrt{3}}{2}$<br>
    $\arccos(\cos(\alpha)) = \arccos(-\dfrac{\sqrt{3}}{2})$
    ```{list-grid} 1fr 1fr
    -   $\alpha_1  = 150^\circ +  k \cdot 360^\circ$
    -   $\alpha_2  = -150^\circ +  k \cdot 360^\circ$
    ```
    $S = \{150^\circ +  k \cdot 360^\circ | k \in \mathbb{Z}\} \cup \{-150^\circ +  k \cdot 360^\circ | k \in \mathbb{Z}\}$
2.  $\tan(\alpha + 60^\circ) - 1 = 0$<br>
    $\tan(\alpha + 60^\circ) = 1$<br>
    $$\arctan(\tan(\alpha + 60^\circ)) &= \arctan(1)\\
    \alpha + 60^\circ  &= 45^\circ +  k \cdot 180^\circ\\
    \alpha  &= -15^\circ +  k \cdot 180^\circ
    $$

    $S = \{-15^\circ +  k \cdot 180^\circ | k \in \mathbb{Z}\}$
3.  $\sin(3x) =  \sin(\dfrac{\pi}{3} + x)$<br>
    $\arcsin(\sin(3x)) =  \arcsin(\sin(\dfrac{\pi}{3} + x))$
    ```{list-grid} 1fr 1fr
    -   $$3x_1  &= \dfrac{\pi}{3} + x_1 +  k \cdot 2\pi\\
        2x_1  &= \dfrac{\pi}{3} + k \cdot 2\pi\\
        x_1  &= \dfrac{\pi}{6}  + k \cdot \pi
        $$

    -   $$3x_2  &= \pi - (\dfrac{\pi}{3} + x_2) +  k \cdot 2\pi\\
        3x_2  &= \pi - \dfrac{\pi}{3} - x_2 +  k \cdot 2\pi\\
        4x_2  &= \dfrac{2\pi}{3} +  k \cdot 2\pi\\
        x_2  &= \dfrac{\pi}{6} +  k \cdot \dfrac{\pi}{2}\\
        $$
    ```
    $S = \{\dfrac{\pi}{6} +  k \cdot \dfrac{\pi}{2} | k \in \mathbb{Z}\}$
4.  $\tan(2x - \dfrac{\pi}{4}) = \sqrt{3}$<br>
    $$\arctan(\tan(2x - \dfrac{\pi}{4})) &= \arctan(\sqrt{3})\\
    2x - \dfrac{\pi}{4}  &= \dfrac{\pi}{3} +  k \cdot \pi\\
    2x &= \dfrac{\pi}{4}  + \dfrac{\pi}{3} +  k \cdot \pi\\
    2x &= \dfrac{7\pi}{12} +  k \cdot \pi\\
    x &= \dfrac{7\pi}{24} +  k \cdot \dfrac{\pi}{2}\\
    $$

    $S = \{\dfrac{7\pi}{24} +  k \cdot \dfrac{\pi}{2} | k \in \mathbb{Z}\}$
5.  $\sin(x) - \cos(3x) = 0$<br>
    $\sin(x) = \cos(3x)$<br>
    $\cos(\dfrac{\pi}{2}-x) = \cos(3x)$<br>
    $\arccos(\cos(\dfrac{\pi}{2}-x)) =  \arccos(\cos(3x))$
    ```{list-grid} 1fr 1fr
    -   $$\dfrac{\pi}{2}-x_1 &= 3x_1 +  k \cdot 2\pi\\
        -4x_1  &= -\dfrac{\pi}{2} + k \cdot 2\pi\\
        x_1  &= \dfrac{\pi}{8}  + k \cdot \dfrac{\pi}{2}
        $$

    -   $$\dfrac{\pi}{2}-x_2 &= -3x_2 +  k \cdot 2\pi\\\
        2x_2  &= - \dfrac{\pi}{2} +  k \cdot 2\pi\\
        x_2  &= - \dfrac{\pi}{4} +  k \cdot \pi
        $$
    ```

    $S = \{\dfrac{\pi}{8}  + k \cdot \dfrac{\pi}{2} | k \in \mathbb{Z}\} \cup \{-\dfrac{\pi}{4} +  k \cdot \pi | k \in \mathbb{Z}\}$
6.  $2\cos^2(x) = 1 + \sin(x) \qquad \qquad \qquad$ avec $\cos^2(x) = 1 - \sin^2(x)$<br>
    $2(1- \sin^2(x)) = 1 + \sin(x)$<br>
    $2- 2\sin^2(x) = 1 + \sin(x)$<br>
    $0 = 2\sin^2(x) + \sin(x) - 1$<br>
    On pose $y = \sin(x)$<br>
    $2y^2 + y - 1 = 0 \implies (2y^2 + 2y - y - 1) = 0 \implies 2y(y + 1) - (y + 1) = 0 \implies (2y -1)(y + 1)=0$<br>
    ```{list-grid} 1fr 1fr
    -   $$2y -1 &= 0\\
        2\sin(x) -1 &= 0\\
        \sin(x)  &= \dfrac{1}{2}\\
        x_1 &= \dfrac{\pi}{6} + k \cdot 2\pi \quad \text{ou}\\
        x_2 &= \pi - \dfrac{\pi}{6} + k \cdot 2\pi \\
        &= \dfrac{5\pi}{6} + k \cdot 2\pi
        $$

    -   $$y + 1 &= 0\\\
        \sin(x) + 1 &= 0\\
        \sin(x)  &= -1\\
        x_3 &= -\dfrac{\pi}{2} + k \cdot 2\pi
        $$
    ```

    $S = \{\dfrac{\pi}{6} + k \cdot 2\pi | k \in \mathbb{Z}\} \cup \{\dfrac{5\pi}{6} + k \cdot 2\pi | k \in \mathbb{Z}\} \cup \{-\dfrac{\pi}{2} + k \cdot 2\pi | k \in \mathbb{Z}\}$
`````

## Question {nump}`question`{points}`8`

Déterminez la longueur $x$ dans la figure ci-dessous.

```{jsxgraph} triangles4Exa
:style: width: 50%; border: none;
```

<script type="module">
const {attrs, initBoard, JXG, render} = await tdoc.import('jsxgraph.js');
render.triangles4Exa = el => {
  return initBoard(el, [attrs.print, {
    boundingbox: [-2, 5.5, 9, -1],
    axis: false, grid: false,
    defaults: {
      segment: {strokeColor: JXG.palette.black, strokeWidth: 1},
      line: {strokeColor: JXG.palette.black, strokeWidth: 1},
      point: {size: 0, withLabel: true},
      angle: {
        strokeColor: JXG.palette.black, fillColor: JXG.palette.black,
        radius: 0.7,
        fillOpacity: 0.2, strokeWidth: 1,
        label: {
          strokeColor: JXG.palette.black, anchorX: 'middle', anchorY: 'middle',
        },
      },
    },
  }], board => {
    const A = board.create('point', [0, 0], {
      name: '\\(A\\)',
      label: {anchorX: 'right', anchorY: 'middle', offset: [-3,0]},
    });
    const B = board.create('point', [8, 0], {
      name: '\\(B\\)',
      label: {anchorX: 'left', anchorY: 'middle', offset: [3,0]},
    });
    const C = board.create('point', [0, 5], {
      name: '\\(C\\)',
      label: {anchorX: 'right', anchorY: 'middle', offset: [-3,0]},
    });
    const D = board.create('point', [0, 3], {
      name: '\\(D\\)',
      label: {anchorX: 'right', anchorY: 'middle', offset: [-3,0]},
    });
    const P = board.create('point', [0, 2], {visible: false});
    const AB = board.create('segment', [A, B], {
      name: '\\(200\\)', withLabel: true,
      label: {anchorX: 'middle', anchorY: 'top', offset: [0,-3]},
    });
    const y = board.create('parallel', [AB, P], {visible:false});
    const BC = board.create('segment', [B, C]);
    const E = board.create('intersection', [y, BC, 0], {
      name: '\\(E\\)',
      label: {anchorX: 'left', anchorY: 'middle', offset: [5,5]},
    });
    board.create('segment', [A, D], {
      name: '\\(80\\)', withLabel: true,
      label: {anchorX: 'right', anchorY: 'middle', offset: [-5,0]},
    });
    board.create('segment', [C, D]);
    board.create('segment', [A, E], {
      name: '\\(140\\)', withLabel: true,
      label: {anchorX: 'middle', anchorY: 'middle', offset: [-15,7]},
    });
    board.create('segment', [D, E], {
      name: '\\(120\\)', withLabel: true,
      label: {anchorX: 'middle', anchorY: 'middle', offset: [-15,12]},
    });
    board.create('segment', [B, E], {
      name: '\\(110\\)', withLabel: true,
      label: {anchorX: 'middle', anchorY: 'middle', offset: [15,5]},
    });
    board.create('segment', [C, E], {
      name: '\\(x\\)', withLabel: true,
      label: {anchorX: 'middle', anchorY: 'middle', offset: [15,5]},
    });
  });
};
</script>

`````{solution}
Thm du cosinus pour calculer $\epsilon_1$:<br>
$200^2=140^2+110^2-2 \cdot 140 \cdot 110 \cdot \cos(\epsilon_1)$<br>
$\epsilon_1 = \arccos\left(\dfrac{140^2+110^2-200^2}{2 \cdot 140 \cdot 110}\right) = \arccos(-0.27) = 105.63^\circ$<br>
Thm du cosinus pour calculer $\epsilon_2$:<br>
$\epsilon_2 = \arccos\left(\dfrac{140^2+120^2-80^2}{2 \cdot 140 \cdot 120}\right) = \arccos(0.82) = 34.77^\circ$<br>
$\epsilon_3 = 180^\circ - 105.63^\circ - 34.77^\circ = 39.59^\circ$<br>
Thm du cosinus pour calculer $\delta_1$:<br>
$\delta_1 = \arccos\left(\dfrac{80^2+120^2-140^2}{2 \cdot 80 \cdot 120}\right) = \arccos(0.0625) = 86.42^\circ$<br>
$\delta_2 = 180^\circ - 86.42^\circ = 93.58^\circ$<br>
$\gamma = 180^\circ - 39.59^\circ - 93.58^\circ = 46.82^\circ$<br>
Thm du sinus: $\dfrac{120}{\sin(46.82^\circ)}=\dfrac{y}{\sin(39.59^\circ)}=\dfrac{x}{\sin(93.58^\circ)}$<br>
$\implies x = \dfrac{120 \cdot \sin(93.58^\circ)}{\sin(46.82^\circ)} = 164.24$<br>
`````


