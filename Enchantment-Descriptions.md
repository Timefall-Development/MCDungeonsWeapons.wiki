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

... (387 lines left)
Collapse
Enchantments.md
12 KB
﻿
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

## Jungle Poison ⚔
Applies Poison to the target for 1 minute.

**Poison strength**: `1/2/3` 

<details>
<summary>Incompatibility</summary>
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

## Multishot 🏹
Same as vanilla Minecraft, also enabled for bows.


## Phantom's Mark 🏹
Applies Glowing to the target.

**Duration**: `5/10/15` seconds


## Poison Cloud ⚔🏹
Summons a poison cloud around the target that doesn't affect the user.

**Poison Strength**: `1/2/3`

**Chance**: `30%`

<details>
<summary>Incompatibility</summary>

`Chains, Echo, Exploding, Gravity, Poison Cloud, Shockwave, Smiting, Swirling, Thundering, Weakening`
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
Deals 100% of the original damage as lightning damage in an area centered around the user.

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