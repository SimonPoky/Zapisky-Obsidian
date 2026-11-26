---
aliases: ["cesty", "cestu", "cestou", "cest", "Pn", "P_n", "triviální cesta", "délka cesty", "len(Pₙ)"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 13
zdroj: "handout 8, slajdy 15–19"
---

# cesta

> [!lidsky] Lidsky
> Jako graf: tečky navlečené na provázek, Pₙ má n hran a n + 1 vrcholů. V grafu: procházka, ve které se neopakuje žádný vrchol (ani hrana); smí jen skončit tam, kde začala.
>
> *Příklad:* P₄ = ({0, …, 4}, {01, 12, 23, 34}) má délku 4; P₀ je jeden vrchol. V grafu ({1, …, 7}, {12, 23, 14, 25, 26, 45, 56, 67}) je 1 − 2 − 3 cesta, 1 − 2 − 5 − 6 − 2 − 3 není (2 se opakuje).

**Formálně:** graf Pₙ (n ≥ 0) izomorfní ({0, …, n}, {{0, 1}, …, {n − 1, n}}), len(Pₙ) = n = počet hran; cesta v grafu = tah, ve kterém se neopakují vrcholy (výjimka v₀ = vₖ), alternativně (pro otevřenou cestu) podgraf izomorfní Pₜ

**Definice:** [[LGR 13 – Skóre grafu, podgrafy, izomorfismus a souvislost#^def-cesta-kruznice|přednáška 13, 19. 11. 2026]] · v grafu: [[LGR 13 – Skóre grafu, podgrafy, izomorfismus a souvislost#^def-tah-cesta|slajd 18]] · handout 8, slajdy 15–19
