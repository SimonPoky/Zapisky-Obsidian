---
aliases: ["korektnost algoritmu", "terminace", "parciální korektnost"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 9, slajd 4"
---

# totální korektnost algoritmu

> [!lidsky] Lidsky
> Algoritmus je správný ve dvou smyslech: vždy skončí (terminace) a když skončí, dá správný výsledek (parciální korektnost).
>
> *Příklad:* obecný algoritmus na kostru skončí po n − 1 krocích a vrátí minimální kostru, je totálně korektní. Cyklus „while true: nic“ je parciálně korektní zadarmo (nikdy nezastaví), ale terminace chybí.

**Formálně:** totální korektnost = terminace (algoritmus zastaví pro každý přípustný vstup) + parciální korektnost (zastaví-li, je výstup očekávaný)

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-totalni-korektnost|přednáška 15, 3. 12. 2026]] · handout 9, slajd 4
