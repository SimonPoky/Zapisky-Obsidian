---
aliases: ["interpolace", "interpolačního polynomu", "Vandermondova matice"]
tags: [pojem, LAG]
predmet: LAG
prednaska: 21
zdroj: "kap. 12.5"
---

# interpolační polynom

> [!lidsky] Lidsky
> Polynom stupně nejvýš n, který prochází přesně n + 1 zadanými body. Koeficienty jsou neznámé lineární soustavy, takže ho najdeš eliminací.
>
> *Příklad:* Body (0; 2), (1; 0), (2; 4): α = 2, β + γ = −2, 2β + 4γ = 2 ⇒ p(x) = 2 − 5x + 3x².

**Formálně:** Pro navzájem různá x₀, …, xₙ ∈ ℝ a y₀, …, yₙ ∈ ℝ je interpolační polynom p(x) = α₀ + α₁x + ⋯ + αₙxⁿ stupně ≤ n s p(xᵢ) = yᵢ pro všechna i; koeficienty řeší soustavu s maticí o řádcích (1  xᵢ  ⋯  xᵢⁿ), která je regulární, takže p existuje a je jediný

**Definice:** [[LAG 21 – QR rozklad, lineární regrese, ortogonální a symetrické matice#^def-interpolacni-polynom|přednáška 21, 9. 12. 2026]] · kap. 12.5
