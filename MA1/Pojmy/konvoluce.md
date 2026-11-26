---
aliases: ["konvoluci", "konvolucí", "f ⋆ g"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 16
zdroj: "handout 9A, slajd 7"
---

# konvoluce

> [!lidsky] Lidsky
> Do bodu x zapíšeš vážený průměr hodnot g kolem x, váhy dává filtr f: hodnota g(x − t) dostane váhu f(t). Filtr je „razítko“ vah, které se posouvá po signálu.
>
> *Příklad:* box₁ = ½ na [−1; 1), jinde 0, a g(x) = x²: (box₁ ⋆ g)(x) = ½∫_{x−1}^{x+1} s² ds = x² + ⅓. Nepříklad: pro f = g = 1 na celém ℝ integrál neexistuje, konvoluce není definovaná.

**Formálně:** f, g funkce, pro které existuje ∫_{−∞}^{+∞} f(t)·g(x − t) dt: (f ⋆ g)(x) = ∫_{−∞}^{+∞} f(t)·g(x − t) dt je hodnota konvoluce v x; je-li definovaná pro všechna x ∈ ℝ, je f ⋆ g: x ↦ (f ⋆ g)(x) konvoluce f a g

**Definice:** [[MA1 16 – Konvoluční filtry a prostory spojitých funkcí#^def-konvoluce|přednáška 16, 19. 11. 2026]] · handout 9A, slajd 7
