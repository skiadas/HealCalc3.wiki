New system will be more fine-grained, as follows:

Essentially there are 2 dimensions to a spell decomposition:

1. The level at which it incorporates things like versatility/mastery/crit/targets
2. The type of effect it has (direct/hot/shield/other)

As per the first dimension we have the following "levels":

- *base*: The pure amount of the spell, usually what is seen in the tooltips. Includes:
    - Coefficient
    - Spellpower
    - Versatility
    - Mastery
- *mixed*: The actual effect of the spell. Builds on the base. Includes:
    - Multistrike
    - Number of Targets
    - Other standard spec effects (e.g. Archangel)
- *crit*: The amount provided by the critted spell. Builds on mixed. For instance Divine Aegis will enter here, as will Living Seed.
- *average*: Average effect, combining "mixed" and "crit" based on crit percentage.

As per the second dimension, we have the following metric types:

- direct: base heal effect, for direct heals.
- hot: same but for the hot component.
- shield: Any standard shield produced by the spell (pally mastery, PW:S etc). This would include effects like PoM and Living Seed, that are not technically considered shields. (TODO: Should those be in "other"?)
- other: other "heal" effect from base heal. (beacon transfer)
- heal: The sum of those 4

So this results in a total of 20 quantities to be computed:

- basedirect = c * sp * vers * somemasteries
- basehot = ctick * sp * vers * haste * somemasteries
- baseshield = cshield * sp * vers * somemasteries  (pally prob different)
- baseother = cother (mostly 0) * sp * vers * somemasteries  (pally beacon different)
- baseheal = basedirect + basehot + baseshield + baseother
- mixeddirect = basedirect * mult * targets
- mixedhot = basehot * mult * targets
- mixedshield = baseshield * mult * targets 
- mixedother = baseother * mult * targets
- mixedheal = mixeddirect + mixedhot + mixedshield + mixedother
- critdirect = mixeddirect * 2
- crithot = mixedhot * 2
- critshield = mixedshield * 2 (plus/or DA and living seed for example)
- critother = mixedother * 2 (plus any special things a crit would produce)
- critheal = critdirect + crithot + critshield + critother
- avgdirect = (1 - critp) * mixeddirect + critp * critdirect
- avghot = (1 - critp) * mixedhot + critp * crithot
- avgshield = (1 - critp) * mixedshield + critp * critshield
- avgother = (1 - critp) * mixedother + critp * critother
- avgheal = avgdirect + avghot + avgshield + avgother

On top of that there are now more derived metrics based on these 5 avg metrics:

- directps: avgdirect / casttime. hotps, shieldps, otherps, hps
- directpm, hotpm, shieldpm, otherpm, hpm

Overhealing will be tunable separately for direct/hot/shield/other. This will enter into the addition formulas for the "-heal" metrics.
