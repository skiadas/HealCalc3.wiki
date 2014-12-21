List the particulars of Disc.

### Buffs / Settings

#### Buffs

List special buffs that Disc gets, that should affect the formulas

TODO

##### Mysticism

Intellect increased by 5%

##### Grace

Increases healing and absorbs by 30%

TODO: Does it work on all spells? How does it interact with Spirit Shell?

##### Enlightenment

- Prayer of Healing has 10% increased crit chance
- Gain 5% more crit strike stat from all sources

##### Spiritual Healing

25% increased healing from Heal, Flash Heal, Prayer of Mending

##### Enhanced Focused Will

Increases damage by 5% per stack of Will (triggers from taking damage, 2 stacks maximum)

##### Archangel

5% increased healing per evang stack (up to 5). 18 seconds, 30 second cd.

The healing increase does not affect Atonement healing.

##### Empowered Archangel

Next PoH or FH after Archangel 100% crit.

##### Borrowed Time

40% more of the haste stat from all sources

#### Settings

List customizable settings that Disc should have

TODO

##### Glyph of Penance

Cost increased 20%

##### Glyph of Prayer of Mending

One fewer charge, but 60% more healing on first target.

##### Glyph of Inquisitor

Initial damage from PW:Solace and Holy Fire 25% increased.

TODO: Does it translate to healing?

### Mastery

Shield Mastery: 1.6 multiplier on the "mastery" score.

All healing buffed by half that amount. All shields buffed by that amount.

Changes the main formula:

```
AvgHeal = coef * SP * (1 + C + C*M) * (1 + 0.5 * M) * (1 + V) * (1 + 0.6 * MS) * specials
```

### Spells

List the spells to include, their coefficient, cast time and other particulars

##### Penance

- Mana cost: 1.2% of base = 1.2% * 160000 = 1920
- 20% more expensive (2304) with glyph
- Cast time: 2 seconds
- 3 ticks, each with coef 2.2 (220%)  (In-game looks more like 2.6)
- Other factors: 1.3 (Grace), ?

- Offensive Penance coef: 3.678 for all 3 ticks (1.226) (and no Grace)

TODO

##### Flash Heal

- Mana cost: 4.1& of base = 4.1% * 160000 = 6560 (Actual cost seems 10% more)
- Cast time: 1.5 seconds
- Coefficient: 3.32657
- Other factors: 1.3 (Grace), 1.25 (Spiritual Healing), an extra 1.1 ("Improved Renew")

TODO

##### Heal

- Mana cost: 2.0% of base = 2% * 160000 = 3200
- Cast time: 2.5 seconds
- Coefficient: 3.3264 (332.64%)
- Other factors: 1.3 (Grace), 1.25 (Spiritual Healing), an extra 1.1 ("Improved Renew")

TODO

##### Prayer of Healing

- Mana cost: 7.128% of base = 7.128% * 160000 = 11405 (wowhead tooltip slightly wrong)
- Cast time 2.5 seconds
- Coeff: 2.21664
- Targets: 5
- Increased crit chance 10%
- Guaranteed crit after Archangel
- Other factors: 1.3 (Grace)

##### Prayer of Mending

- Mana cost: 2.4% of base = 2.4% * 160000 = 3840
- Cast time: 1.5 seconds
- Coeff: 0.833?
- Targets: 5 (4 glyphed)
- Other factors: 1.3 (Grace), 1.25 (Spiritual Healing)
- Note: In-game tooltip is wrong, wowhead link not clear. Best way to test: Get hit.

TODO: Allow customizable number of targets perhaps?

TODO

##### Holy Fire

- Mana cost: 1% of base = 1% * 160000 = 1600
- Cast time: Instant
- Coeff: 1.3761
- Ticks: 9 ticks, each second, coef 0.29835 overall
- CD: 10 seconds
- Does NOT benefit from mastery, nor grace

##### Power Word: Solace

- Mana cost: 0. Restores 2% * 160000 = 3200 mana back
- Cast time: Instant
- Coeff: 1.8348
- Ticks: 9 ticks, each second, coef 0.1989 overall
- CD: 10 seconds
- Does NOT benefit from mastery, nor grace

##### Smite

- Mana cost: 1.5%. 1.5% * 160000 = 2400
- Cast time: 1.5 seconds
- Coeff: 0.92448
- Does NOT benefit from mastery, nor grace

##### Power Word: Shield

- Mana cost: 2.4% of base. 2.4% * 160000 = 3840
- Cast time: instant
- Coeff: 7.8
- Can multistrike, can crit
- Scales with versatility
- No other factors (just shield mastery, sp, vers)

TODO

##### Holy Nova

- Mana cost: 1.6% of base = 2560
- Cast time: instant
- Coeff: 0.7313  (wowhead tooltip wrong?)
- Other factors: None
- Targets: 5
- Can crit, can multistrike

TODO

##### Cascade

- Mana cost: 2.4% of base = 3840
- Cast time: 1.5 seconds
- Coeff: 0.8305
- Targets: up to 30
- Other factors: 1.3 (grace)
- Cooldown: 25 secs
- TODO: Can multistrike, can crit

TODO: Customizable setting for number of targets

##### Halo

- Mana cost: 3.6% of base = 5760
- Cast time: 1.5 seconds
- Coeff: 2.874
- Targets: up to 30 (raid size)
- Other factors: 1.3 (grace)
- Cooldown: 40 secs
- Can multistrike

TODO: Customizable setting for number of targets

##### Divine Star

- Mana cost: 2% of base = 3200
- Cast time: instant
- Coeff: 0.6518 (wowhead tooltip wrong?)
- Targets: up to 30 (raid size)
- Other factors: 1.3 (grace)
- Cooldown: 15 secs
- 2 heals on each target
- Can multistrike

TODO: Customizable setting for number of targets

##### Clarity of Will

- Mana Cost: 3.15% of base = 5040  (wowhead tooltip wrong)
- Cast time: 2.5 seconds
- Coeff: 8.58  ( = 6 * 1.1 * 1.3)
- Mastery, SP, VS
- TODO: Can it crit?
- TODO: Can it multistrike?

TODO

##### Saving Grace

- Mana cost: 3% of base = 4800 (CHECK)
- Cast time: 1.5 seconds
- Coeff: 6.3 (CHECK)
- Other factors?
- TODO: Can it crit?
- TODO: Can it multistrike?

TODO: TODO: How (and if) to factor in the future healing reduction

##### Words of Mending

TODO: How to factor this in?
