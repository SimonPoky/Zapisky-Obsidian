---
aliases: ["matici sousednosti", "matice sousednosti A"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 9, slajd 10"
---

# matice sousednosti

> [!lidsky] Lidsky
> Tabulka n × n, kde na pozici (i, j) je 1, když mezi i a j vede hrana, jinak 0. Je symetrická; test hrany O(1), paměť O(n²).
>
> *Příklad:* pro hrany 12, 23, 13, 34 je $\begin{pmatrix} 0 & 1 & 1 & 0 \\ 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{pmatrix}$.

**Formálně:** A = (a_{i,j}) typu n × n: a_{i,j} = 1 ⟺ {i, j} ∈ E, jinak 0; pro obecný graf a_{i,j} = počet hran mezi i a j; A je symetrická

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-matice-sousednosti|přednáška 15, 3. 12. 2026]] · handout 9, slajd 10
