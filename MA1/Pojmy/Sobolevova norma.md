---
aliases: ["‖f‖_W^{2,k}", "W^{2,k}", "Sobolevův prostor"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 18
zdroj: "handout 10A, slajd 22"
---

# Sobolevova norma

> [!lidsky] Lidsky
> L²-norma, ke které se přičte i velikost derivací. Dvě funkce jsou v ní blízko, jen když se podobají polohou i tím, jak rychle se mění.
>
> *Příklad:* na [0; 1] mají t² a t² + 0,1 sin(100t) skoro stejnou L²-normu (0,2 a 0,203 v kvadrátu), ale ‖·‖²_{W^{2,1}} je 1,53 proti 51,1.

**Formálně:** f ∈ Cᵏ([a; b]): ‖f‖_{W^{2,k}([a; b])} = √(Σᵢ₌₀ᵏ ∫ₐᵇ (f⁽ⁱ⁾(t))² dt); vzniká ze skalárního součinu ⟨f ∣ g⟩ = Σᵢ₌₀ᵏ ∫ₐᵇ f⁽ⁱ⁾ g⁽ⁱ⁾ na Cᵏ([a; b]); pro k = 0 je to L²-norma

**Definice:** [[MA1 18 – Vztah norem, nejlepší aproximace a Sobolevova norma#^def-sobolev|přednáška 18, 26. 11. 2026]] · handout 10A, slajd 22
