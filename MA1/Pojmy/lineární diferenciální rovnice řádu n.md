---
aliases: ["lineární rovnice řádu n", "rovnice vyššího řádu", "lineární diferenciální rovnice vyšších řádů", "pravá strana"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 23
zdroj: "handout 12B, slajdy 18–19"
---

# lineární diferenciální rovnice řádu n

> [!lidsky] Lidsky
> Jako rovnice 1. řádu, jen s vyššími derivacemi. Potřebuje n počátečních údajů (u pružiny polohu i rychlost) a řešení jsou opět partikulární řešení plus jádro lineárního zobrazení D.
>
> *Příklad:* Pružina m·ÿ + c·ẏ + k·y = F₀cos(ωt) je řádu 2 s a₂ = m, a₁ = c, a₀ = k; počáteční podmínka y(t₀), ẏ(t₀). Nepříklad: ẍ + sin x = 0 (kyvadlo) není lineární.

**Formálně:** Buď n ≥ 1, a_n, …, a₀ konstanty, b spojitá na I (pravá strana). Rovnice a_n·x⁽ⁿ⁾(t) + … + a₁·ẋ(t) + a₀·x(t) = b(t); řešení = u ∈ Cⁿ(I) splňující ji na I; počáteční podmínka x⁽ⁿ⁻¹⁾(t₀) = c_{n−1}, …, ẋ(t₀) = c₁, x(t₀) = c₀; množina řešení je p + ker D pro lineární D: Cⁿ(I) → C(I)

**Definice:** [[MA1 23 – Lineární diferenciální rovnice 1. řádu a variace konstant#^def-ldrn|přednáška 23, 16. 12. 2026]] · handout 12B, slajdy 18–19
