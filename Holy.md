#### Passives
##### Mysticism
 +5% Intelligence
##### Divine Providence
 +5% to Multistrike Rating, +20% inreased Multristrikes. (1.26 to Rating, 1.2 to MS Raidbuff)
##### Serendipity
 proccs off Binding Heal and Flash Heal (Surge of Light included). Reduces casttime and manacost of next PoH or Heal by 20%/ 40%.
 - maybe include as e.g. BH + BH + PoH Spells? Huge HPS and very good HPM

##### Words of Mending
 Effectively adds 0.5725 healing to every spell you cast (except Solace and Lightwell)
##### Scaling
 Mastery effects every Spell except Power Word: Shield, Solace. Lightwell, Holy Word: Sanctuary and periodic healing of Renew are not increased by mastery, but by haste. Multristrike fully works on every spell.
#### Spells
##### Binding Heal
- Mana cost: 3440 (4644)
- Cast time: 1.5
- Coeff: 1.32996 * 1.25 * 1.1 * 2 (3)
- Factors: 1.25 Spiritual Healing, Binding Heal Glyph

##### Flash Heal
- Mana cost: 6624
- Cast time: 1.5
- Coeff: 3.32657 * 1.25 * 1.1
- Factors: 1.25 Spiritual Healing

##### Heal
- Mana cost: 3200
- Cast time: 2.5
- Coeff: 3.3264 * 1.25 * 1.1
- Factors: 1.25 Spiritual Healing, Serendipity

##### Renew
- Mana cost: 2400
- Cast time: instant
- Coeff: (0.22 + 0.44 * 5) * 1.25 * 1.15 * 1.1
- Factors: 1.25 Spiritual Healing, 1.15 Rapid Renewal, 0.22 scales with mastery, 0.44 scales with haste

##### Saving Grace
- Mana cost: 4800
- Cast time: 1.5
- Coeff: 6.3 * 1.1

##### Holy Word: Serenity
- Mana cost: 2851
- Cast time: instant
- Coeff: 4.15294 * 1.1

##### Holy Word: Sanctuary
- Mana cost: 4000
- Cast time: 0.5
- Coeff: 0.0845775 * 1.1 * 15
- Factors: Scales with haste, caps on 6

##### Lightwell
- Mana cost: 5920
- Cast time: 0.5
- Coeff: 1.0989 * 1.1 * 15
- Factors: Scales with haste, Glyph of Deep Wells (+2 charges), Glyph of Lightwell (+50% heal)

##### Power Word: Shield
- Mana cost: 3840
- Cast time: instant
- Coeff: 1.5435 * 1.2
- Factory: Glyph of PW:S procs mastery

##### Power Word: Solace
- Mana cost: -3200
- Cast time: instant
- Coeff: 1.8348 + 0.1989 * 9
- Factors: second coeff scales with haste


##### Circle of Healing
- Mana cost: 7698
- Cast time: instant
- Coeff: 2.221666 * 1.1
- Factors: Circle of Healing Glyph

##### Prayer of Healing
- Mana cost: 11405
- Cast time: 2.5
- Coeff: 2.21664*1.1
- Factors: Serendipity

##### Clarity of Purpose
- Mana cost: 7360
- Cast time: 2.5
- Coeff: 1.1 * (1+ CurrentHealth/MaxHealth)
- Factors: Scales with Health of your target, Serendipity

##### Prayer of Mending
- Mana cost: 3840
- Cast time: 1.5
- Coeff: 1.145 * 5(throu testing)
- Factors: Glyph of Prayer of Mending, Words of Mending (adds 0.5 of a jump of bonusheal to every healing spell except Lightwell and Solace. Scales with manacost of spells)

##### Divine Hymn
- Mana cost: 7040
- Cast time: 8
- Coeff: 6.16 * 1.075
- Factors: Heals the whole raid, 2nd 3rd and 4th tick are increased by +10%

##### Cascade
- Mana cost: 3840
- Cast time: 1.5
- Coeff: 0.8305 * 1.1
- Factors: Caps on 31 targets

##### Divine Star
- Mana cost: 3200
- Cast time: instant
- Coeff: 0.566695 * 1.15 * 1.1 * 2 *6
- Factors: 15% Hotfix, Hits 2 times, caps on 6 targets

##### Halo
- Mana cost: 5760
- Cast time: 1.5
- Coeff: 2.874 * 1.1
- Factors: Caps on 6 targets