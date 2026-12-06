---
aliases: ["minimální souvislý graf", "maximální graf bez kružnic", "jediná cesta ve stromu"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 14
zdroj: "handout 10, slajd 6"
---

# charakterizace stromů

> [!lidsky] Lidsky
> Strom je přesně na hraně: každá hrana je potřeba (je to most), žádná nesmí přibýt (vznikla by kružnice), a mezi dvěma vrcholy vede jediná cesta.
>
> *Příklad:* strom ({1, …, 6}, {12, 23, 24, 45, 46}): přidáním 36 vznikne jediná kružnice 3 − 2 − 4 − 6 − 3, odebráním 24 se rozpadne na {1, 2, 3} a {4, 5, 6}.

**Formálně:** pro graf G je ekvivalentní: (1) G je strom; (2) G je souvislý a odebráním libovolné hrany přestane být souvislý; (3) G je bez kružnic a přidáním libovolné hrany vznikne přesně jedna kružnice; (4) mezi každými dvěma vrcholy vede právě jedna cesta

**Definice:** [[LGR 14 – Doplněk grafu, vzdálenost a stromy#^veta-charakterizace|přednáška 14, 26. 11. 2026]] · handout 10, slajd 6
