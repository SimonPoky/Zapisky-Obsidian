---
aliases: ["velké O", "O(g)", "asymptotická složitost", "f je O(g)"]
tags: [pojem, LGR]
predmet: LGR
prednaska: 15
zdroj: "handout 9, slajd 7"
---

# O-notace

> [!lidsky] Lidsky
> f je O(g), když f od nějakého místa neroste rychleji než nějaký konstantní násobek g. Konstanty a pomalejší členy se zahazují.
>
> *Příklad:* 3n² + 5n log₂ n ≤ 8n² pro n ≥ 1, je to O(n²) (c = 8, x₀ = 1); n³ není O(n²).

**Formálně:** f, g reálné funkce, g ≥ 0 pro dost velká x: f je O(g) ⟺ ∃ c > 0 ∃ x₀ ∈ ℝ ∀ x ≥ x₀: |f(x)| ≤ c · g(x)

**Definice:** [[LGR 15 – Minimální kostra, reprezentace grafu a eulerovské grafy#^def-o-notace|přednáška 15, 3. 12. 2026]] · handout 9, slajd 7
