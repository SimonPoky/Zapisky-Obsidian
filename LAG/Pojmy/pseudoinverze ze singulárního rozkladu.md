---
aliases: ["A⁺ = VΣ⁺Uᵀ", "Σ⁺"]
tags: [pojem, LAG]
predmet: LAG
prednaska: 23
zdroj: "věta 13.27"
---

# pseudoinverze ze singulárního rozkladu

> [!lidsky] Lidsky
> Stejně jako inverze ze SVD, jen se obrátí jen nenulové singulární hodnoty a Σ⁺ má transponovaný rozměr n × m: uᵢ ↦ vᵢ/σᵢ pro i ≤ r, ostatní uᵢ ↦ o.
>
> *Příklad:* A = (1 1 0; 0 1 1), σ = √3, 1: Σ⁺ = (1/√3 0; 0 1; 0 0) a A⁺ = VΣ⁺Uᵀ = ⅓(2 −1; 1 1; −1 2).

**Formálně:** Buď A ∈ ℝᵐˣⁿ, rank A = r, A = UΣVᵀ, Σ = diag_{m×n}(σ₁, …, σᵣ). Potom A⁺ = VΣ⁺Uᵀ, Σ⁺ = diag_{n×m}(1/σ₁, …, 1/σᵣ)

**Definice:** [[LAG 23 – Pseudoinverze a afinní podprostory#^veta-pseudoinverze-svd|přednáška 23, 16. 12. 2026]] · věta 13.27
