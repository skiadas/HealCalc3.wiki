Details on the various stats and how they scale at lvl 100.

Also lists classes that get more of the stat.

Should account for bonuses

### Intellect

1094 base intellect (1042 if you take out the 5%). All classes get 5% extra int if wearing the appropriate type of gear.

Raid-wide buff gives us an extra 5% on top of all that.

Heroic presence: Plus 65 int

Basic formula:

```
Int = (1042 + GearInt + HeroicPresence? + delta) * 1.05 * 1.05 (raid buff)
```

1 Intellect gives 1 Spellpower

### Spirit

782 base spirit.

Spirit translates to combat regen. The formula for mana regen is:

```
MP5 = 3200 + 2.061 * Spirit
```

We start with 160k mana.

### Critical Strike

Start with 5% critical strike base. Then add 0.00909% per point of crit stat

TODO: List which classes get bonus!

Disc gets 5% more crit stat from all sources.

### Multistrike

Grants two extra chances to deliver heal/attack at 30% of normal.

TODO: Investigate effect on procs

Start with 0. Get 0.01514% per point of multistrike stat

TODO: List which classes get bonus!

### Versatility

Increases damage/healing done.

Get 0.00769% per point of versatility stat

Atonement does NOT double-dip

TODO: List which classes get bonus!

### Haste

Gain 0.01% for each haste stat

The resulting percent is multiplicative with other haste effects.

Druids get 5% more of the stat

TODO: List which classes get bonus!

### Mastery

Each point of mastery stat gives 0.00909 of "mastery", and intermediate score. Also everyone starts with 8 units of this mastery.

Raid buff gives another 550 mastery, which is 5 units.

This score is then converted to a percentage with different factors for each spec:

- Disc: times 0.8% for the heal part, 1.6% for the shield
- Druid: times 1.25%
- Holy: 1.3%
- TODO for other specs

TODO: List which classes get bonus!

### Spellpower

Get one SP per point of intellect, plus an amount from weapon.

TODO
