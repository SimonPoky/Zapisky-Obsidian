---
aliases: ["Fourierův koeficient", "aₖ, bₖ"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 18
zdroj: "handout 10A, slajd 12"
---

# Fourierovy koeficienty

> [!lidsky] Lidsky
> Čísla, která říkají, jak silně v signálu zní jednotlivé harmonické. Jsou to souřadnice ortogonální projekce f na trigonometrické polynomy.
>
> *Příklad:* pro f(t) = t na [−π; π] je a₀ = aₖ = 0 a bₖ = 2(−1)^{k+1}/k, tedy b₁ = 2, b₂ = −1, b₃ = 2/3.

**Formálně:** f ∈ C([−π; π]): a₀ = ⟨f ∣ 1⟩/⟨1 ∣ 1⟩, aₖ = ⟨f ∣ cos kt⟩/⟨cos kt ∣ cos kt⟩, bₖ = ⟨f ∣ sin kt⟩/⟨sin kt ∣ sin kt⟩ (⟨f ∣ g⟩ = ∫₋π^π fg); f* = a₀ + Σₖ₌₁ⁿ (aₖ cos kt + bₖ sin kt) je nejlepší aproximace f trigonometrickým polynomem stupně ≤ n v L²-normě

**Definice:** [[MA1 18 – Vztah norem, nejlepší aproximace a Sobolevova norma#^def-fourier|přednáška 18, 26. 11. 2026]] · handout 10A, slajdy 11–12
