% Copyright 2026 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

# Introduction - Géométrie vectorielle

```{metadata}
page-break-avoid-inside: 2
scripts:
  - src: chart.js
    type: module
```

## Exercice {nump}`exercice`

Un bateau descend le cours d'un fleuve avec une vitesse propre de
$v_{bateau}=20$ km/ (la vitesse affichée au compteur du bateau). La vitesse du
courant vaut $v_{courant}=5$ km/h et est représentée par des flèches sur l'image
ci-dessous.<br>
Dans chaque situation, représentez la vitesse du courant, du bateau et des
passagers par une flèche.

```{figure} images/riviere.png
:width: 90%
```

{.lower-alpha-paren}
1.  Dans quelle direction et avec quelle vitesse $v_{passagers}$, les passagers
    de ce bateau naviguent-ils pour un observateur au bord du fleuve?
    {vspace}`3lh`

    ```{solution}
    Comme le bateau va dans le même sens que le courant, les deux vitesses
    s'additionnent:
    $V_{passager1} = v_{bateau} + v_{courant} = 20 + 5 = 25$ km/h

    Les passagers se déplacent dans le sens du courant à une vitesse de $25$
    km/h.
    ```
2.  Le bateau remonte le cours du fleuve. Dans quelle direction et avec quelle
    vitesse $v_{passagers}$, les passagers de ce bateau naviguent-ils pour un
    observateur au bord du fleuve?
    {vspace}`3lh`

    ```{solution}
    Comme le bateau remonte le courant, il faut soustraire à la vitesse du
    bateau celle du courant:
    $V_{passager2} = v_{bateau} - v_{courant} = 20 - 5 = 15$ km/h

    Les passagers se déplacent dans le sens opposé au courant à une vitesse de
    $15$ km/h.
    ```
3.  Le bateau navigue perpendiculairement au courant du fleuve. Dans quelle
    direction et avec quelle vitesse $v_{passagers}$, les passagers de ce bateau
    naviguent-ils pour un observateur au bord du fleuve?
    {vspace}`3lh`

    ```{solution}
    Le bateau va se déplacer en diagonale.

    $v_{passager3} = \sqrt{20^2 + 5^5} = \sqrt{425} \simeq 20.6$ km/h (par
      Pythagore)

    $tan(\alpha) = \dfrac{20}{5} \implies \alpha = tan^{-1}(\frac{20}{5}) \simeq 76^\circ$ (par la trigo)

    Le bateau se déplace avec un angle de $76^\circ$ par rapport au sens du
    courant à une vitesse de $20.6$ km/h.
    ```

