---
aliases: ["tent filter", "tent", "stříška"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 16
zdroj: "handout 9A, slajd 10"
---

# tent filtr

> [!lidsky] Lidsky
> Stříška: bod x má váhu 1, sousedé čím dál menší, ve vzdálenosti 1 nulovou. Vyhladit stříškou = vyhladit krabičkou dvakrát, průměr průměrů.
>
> *Příklad:* tent(0,3) = 0,7, tent(−0,5) = 0,5, tent(1) = 0; plocha pod stříškou je ½·2·1 = 1.

**Formálně:** tent(x) = 1 − |x| pro x ∈ (−1; 1), jinak 0; tent = box½ ⋆ box½, tedy (tent ⋆ f)(x) = avg_{s∈[x−0,5; x+0,5]} (box½ ⋆ f)(s)

**Definice:** [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí#^def-tent-filtr|přednáška 16, 19. 11. 2026]] · handout 9A, slajd 10 · tent = box½ ⋆ box½: [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí#^veta-tent-box|slajd 10]]
