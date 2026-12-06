---
aliases: ["impulsní odezvy", "IIR filtr", "stabilita filtru"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 19
zdroj: "handout 10B, slajdy 3–4"
---

# impulsní odezva

> [!lidsky] Lidsky
> Co filtr vydá, když na vstup přijde jediný „ťuk“ (jednotkový impuls) a pak už nic. Filtr je stabilní, když je součet absolutních hodnot odezvy konečný.
>
> *Příklad:* IIR filtr yₖ = b·xₖ + a·yₖ₋₁ s y₀ = 0 má na impuls x₀ = 1, xₖ = 0 odezvu yₖ = aᵏ⁻¹·b; pro a = 0,8, b = 2 je součet 2/(1 − 0,8) = 10, pro a = 1 je +∞.

**Formálně:** IIR filtr: y₀ = 0, yₖ = b·xₖ + a·yₖ₋₁ (k ≥ 1); impulsní odezva = výstup (yₖ) na vstup x₀ = 1, xₖ = 0 pro k ≥ 1, tj. yₖ = aᵏ⁻¹·b; filtr je stabilní ⟺ ∑ₖ |yₖ| ∈ ℝ, pro b ≠ 0 ⟺ |a| < 1

**Definice:** [[MA1 19 – Nekonečné řady, nutná podmínka a srovnávací test#^impulsni-odezva|přednáška 19, 2. 12. 2026]] · slajdy 3–4
