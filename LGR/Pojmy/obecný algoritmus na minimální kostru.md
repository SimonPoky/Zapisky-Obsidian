---
aliases: ["obecný algoritmus", "obecného algoritmu"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 10, slajdy 13–16"
---

# obecný algoritmus na minimální kostru

> [!lidsky] Lidsky
> Začni s n osamělými vrcholy a v každém kroku spoj dvě komponenty hranou, která je pro aspoň jednu z nich nejlevnější hranou trčící ven. Po n − 1 krocích máš minimální kostru.
>
> *Příklad:* v grafu 13 (1), 34 (1), 14 (2), 12 (3), 23 (3), 35 (4), 25 (5), 24 (6): {5} vezme 35, {1} vezme 13, {4} vezme 34, {2} vezme 23; kostra ceny 9.

**Formálně:** G souvislý ohodnocený: S ← {{v} : v ∈ V}, L ← ∅; dokud |S| > 1: vyber e mezi S, S′ ∈ S, nejlevnější trčící z S nebo z S′, L ← L ∪ {e}, sjednoť S a S′; variant |S|, invariant ∃ minimální kostra K′ s L ⊆ E(K′); výstup (V, L) je minimální kostra

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-obecny-algoritmus|přednáška 15, 3. 12. 2026]] · handout 10, slajdy 13–14 · korektnost: [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^veta-korektnost-obecneho-algoritmu|slajd 16]]
