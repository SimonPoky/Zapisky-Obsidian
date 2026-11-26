---
aliases: ["box filter", "boxᵣ", "box", "krabička"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 16
zdroj: "handout 9A, slajd 9"
---

# box filtr

> [!lidsky] Lidsky
> Obdélník s plochou 1 na [−r; r): čím širší okno, tím nižší. Konvoluce s ním je klouzavý průměr s oknem šířky 2r.
>
> *Příklad:* box½ je krabička výšky 1 na [−0,5; 0,5); box₂ má výšku ¼ na [−2; 2) a (box₂ ⋆ x)(x) = ¼∫_{x−2}^{x+2} s ds = x, lineární signál se nezmění.

**Formálně:** r > 0: boxᵣ(x) = 1/(2r) pro x ∈ [−r; r), jinak 0; (boxᵣ ⋆ f)(x) = 1/(2r)·∫_{x−r}^{x+r} f(s) ds = avg_{s∈[x−r; x+r]} f(s)

**Definice:** [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí#^def-box-filtr|přednáška 16, 19. 11. 2026]] · handout 9A, slajd 9
