---
aliases: ["regrese", "regresní přímka", "proložení dat"]
tags: [pojem, LAG]
predmet: LAG
prednaska: 21
zdroj: "kap. 12.5"
---

# lineární regrese

> [!lidsky] Lidsky
> Proložení naměřených bodů funkcí f = α₁f₁ + ⋯ + αₖfₖ, lineární v koeficientech, metodou nejmenších čtverců. Bodů je víc než koeficientů, takže křivka body neprochází, ale součet čtverců odchylek je nejmenší.
>
> *Příklad:* Přímka y = q + kx přes (0; 1), (1; 2), (2; 2): AᵀA = (3 3; 3 5), Aᵀy = (5; 6), y = 7/6 + x/2. Model U₀e^{−t/RC} se po zlogaritmování převede na přímku ln U = ln U₀ − t/RC.

**Formálně:** Body (x₁; y₁), …, (xₘ; yₘ), funkce f₁, …, fₖ: koeficienty modelu f = ∑ αⱼfⱼ jsou přibližným řešením soustavy (fⱼ(xᵢ))ᵢⱼ α = (yᵢ)ᵢ metodou nejmenších čtverců, tj. minimalizují ∑ᵢ (f(xᵢ) − yᵢ)²

**Definice:** [[LAG 21 – QR rozklad, lineární regrese, ortogonální a symetrické matice#^def-linearni-regrese|přednáška 21, 9. 12. 2026]] · kap. 12.5
