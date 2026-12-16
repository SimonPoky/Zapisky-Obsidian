---
aliases: ["t_panic", "čas paniky", "panic pointu"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 22
zdroj: "handout 12A, slajdy 9–10"
---

# panic point

> [!lidsky] Lidsky
> Okamžik, kdy kumulativní práce v modelu prokrastinace dosáhne maximální kapacity V_max a úkol už nestihneš. Ideál je, aby nastal přesně v deadline.
>
> *Příklad:* T₀ = 0, T₁ = 10, K = 2, α = 1, V_max = 4: t_panic = 11 − 11e⁻² ≈ 9,51 dne; ideální α = 10/(e² − 1) ≈ 1,57.

**Formálně:** W(t_panic) = V_max ⇒ t_panic = T₁ + α − (T₁ − T₀ + α)·e^(−V_max/K); t_panic = T₁ ⇔ α·(e^(V_max/K) − 1) = T₁ − T₀

**Definice:** [[MA1 22 – Derivování mocninných řad a modely s diferenciálními rovnicemi#^def-panic-point|přednáška 22, 10. 12. 2026]] · handout 12A, slajdy 9–10
