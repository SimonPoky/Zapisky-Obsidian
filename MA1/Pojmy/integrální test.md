---
aliases: ["integrálního testu", "integrální kritérium"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 20
zdroj: "handout 10B, slajd 15"
---

# integrální test

> [!lidsky] Lidsky
> U kladné klesající funkce je součet f(1) + f(2) + ⋯ (obdélníky šířky 1) a plocha pod grafem buď obojí konečné, nebo obojí nekonečné. Řadu tak rozhodneš výpočtem integrálu.
>
> *Příklad:* ∫₁^{+∞} dt/(t² + 1) = π/4 konverguje, proto konverguje ∑ₙ₌₁ 1/(n² + 1) (součet ≈ 1,077, ne π/4). ∫₂^{+∞} dt/(t ln t) = +∞, proto ∑ₙ₌₂ 1/(n ln n) diverguje.

**Formálně:** f kladná, spojitá a nerostoucí na [1; +∞) ⇒ (∫₁^{+∞} f(t) dt konverguje ⟺ ∑ₙ₌₁^{+∞} f(n) konverguje); navíc ∫₁^{k+1} f ≤ ∑ₙ₌₁ᵏ f(n) ≤ f(1) + ∫₁ᵏ f

**Definice:** [[MA1 20 – Srovnání v limitě, integrální test, p-řady, podílový a odmocninový test#^veta-integralni-test|přednáška 20, 3. 12. 2026]] · slajd 15
