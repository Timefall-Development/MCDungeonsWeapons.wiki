## Accelerate 🏹
Increases attack speed for each consecutive shot. Resets three seconds after the attack.

<details>
<summary>Incompatibility</summary>

`Multishot, Overcharge`
</details>

## Ambush ⚔
Deals extra damage whilst sneaking and invisible.

**Damage**: `15/30/45%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Anima Conduit ⚔
Converts all the experience received from a kill into healing.
When the player is at full health the player receives the remaining experience instead.

**Healing**: `10/20/30%` of the experience value.

<details>
<summary>Incompatibility</summary>

`Soul Siphon, Soul Devourer`
</details>

## Bonus Shot 🏹
Fires an arrow towards the nearest entity in sight within `20` blocks.

**Damage**: `10/17/24%` of the original projectile.

<details>
<summary>Incompatibility</summary>

`Multishot`
</details>

## Burst Bowstring 🏹
Shoots nearby mobs when you jump, costing one arrow per jump per level. Projectiles deal 40% of an arrow's damage.

**Damage**: `40%` of the original projectile.

## Chain Reaction 🏹
Fires `4` extra arrows from the position of the enemy hit. The new arrows have the same properties as the original arrow.

**Chance**: `10/20/30%`

<details>
<summary>Incompatibility</summary>

`Infinity`
</details>

## Chains ⚔
Pulls enemies together and slows them down.

**Range**: `1.5/3.0/4.5` blocks

**Duration**: `5/10/15` seconds

**Chance**: `20%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Charge ⚔🏹
Gives the Speed 4 effect whilst attacking an enemy.

**Duration**: `1/2/3` seconds

**Chance**: `10%`

<details>
<summary>Incompatibility</summary>

`Tempo Theft`
</details>

## Cobweb Shot 🏹
Places a cobweb wherever the arrow lands.

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`
</details>

## Committed ⚔
Deals extra damage relative to the health of the target. Deals 0 extra damage at 100% health, increasing linearly to 0% health.

**Damage**: 0 to `20/40/60%` of the player's attack damage.

**Chance**: `20%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Critical Hit ⚔
Deals a critical hit without jumping.

**Chance**: `20/30/40%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Dipping Poison 🏹
Gives 8 poisoned arrows upon drinking a health potion.

<details>
<summary>Incompatibility</summary>

`Infinity, Replenish`
</details>

## Dynamo ⚔🏹
Increases the damage of your next attack after jumping. This effect can stack up to 20 times.

<details>
<summary>Damage formula</summary>

`Dynamo Status Effect Level * (((Dynamo Enchantment Level - 1) * 0.25 + 1) * 0.1)`
</details>

<details>
<summary>Incompatibility</summary>

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Echo ⚔
Deals AOE sound damage in an area of 3 blocks. The damage is the same as the triggering attack.

**Chance**: `25/40/55%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Enigma Resonator ⚔🏹
Attacks deal additional damage relative to the number of levels that the user has.
<details>
<summary>Damage formula</summary>

`log(XP_Levels * _Level + 20) / 3.25 - 1`
</details>

**Damage**:

| XP Levels |  I  | II  | III |
|-----------|:---:|:---:|:---:|
| 5         | 0%  | 4%  | 9%  |
| 10        | 4%  | 9%  | 20% |
| 20        | 9%  | 20% | 34% |
| 50        | 37% | 47% | 58% |
| 100       | 47% | 66% | 77% |
| 150       | 58% | 77% | 89% |

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`

`Sharpness, Bane of Arthopods, Smite`
</details>

## Exploding ⚔
Creates an explosion on kill, dealing damage to enemies around the user.

**Damage**: `20/40/60%` of the dead enemy's max health.

**Chance**: `20%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Freezing ⚔
Slows and gives mining fatigue to enemies for one minute.

**Chance**: `40/50/60%`

<details>
<summary>Incompatibility</summary>

`Fire Aspect`
</details>

## Fuse Shot 🏹
Arrow has a chance to explode on impact, dealing damage to enemies within 3 blocks.

**Chance**: `35/50/65%`

<details>
<summary>Incompatibility</summary>

`Gravity`
</details>

## Gravity ⚔🏹
Pulls in enemies towards the entity hit.

**Distance**: `4/5/6` blocks 

**Chance**: `30%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike, Fuse Shot`
</details>

## Growing 🏹
Deals extra damage based on distance, maxing out at 33.3 blocks.

**Damage**: `3/6/9%` per block


## Guarding Strike ⚔🏹
Grants Resistance 2 on kill.

**Duration**: `2/3/4` seconds


## Illager's Bane ⚔
Attacks do extra damage to Illagers.

**Damage**: `20/40/60%`

<details>
<summary>Incompatibility</summary>

`Damage`
</details>

## Leeching ⚔
Heals the user for a percentage of the enemy's max health on kill.

**Healing**: `40/60/80%` of the dead enemy's max health.

<details>
<summary>Incompatibility</summary>

`Healing`
</details>

## Levitation Shot 🏹
Applies Levitation to the target.

