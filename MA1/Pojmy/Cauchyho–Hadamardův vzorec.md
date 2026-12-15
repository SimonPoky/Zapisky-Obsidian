---
aliases: ["vzorec pro poloměr konvergence", "R = 1/L"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 21
zdroj: "handout 11B, slajd 8"
---

# Cauchyho–Hadamardův vzorec

> [!lidsky] Lidsky
> Poloměr konvergence spočítáš z koeficientů: L = lim ⁿ√|aₙ| a R = 1/L. Je to zjednodušená verze Cauchyho–Hadamardovy věty, která místo lim používá lim sup (ta existuje vždy). Koeficienty se chovají zhruba jako Lⁿ, řada je zhruba geometrická s kvocientem L(x − p).
>
> *Příklad:* ∑ 2ⁿxⁿ/n: ⁿ√(2ⁿ/n) → 2, R = 1/2. ∑ n³xⁿ: ⁿ√(n³) → 1, R = 1.

**Formálně:** existuje-li L = lim_{n→+∞} ⁿ√|aₙ| ∈ [0; +∞], pak poloměr konvergence ∑ aₙ(x − p)ⁿ je R = 1/L pro 0 < L < +∞, R = +∞ pro L = 0, R = 0 pro L = +∞; jinak se použije lim sup

**Definice:** [[MA1 21 – Kondenzační a Leibnizův test, absolutní konvergence a mocninné řady#^veta-polomer-vzorec|přednáška 21, 9. 12. 2026]] · handout 11B, slajd 8
