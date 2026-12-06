---
aliases: ["dist(u, v)", "vzdálenost v grafu"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 14
zdroj: "handout 8, slajd 22"
---

# vzdálenost vrcholů

> [!lidsky] Lidsky
> Kolik nejméně hran musíš přejít z u do v. Chová se jako obyčejná vzdálenost: nezáporná, symetrická, s trojúhelníkovou nerovností (metrika).
>
> *Příklad:* v grafu ({1, …, 7}, {12, 13, 23, 24, 35, 46, 56, 67}) je dist(1, 7) = 4 (1 − 2 − 4 − 6 − 7) a dist(3, 4) = 2 (přes 2).

**Formálně:** G = (V, E) souvislý graf, u, v ∈ V ⇒ dist(u, v) = délka nejkratší cesty z u do v; dist je metrika na V: dist(u, v) ≥ 0 a = 0 ⟺ u = v; dist(u, v) = dist(v, u); dist(u, v) ≤ dist(u, w) + dist(w, v)

**Definice:** [[LGR 14 – Doplněk grafu, vzdálenost a stromy#^def-vzdalenost|přednáška 14, 26. 11. 2026]] · handout 8, slajd 22
