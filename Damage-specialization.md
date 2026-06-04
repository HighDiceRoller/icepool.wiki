## 1. Basic expected damage

You have a damage rating $a_i$ in each of $n$ possible damage types. The target is weak to a damage type chosen uniformly at random; you deal $m$ times as much damage if you pick the corresponding damage type (you have to pick exactly one damage type).

Suppose you purchase $a$ damage for each damage types, covering a fraction $x$ of the possible damage types, with cost $ga^p$. Then the expected damage for a unit budget is

$$
\left(\frac{1}{x}\right)^{1/p} \left(mx + 1 - x \right)
$$

Graphing this out, we can get a reasonably flat curve for $p = 2, m = 3$ or vice versa, up to about $n = 5$ damage types. These do tend to put the optimal values at the extremes (1 damage type or all damage types).

## 2. Multiple units

If you have multiple units on both sides, and each opposing unit's weakness is chosen at random, then it makes sense to have each of your units specialize in a different damage type. The likelihood is high that you can match a lot of your units with enemy damage types even with few damage types per unit, so I expect this to favor specialization more than the 1v1 scenario.