**Duration**: `10/20/30` seconds

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`
</details>

## Overcharge 🏹
Continue to hold the ranged attack button to double, triple, or quadruple charge a bow, increasing its damage each time. The number of overcharges that can be made is determined by the level of Overcharge.

**Damage**: `200/300/400%`

<details>
<summary>Incompatibility</summary>

`Accelerate, Power, Punch`
</details>

## Multishot 🏹
Same as vanilla Minecraft with respect to crossbows; unique to the Bow of Lost Souls with respect to bows. For the secondary arrow to fire, there must be multiple entities around as the bow to fire the second arrow at a secondary target. The idea behind this is that the second arrow is being fired by the souls of the bow, not by the player.

## Pain Cycle ⚔
Attacking drains your life to grant one stack of Pain Cycle. At 5 stacks, your pain is channeled into your next attack.

<details>
<summary>Incompatibility</summary>

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike, Fuse Shot`
</details>

## Phantom's Mark 🏹
Applies Glowing to the target.

**Duration**: `5/10/15` seconds

## Poison Cloud ⚔🏹
Summons a poison cloud around the target that doesn't affect the user.

**Poison Strength**: `1/2/3`

**Chance**: `30%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Levitation Shot, Shockwave, Smiting, Swirling, Thundering, Weakening`
</details>

## Poisoning ⚔
Applies Poison to the target for 3 seconds.

**Poison strength**: `1/2/3` 

<details>
<summary>Incompatibility</summary>
</details>

## Prospector ⚔
Gives 1 emerald on monster kills.

**Chance**: `5/10/15%`

## Radiance ⚔🏹
Summons a regeneration cloud around the target that only affects allies.

**Regeneration Strength**: `1/2/3` 

**Chance**: `20%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening, Healing`
</details>

## Rampaging ⚔
Grants Haste 2 on kill.

**Duration**: `5/10/15` seconds.

**Chance**: `10%`

## Refreshment ⚔🏹
Refills empty bottles as health potions on kill.

**Amount**: Up to `1/2/3` bottles, as long as there are enough empty slots.

## Replenish 🏹
Can recover an arrow upon firing.

**Chance**: `10/17/24%`

<details>
<summary>Incompatibility</summary>

`Infinity`
</details>

## Ricochet 🏹
Bounces the arrow towards another target within 10 blocks after hitting an enemy.

**Damage**: `10/17/24%` of the original damage.

## Rushdown ⚔
Grants Speed 2 on kill.

**Duration**: `5/10/15` seconds

## Shadow Barb (Unique to the Veiled Crossbow)
Firing from a crossbow will not break Shadow Form (see Shadow Shot).

## Shadow Shot (Unique to the Veiled Crossbow and Shadow Crossbow)
A chance to grant player Shadow Form (Invisibility) on a kill.

## Shared Pain (Unique to the Starless Night)
If a player overkills* a mob, the leftover damage will be dealt to a nearby mob, if present.

*"Overkilling" is defined as dealing more damage that the mob has health. Therefore, if a mob has 2 health left, and the player deals 5 damage, 3 of that damage will be applied to a nearby mob (5 - 2 = 3)

<details>
<summary>Incompatibility</summary>

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Shockwave ⚔
Deals 25% of the original damage as explosion damage in an area of 3 blocks centered around the target.

**Chance**: `25/40/55%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Smiting ⚔
Deals 125% of the original damage to undead enemies around the target, if the target is also an undead enemy.

**Distance**: `3/6/9` blocks

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`

`Sharpness, Bane of Arthopods, Smite`
</details>

## Soul Devourer ⚔
Grants increased experience from experience orbs.
Off-hand weapon also contributes to the total level if it has the Dual-Wielding property.

**Experience**: `33.3%` per level of soul devourer.

<details>
<summary>Incompatibility</summary>

`Anima Conduit, Soul Siphon`
</details>

## Soul Siphon ⚔
Grants extra experience on kill.

**Experience**: `1/2/3`

**Chance**: `10%`

<details>
<summary>Incompatibility</summary>

`Anima Conduit, Soul Devourer`
</details>

## Stunning ⚔
Applies Slowness 10 and Nausea to the target for 1 minute.

**Chance**: `35/50/65%`

## Swirling ⚔
Deals 50% of the original damage in an area of 3 blocks centered around the user.

**Chance**: `25/40/55%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Tempo Theft 🏹
Steals the speed of the target, applying Slow to the target and granting Speed to the user.

**Duration**: `80` seconds

**Slow Strength**: `1/2/3`

**Speed Strength**: `1/2/3`

<details>
<summary>Incompatibility</summary>

`Charge`
</details>

## Thundering ⚔
Deals 100% of the original damage as lightning damage in an area centered around the user. Thundering _can_ charge a creeper if the lightning hits it.

**Distance**: `5/10/15` blocks

**Chance**: `20%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`
</details>

## Void Shot 🏹
Deal multiplicative damage.

**Damage**: `x2/3/4`

**Chance**: `25%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Void Strike ⚔
Deal multiplicative damage.

**Damage**: `x2/4/6`

**Chance**: `15%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`

`Ambush, Committed, Critical Hit, Enigma Resonator, VoidShot, VoidStrike`
</details>

## Weakening ⚔
Summons a weakness cloud around the target that doesn't affect the user.

**Weakness Strength**: `1/2/3`

**Chance**: `30%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`
</details>

## Wild Rage 🏹
Hitting an enemy has a chance to send it into a rage, making it hostile towards everyone.

**Chance**: `10/20/30%`