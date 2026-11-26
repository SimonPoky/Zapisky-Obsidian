---
aliases: ["klouzavý průměr", "vyhlazení funkce", "vyhlazení"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 16
zdroj: "handout 9A, slajd 5"
---

# vyhlazení signálu

> [!lidsky] Lidsky
> Každou hodnotu signálu nahradíš průměrem hodnot z okénka kolem ní; okénko se posouvá po ose. Skoky se rozmažou do svahů, drobné výkyvy zprůměrují.
>
> *Příklad:* Krabička f = 1 na [−0,5; 0,5) se vyhladí na stříšku: v x = 0,3 je okno [−0,2; 0,8] a f = 1 na jeho části délky 0,7, takže vyhlazená hodnota je 0,7; obecně 1 − |x| pro |x| < 1, jinak 0.

**Formálně:** vyhlazená f(x) = avg_{s∈[x−0,5; x+0,5]} f(s) = ∫_{x−0,5}^{x+0,5} f(s) ds = ∫_{−∞}^{+∞} box(t)·f(x − t) dt, kde box = 1 na [−0,5; 0,5)

**Definice:** [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí#^def-vyhlazeni|přednáška 16, 19. 11. 2026]] · handout 9A, slajd 5
