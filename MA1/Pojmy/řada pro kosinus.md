---
aliases: ["cos x = ∑ (−1)ᵏx²ᵏ/(2k)!", "kosinová řada", "kosinus jako řada"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 22
zdroj: "handout 11B, slajdy 13–17"
---

# řada pro kosinus

> [!lidsky] Lidsky
> Kosinus je „nekonečný polynom“ jen se sudými mocninami a střídavými znaménky: cos x = 1 − x²/2! + x⁴/4! − … Vyjde z rovnice f″ + f = 0 řešené řadou.
>
> *Příklad:* x = 0,5: 1 − 0,125 + 0,0026 = 0,877604, přesně cos 0,5 = 0,877583. Pro x = π stačí členy do x⁸ na chybu pod 0,03.

**Formálně:** pro každé x ∈ ℝ: cos x = ∑ₖ₌₀^{+∞} (−1)ᵏx²ᵏ/(2k)!, poloměr konvergence +∞; součet řeší f″ + f = 0, f(0) = 1, f′(0) = 0 (koeficienty z rekurence aₙ₊₂ = −aₙ/((n + 2)(n + 1)))

**Definice:** [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi#^veta-rada-kosinus|přednáška 22, 10. 12. 2026]] · handout 11B, slajdy 13–17
