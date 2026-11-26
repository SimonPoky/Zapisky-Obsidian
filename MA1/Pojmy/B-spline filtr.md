---
aliases: ["kubický B-spline filtr", "B-spline", "Bspline"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 16
zdroj: "handout 9A, slajd 11"
---

# B-spline filtr

> [!lidsky] Lidsky
> Čtyřikrát po sobě klouzavý průměr krabičkou (tent ⋆ tent). Hladký zvon na [−2; 2] z kubických kousků, vyhlazuje jemněji než stříška.
>
> *Příklad:* Bspline(0) = ⅙(−3 + 3 + 3 + 1) = ⅔, Bspline(1) = ⅙, Bspline(2) = 0.

**Formálně:** Bspline = box½ ⋆ box½ ⋆ box½ ⋆ box½ = tent ⋆ tent; Bspline(x) = ⅙(−3(1 − |x|)³ + 3(1 − |x|)² + 3(1 − |x|) + 1) pro |x| ≤ 1, ⅙(2 − |x|)³ pro 1 ≤ |x| ≤ 2, jinak 0

**Definice:** [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí#^def-b-spline|přednáška 16, 19. 11. 2026]] · handout 9A, slajd 11
