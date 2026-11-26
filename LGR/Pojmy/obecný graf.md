---
aliases: ["obecného grafu", "multigraf", "multigrafu", "smyčka", "smyčky", "paralelní hrany", "paralelní hrana", "prostý graf", "(V, E, ε)"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 13
zdroj: "handout 8, slajdy 6–7"
---

# obecný graf

> [!lidsky] Lidsky
> Graf, ve kterém hrany jsou samostatné objekty se jménem: mezi dvěma vrcholy jich smí být víc (paralelní hrany) a hrana smí vést z vrcholu do něj samého (smyčka).
>
> *Příklad:* V = {1, 2}, E = {a, b, c}, ε(a) = ε(b) = {1, 2}, ε(c) = {1}: a, b jsou paralelní, c je smyčka; d(1) = 4, d(2) = 2.

**Formálně:** G = (V, E, ε): V neprázdná konečná množina vrcholů, E konečná množina hran, ε přiřadí hraně e množinu {u, v} ⊆ V (u = v: smyčka; stejné ε: paralelní hrany); bez paralelních hran = prostý, prostý bez smyček = obyčejný graf

**Definice:** [[LGR 13 – Skóre grafu, podgrafy, izomorfismus a souvislost#^def-obecny-graf|přednáška 13, 19. 11. 2026]] · handout 8, slajdy 6–7
