## 1. Basic expected damage

You have a damage rating $x_i$ in each of $n$ possible damage types. The target is weak to a damage type chosen uniformly at random; you deal $m$ times as much damage if you pick the corresponding damage type (you have to pick exactly one damage type).

Suppose you purchase $x$ damage for each damage types, covering a fraction $g$ of the possible damage types, with cost $gx^p$. Then the expected damage for a unit budget is

$$
\left(\frac{x}{g}\right)^{1/p} \left(mg + 1 - g \right)
$$
