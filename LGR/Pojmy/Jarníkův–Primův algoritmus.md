---
aliases: ["Jarníkův algoritmus", "Primův algoritmus", "Jarník", "Jarníkův-Primův algoritmus"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 10, slajdy 21–25"
---

# Jarníkův–Primův algoritmus

> [!lidsky] Lidsky
> Jedna komponenta roste od startovního vrcholu: vždy přibere nejlevnější hranu, která z ní trčí ven. S polem nejlevnějších napojení čas O(n²).
>
> *Příklad:* v grafu 13 (1), 34 (1), 14 (2), 12 (3), 23 (3), 35 (4), 25 (5), 24 (6) ze startu 1: 13, 34, 12, 35, cena 9 (14 se nebere, vede uvnitř komponenty).

**Formálně:** S ← {v}, L ← ∅; dokud S ≠ V a z S trčí hrana: nejlevnější e = {u, w}, u ∈ S, w ∉ S; L ← L ∪ {e}, S ← S ∪ {w}; pole P[w] = cena nejlevnější hrany z S do w, O[w] = odkud; čas O(n²); nesouvislý vstup ⇒ kostra komponenty startu

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-jarnik|přednáška 15, 3. 12. 2026]] · handout 10, slajdy 21–22 · složitost: [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^veta-slozitost-jarnik|slajd 23]]
