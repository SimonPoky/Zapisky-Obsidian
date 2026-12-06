---
aliases: ["minimální kostry", "minimální kostru", "minimum spanning tree"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 10, slajd 12"
---

# minimální kostra

> [!lidsky] Lidsky
> Nejlevnější ze všech koster ohodnoceného souvislého grafu. Existuje vždy (koster je konečně mnoho), ale nemusí být jediná.
>
> *Příklad:* graf s hranami 13 (1), 34 (1), 14 (2), 12 (3), 23 (3), 35 (4), 25 (5), 24 (6) má dvě minimální kostry ceny 9: {13, 34, 12, 35} a {13, 34, 23, 35}.

**Formálně:** G = (V, E) souvislý graf s cenami c : E → ℝ⁺: kostra K = (V, L) je minimální ⟺ Σ_{e ∈ L} c(e) ≤ c(K′) pro každou kostru K′ grafu G

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-minimalni-kostra|přednáška 15, 3. 12. 2026]] · handout 10, slajd 12
