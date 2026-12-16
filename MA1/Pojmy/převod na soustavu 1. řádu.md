---
aliases: ["ẋ = Ax + b", "maticový tvar diferenciální rovnice", "soustava lineárních diferenciálních rovnic 1. řádu", "e^(A(t−t₀))"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 23
zdroj: "handout 12B, slajdy 20–21"
---

# převod na soustavu 1. řádu

> [!lidsky] Lidsky
> Za neznámou vezmeš celý stav (x, ẋ, …, x⁽ⁿ⁻¹⁾); derivace každé složky je další složka, poslední se vyjádří z rovnice. Vznikne soustava s maticí A a řešení má formálně stejný vzorec jako u 1. řádu, jen s maticí v exponentu.
>
> *Příklad:* ẍ + 3ẋ + 2x = cos t: x₁ = x, x₂ = ẋ dá ẋ₁ = x₂, ẋ₂ = −2x₁ − 3x₂ + cos t, tedy A = $\begin{pmatrix}0 & 1\\ -2 & -3\end{pmatrix}$, b = (0; cos t).

**Formálně:** rovnici řádu n lze zapsat jako ẋ = A·x + b, x vektor funkcí, b vektor funkcí, A matice n×n; pro počáteční vektor c bude řešení u(t) = e^(A(t−t₀))·c + ∫_{t₀}^t e^(A(t−s))·b(s) ds (význam e^(At) v handoutu 13A)

**Definice:** [[MA1 23 – Lineární diferenciální rovnice 1. řádu a variace konstant#^veta-prevod-na-soustavu|přednáška 23, 16. 12. 2026]] · handout 12B, slajdy 20–21
