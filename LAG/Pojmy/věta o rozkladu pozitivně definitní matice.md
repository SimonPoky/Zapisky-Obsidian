---
aliases: ["A = TᵀT", "rozklad PD matice"]
tags: [pojem, LAG]
predmet: LAG
prednaska: 20
zdroj: "věta 12.45"
---

# věta o rozkladu pozitivně definitní matice

> [!lidsky] Lidsky
> Matice je pozitivně definitní, právě když je „čtvercem“ TᵀT nějaké regulární matice. Každý skalární součin na ℝⁿ je tak standardní součin počítaný v jiných souřadnicích Tx.
>
> *Příklad:* T = (1 1; 0 1) dá TᵀT = (1 1; 1 2) a xᵀTᵀTx = (x₁ + x₂)² + x₂² = ‖Tx‖² > 0. Se singulární T = (1 1; 0 0) vyjde (1 1; 1 1), které PD není: (1; −1) dá 0.

**Formálně:** A ∈ ℝⁿˣⁿ: A je pozitivně definitní ⟺ existuje regulární T ∈ ℝⁿˣⁿ s A = TᵀT (lze vzít T = [id]^{E→X} pro ortonormální bázi X součinu xᵀAy)

**Definice:** [[LAG 20 – Gramova matice, pozitivně definitní matice a metoda nejmenších čtverců#^veta-rozklad-pd|přednáška 20, 4. 12. 2026]] · věta 12.45
