---
aliases: ["A⁻¹ = VΣ⁻¹Uᵀ", "inverze ze SVD"]
tags: [pojem, LAG]
predmet: LAG
prednaska: 23
zdroj: "věta 13.27 (speciální případ)"
---

# inverzní matice ze singulárního rozkladu

> [!lidsky] Lidsky
> Regulární matice otočí, natáhne a otočí; inverze otočí zpět, osy smrští stejným poměrem (1/σᵢ) a otočí zpět. Posílá uᵢ ↦ vᵢ/σᵢ.
>
> *Příklad:* A = (3 0; 4 5) s σ₁ = 3√5, σ₂ = √5 má A⁻¹ = VΣ⁻¹Uᵀ = (1/15)(5 0; −4 3).

**Formálně:** Nechť A ∈ ℝⁿˣⁿ je regulární a A = UΣVᵀ je její singulární rozklad. Potom všechna σᵢ > 0 a A⁻¹ = VΣ⁻¹Uᵀ, Σ⁻¹ = diag(1/σ₁, …, 1/σₙ)

**Definice:** [[LAG 23 – Pseudoinverze a afinní podprostory#^veta-inverze-svd|přednáška 23, 16. 12. 2026]] · věta 13.27
