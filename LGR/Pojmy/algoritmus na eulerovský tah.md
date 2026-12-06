---
aliases: ["hledání eulerovského tahu"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 9, slajdy 18–24"
---

# algoritmus na eulerovský tah

> [!lidsky] Lidsky
> Jdi náhodně po nepoužitých hranách, dokud to jde (vrátíš se domů); pak najdi v tahu vrchol s nepoužitou hranou, projdi z něj okruh a vlož ho do tahu. Čas O(m).
>
> *Příklad:* hrany 12, 23, 31, 25, 56, 64, 42, start 1: T = 1 − 2 − 3 − 1, z 2 vede nepoužitá hrana, F = 2 − 5 − 6 − 4 − 2, výsledek 1 − 2 − 5 − 6 − 4 − 2 − 3 − 1.

**Formálně:** vstup: souvislý G, všechny stupně kladné sudé; T ← (v); dokud T nemá všech m hran: první vj tahu s nepoužitou hranou, z něj prodlužuj tah F, dokud to jde, vlož F do T místo vj; variant = počet nepoužitých hran, invariant = neprodloužitelný tah je uzavřený; seznamy incidentních hran + spojový seznam ⇒ O(m)

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-algoritmus-eulerovsky-tah|přednáška 15, 3. 12. 2026]] · handout 9, slajdy 18 a 21–23
