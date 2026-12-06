---
aliases: ["matici incidence", "matice incidence B"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 9, slajd 12"
---

# matice incidence

> [!lidsky] Lidsky
> Tabulka n × m: řádky vrcholy, sloupce hrany, jednička tam, kde se hrana dotýká vrcholu. Každý sloupec má dvě jedničky, součet řádku je stupeň.
>
> *Příklad:* pro e₁ = 12, e₂ = 23, e₃ = 13, e₄ = 34 je $\begin{pmatrix} 1 & 0 & 1 & 0 \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 1 \\ 0 & 0 & 0 & 1 \end{pmatrix}$.

**Formálně:** hrany uspořádané e₁, …, eₘ: B = (b_{i,j}) typu n × m, b_{i,j} = 1 ⟺ i je krajní vrchol hrany eⱼ, jinak 0; paměť O(n · m)

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-matice-incidence|přednáška 15, 3. 12. 2026]] · handout 9, slajd 12
