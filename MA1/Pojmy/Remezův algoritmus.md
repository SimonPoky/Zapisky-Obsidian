---
aliases: ["Remezova metoda"]
tags: [pojem, MA1]
predmet: MA1
prednaska: 18
zdroj: "handout 10A, slajd 17"
---

# Remezův algoritmus

> [!lidsky] Lidsky
> Numerický postup, jak najít nejlepší polynomiální aproximaci v sup-normě: opakovaně vynucuje střídavou chybu ±E v n + 2 bodech a body posouvá do extrémů skutečné chyby.
>
> *Příklad:* pro sin t na [−π; π] lichým kubickým polynomem dá přibližně 0,8245t − 0,0869t³ s maximální chybou 0,105, která ekvioscituje v bodech 0,93; 2,49; π (a symetricky).

**Formálně:** iterace: zvol n + 2 bodů; vyřeš f(tₖ) − p(tₖ) = (−1)ᵏE pro koeficienty p a E; nahraď body extrémy f − p; opakuj, dokud chyba neekvioscituje (Čebyševova věta)

**Definice:** [[MA1 18 – Vztah norem, nejlepší aproximace a Sobolevova norma#^remez|přednáška 18, 26. 11. 2026]] · handout 10A, slajd 17
