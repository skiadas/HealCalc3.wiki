List the particulars of Druids.

### Buffs / Settings

#### Buffs

List special buffs that Druids get, that should affect the formulas

All heals get a 1.1 factor.

##### Leather Armor

Intellect increased by 5%

#### Enhanced Lifebloom

Healing Touch has 20% increased crit chance on target with Lifebloom

#### Living Seed

- Critical direct heals (Swiftmend, Regrowth, Healing Touch) plants a Living Seed
- On damage, heals target for 50% of initial heal (after the crit).
- Essentially a crit triples the heal.
- Crit contribution to average healing changes to `1+2*C` instead of `1+C`.

#### Empowered Rejuvenation

- Increases Rejuv duration by 3 seconds (one more tick? or more complicated?)

#### Naturalist

- 5% more of haste stat

#### Omen of Clarity

- Lifebloom periodic healing has 4% chance to make next regrowth free

#### Tree of Life

- Increases healing done 15%. Buffs rejuv, WG, Regrowth.
- 30 seconds
- 3 minute CD
- TODO: Decide how to incorporate

#### Soul of the forest

#### Settings

List customizable settings that Druids should have

- Nature's Swiftness: Whether to show HT with it or without
- Tree of Life?
- TODO: Decide what to do with Genesis
- TODO: Decide how to show Lifebloom and what to do about the heal at end
- TODO: Soul of the forest

TODO

##### Glyph of Rejuvenation

- Reduces cast time of HT by 10% if 3+ targets with RJ

##### Glyph of Regrowth

- Removes hot but makes guaranteed crit

### Mastery

Harmony: 1.25 factor on mastery stat. Straight healing buff

### Spells

List the spells to include, their coefficient, cast time and other particulars

##### Lifebloom

- Mana cost: 4.5% base mana = 4.5% * 32000 = 1440
- Coef: 5.52 over 15 seconds, ticks every second  (wowhead off)
- Upon expiration: Heals coef 2.011
- Cast time: Instant
- TODO: Perhaps just show the healing per second effect of having lifebloom on a target
- Other factors: 1.1

##### Wild Growth

- Mana cost: 37.75% base mana = 37.75% * 32000 = 12080
- Targets: 5 (6 if glyphed)
- Healing amount reduced over time. (TODO: How does that play out with new hot system?)
- Coef: 2.8 over 7 seconds, ticks every second (TODO: confirm)
- Cooldown: 8 second (10 if glyphed)
- Cast time: 1.5 seconds
- 2 more targets under Tree of Life

NOTE: Unlike other hots, WG does not scale with haste. It instead adds a single tick, equal to the last tick, as long as you have any non-zero haste.

##### Wild Mushroom

- Mana cost: 21.6% base mana = 21.6% * 32000 = 6912
- Targets: 3
- Coef: 4.7 * 0.12 every 2 seconds for 30 seconds
- Cast time: Instant
- Other factors: 1.1

##### Tranquility

- Mana cost: 18.4% of base mana = 18.4% * 32000 = 5888
- Targets: All raid
- Coef: 2.502 every 2 seconds, for 8 seconds
- Cast time: 8 seconds
- Cooldown: 5 minutes (8 - 3 from Malfurion's gift)
- Other factors: 1.1

##### Swiftmend

- Mana cost: 13% of base mana = 13% * 32000 = 4160
- Coef: 3.5
- Cast time: Instant
- Cooldown: 15 seconds
- Other factors: 1.1

##### Rejuvenation

- Mana cost: 9.45% of base mana = 9.45% * 32000 = 3024
- Coef: 2.28 overall, ticks every 3 seconds for 12+3 seconds
- Germination: +3 seconds (TODO: Need to incorporate it)
- Cast time: Instant
- Other factors: 1.1

##### Regrowth

- Mana cost: 18.63% of base mana = 18.63% * 32000 = 5962
- Cast time: 1.5 seconds
- Coef: 2.1871 * 1.1
- Hot coef: 0.546264 * 1.1 over 12 seconds (tick every 2 seconds)
- Has an extra 60% chance to crit (Seems to be only on base)
- Living Seed comes only out of the crit of the main part
- Glyph of regrowth: Removes hot, make guaranteed crit
- Get free casts from omen. Set up a setting for how many casts free. Perhaps just have it on/off?
- TODO: How does Nature's Swiftness affect it?

##### Healing Touch

- Mana cost: 10.35% of base mana = 10.35% * 32000 = 3312
- Cast time: 2.5 seconds
- Coef: 3.6
- Reduces cooldown on Nature's Swiftness by 2 seconds, but probably not affecting us
- Glyph of Rejuvenation: Reduces cast time by 10%
- Other factors: 1.1 (Not sure from where, but it's there)

##### Genesis

- TODO

##### Force of Nature

- TODO

##### Cenarion Ward

- TODO

##### Ysera's gift

- TODO

##### Wrath (Dream of Cenarius)

- TODO
