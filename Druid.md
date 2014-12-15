List the particulars of Druids.

### Buffs / Settings

#### Buffs

List special buffs that Druids get, that should affect the formulas

TODO

##### Leather Armor

Intellect increased by 5%

#### Enhanced Lifebloom

Healing Touch has 20% increased crit chance on target with Lifebloom

#### Living Seed

- Critical direct heals (Swiftemnd, Regrowth, Healing Touch) plants a Living Seed
- On damage, heals target for 50% of initial heal (before crit?)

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

- Nature's Swiftness?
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

- Mana cost: 4.5% base mana = 4.5% * 60000 = 2700
- Coef: 5.50935 over 15 seconds, ticks every second  (TODO: confirm)
- Upon expiration: Heals coef 2.011 (TODO: Confirm and look for factors)
- Cast time: Instant
- TODO: Perhaps just show the healing per second effect of having lifebloom on a target

##### Wild Growth

- Mana cost: 37.75% base mana = 37.75% * 60000 = 22650
- Targets: 5 (6 if glyphed)
- Healing amount reduced over time. (TODO: How does that play out with new hot system?)
- Coef: 2.8 over 7 seconds, ticks every second (TODO: confirm)
- Cooldown: 8 second (10 if glyphed)
- Cast time: 1.5 seconds
- 2 more targets under Tree of Life

##### Wild Mushroom

- Mana cost: 21.6% base mana = 21.6% * 60000 = 12960
- Targets: 3
- Coef: 3.5 * 0.12 every 2 seconds for 30 seconds
- Cast time: Instant

##### Tranquility

- Mana cost: 18.4% of base mana = 18.4% * 60000 = 11040
- Targets: All raid
- Coef: 2.502 every 2 seconds, for 8 seconds
- Cast time: 8 seconds
- Cooldown: 5 minutes (8 - 3 from Malfurion's gift)

##### Swiftmend

- Mana cost: 13% of base mana = 13% * 60000 = 7800
- Coef: 3.5
- Cast time: Instant
- Cooldown: 15 seconds

##### Rejuvenation

- Mana cost: 9.45% of base mana = 9.45% * 60000 = 5670
- Coef: 2.28 overall, ticks every 3 seconds for 12+3 seconds (+3 with germination??)
- Cast time: Instant

##### Regrowth

- Mana cost: 18.63% of base mana = 18.63% * 60000 = 11178
- Cast time: 1.5 seconds
- Coef: 2.14812
- Hot coef: 0.546264 over 12 seconds (tick every 2 seconds)
- Has an extra 60% chance to crit (TODO: Both ticks and base?)
- Glyph of regrowth: Removes hot, make guaranteed crit
- Get free casts from omen. Set up a setting for how many casts free. Perhaps just have it on/off?
- TODO: How does Nature's Swiftness affect it?

##### Healing Touch

- Mana cost: 10.35% of base mana = 10.35% * 60000 = 6210
- Cast time: 2.5 seconds
- Coef: 3.6
- Reduces cooldown on Nature's Swiftness by 2 seconds, but probably not affecting us
- Glyph of Rejuvenation: Reduces cast time by 10%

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
