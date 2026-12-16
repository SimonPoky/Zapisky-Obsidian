---
aliases: ["p + ker D", "operátor D", "D(x) = b", "struktura řešení lineární rovnice", "množina řešení lineární rovnice"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 23
zdroj: "handout 12B, slajdy 7–10"
---

# věta o struktuře řešení lineární diferenciální rovnice

> [!lidsky] Lidsky
> Rovnice ẋ − ax = b je D(x) = b pro lineární zobrazení D, takže řešení jsou jedno partikulární řešení plus cokoli z jádra, přesně jako u soustav Ax = b v LAG. Jádro tvoří násobky jedné exponenciály, proto je volný parametr jen jeden.
>
> *Příklad:* ẋ = −x + eᵗ: p(t) = ½eᵗ, ker D = span(e^(−t)), všechna řešení ½eᵗ + re^(−t); x(0) = 4 vybere r = 7/2.

**Formálně:** a ∈ ℝ, b ∈ C(I) ⇒ D: C¹(I) → C(I), x ↦ ẋ − a·x je lineární; množina řešení D(x) = b je p + ker D pro libovolné p s D(p) = b; ker D = span(t ↦ e^(a(t−t₀))); p(t) = ∫_{t₀}^t e^(a(t−s))b(s) ds je partikulární řešení s p(t₀) = 0

**Definice:** [[MA1 23 – Lineární diferenciální rovnice 1. řádu a variace konstant#^veta-struktura-reseni|přednáška 23, 16. 12. 2026]] · handout 12B, slajdy 7–10
