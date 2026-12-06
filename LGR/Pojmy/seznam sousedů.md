---
aliases: ["seznamy sousedů", "seznam incidentních hran", "seznamy incidentních hran"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 9, slajd 9"
---

# seznam sousedů

> [!lidsky] Lidsky
> Pro každý vrchol seznam hran, které z něj vedou (nebo jeho sousedů). Každá hrana {i, j} je v seznamu i i j, součet délek je 2m.
>
> *Příklad:* graf s hranami 12, 23, 13, 34: 1: 2, 3; 2: 1, 3; 3: 1, 2, 4; 4: 3 (součet délek 8 = 2 · 4).

**Formálně:** pro každé v ∈ V seznam hran incidentních s v (varianta: sousedních vrcholů); paměť O(n + m), test hrany {i, j} O(d(i)) ≤ O(n)

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-seznam-hran|přednáška 15, 3. 12. 2026]] · handout 9, slajd 9
