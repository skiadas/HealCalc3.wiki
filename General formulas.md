
### Healing formulas

The starting formula for a heal is the "base heal" amount:

```
BaseHeal = coef * SP * (1 + M) * (1 + V) * specials
```

Here coef is a coefficient specific to the spell (the number you see in wowhead for example), SP is your spellpower, M is your mastery (so a 10% mastery would be M=0.1) and V is your versatility (again in decimal notation, as all percentages from now on). The mastery term may not be there if mastery does not increase healing in this way. Finally specials is variouls multiplying modifiers specific to spells or classes.

A critical heal typically means double healing, so if C is our critical chance, then C of the times we'll be getting double the amount of BaseHeal, while the remaining 1-C of the time we'll be getting the normal amount, for an average of `2 * C * BaseHeal + (1-C) * BaseHeal = (1 + C) * BaseHeal`. So we finally have:

```
AvgHeal = coef * SP * (1 + C) * (1 + M) * (1 + V) * specials
```

This is further multiplied by the number of targets and possibly the number of "ticks", if it is a spell with a fixed number of occurences.

#### Multistrike

Multistrike gives you two extra chances for a heal for 30% of the normal value.

TODO: check how these behave with regards to mastery and crit.

Each of these provides an extra two additive terms of 0.3 * MS * AvgHeal, where MS is your Multistrike percentage. So the new average heal would be:

```
AvgHeal = coef * SP * (1 + C) * (1 + M) * (1 + V) * (1 + 0.6 * MS) * specials
```

In case the heal may proc other effects, we need to take into account the extra chance of procs. Assuming a proc does an average effect of H, then we need to add `1.6 * H` to the above amount.

#### Heal over time

Dots and hots, when they expire, get a final tick whose amount is proportional to the percent of time since the last tick, compared to the overall time between ticks. The bottom line is that the overall healing from a hot is directly proportional to the amount of haste, so the formula for hots becomes:

```
AvgHotHeal = coef * SP * (1 + C) * (1 + M) * (1 + V) * (1 + 0.6 * MS) * (1 + Haste) * specials
```

