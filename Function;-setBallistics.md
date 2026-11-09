### `setBallistics`

```
setBallistics(<weapon>, <steering>, <lead_min>, <lead_max?>)
```
```lua
setBallistics(NewWeaponType, 0, 0.9);
```

#### Contents

- [Summary](#summary)
- [Description](#description)
- [Marked as a 'hit' or a 'miss', and striking](#marked-as-a-hit-or-a-miss-and-striking)
- [Where a shot is fired](#where-a-shot-is-fired)
- [Steered shots](#steered-shots)
- [Ballistic shots](#ballistic-shots)
- [Ballistic lead](#ballistic-lead)
  - [Ballistic lead on turrets and gimbles](#ballistic-lead-on-turrets-and-gimbles)
  - [Ballistic lead's 90° limit](#ballistic-leads-90-limit)
- [Other fire types](#other-fire-types)
- [Arguments](#arguments)
- [Examples](#examples)
- [Comments](#comments)

#### Summary

- **`steering = 1`** (the default): shots marked as a 'hit' home in on the target; shots marked as a 'miss' pass through most ships, and are only struck by a ship that's nearly still, or whose family is flagged with `damage` in `setAccuracy`. See [Steered shots](#steered-shots).
- **`steering = 0`** (ballistic): every shot flies straight and strikes whatever it runs into first, whether marked as a 'hit' or a 'miss'. See [Ballistic shots](#ballistic-shots).
- **Ballistic lead** (`lead_min`, `lead_max`) aims ahead of a moving target, but works out the flight time from the target's distance _now_. It's accurate only while the target keeps its distance: shots pass in front of an approaching target and behind a receding one, and it can't aim more than 90° off the weapon's own aim. Faster shots shrink the error. See [Ballistic lead](#ballistic-lead).
- **Turrets and gimbles** lead moving targets on their own (native leading), far better than ballistic lead; adding ballistic lead makes them worse. Ballistic lead is only worth it for `Fixed` weapons. See [Ballistic lead on turrets and gimbles](#ballistic-lead-on-turrets-and-gimbles).
- **Damage:** a shot marked as a 'miss' that strikes deals a fraction of the damage ([setMissProperties](Function;-setMissProperties)), and a friendly ship that's struck takes `WeaponFire.FriendlyFireRatio` (`0.5` in the stock game) of it. See [Ballistic shots](#ballistic-shots).
- **A `Bullet` weapon with any `"Miss"` result** never strikes: its shots end as they pass their target. See [AddWeaponResult](Function;-AddWeaponResult).
- **Other fire types:** beams get no ballistic lead or steering, missiles and mines ignore `setBallistics`, and spawned bursts affect everything in range. See [Other fire types](#other-fire-types).
- **The firing ship's [attack style](Variable;-AttackStyles)** can shift a weapon's aim for a few seconds (the stock `frontal_frigate` does). See [Where a shot is fired](#where-a-shot-is-fired).

#### Description

Sets two independent things on a weapon:

- **How its shots fly** (`steering`): _steered_, the classic Homeworld 2 behaviour where a shot marked as a 'hit' (by its accuracy roll) homes in on the target, or _ballistic_, where shots fly straight and strike whatever they run into.
- **Ballistic lead** (`lead_min`, `lead_max`): how far ahead of a moving target it aims its shots. This is separate from the _native_ leading turrets and gimbles do on their own (see [Where a shot is fired](#where-a-shot-is-fired)).

Called in a `.wepn` file. A weapon that never calls it defaults to `setBallistics(NewWeaponType, 1, 0)`: steered, with no ballistic lead.

The main sections describe `Bullet` weapons (the fire type set in [StartWeaponConfig](Function;-StartWeaponConfig)). Other fire types are covered under [Other fire types](#other-fire-types). A `Bullet` weapon with any `"Miss"` result in [AddWeaponResult](Function;-AddWeaponResult) is an exception throughout: its shots never strike, and instead end as they pass their target, applying only their `"Miss"` results there.

#### Marked as a 'hit' or a 'miss', and striking

Every shot first rolls against the weapon's accuracy (see [setAccuracy](Function;-setAccuracy) and [setAccuracyFalloff](Function;-setAccuracyFalloff)), which marks it as a **'hit'** or a **'miss'**. The mark is a property of the shot, fixed when it's fired; it says nothing yet about where the shot ends up. (Gearbox call these _aimed_ and _unaimed_ shots.)

Separately, a shot **strikes** something when it physically runs into it, and only then does it deal damage. The mark decides how the shot is fired and what it's allowed to strike, so a shot marked as a 'hit' can fail to strike its target, and one marked as a 'miss' can still strike it.

Shots marked as a 'miss' follow [setMissProperties](Function;-setMissProperties): they're fired off-target, within its miss cone, at its miss speed and lifetime, and deal a fraction of the damage if they strike something (see that page for the details). Whether one can strike what it runs into depends on `steering` (see [Steered shots](#steered-shots) and [Ballistic shots](#ballistic-shots)).

A weapon with low accuracy against its target therefore regularly sends whole bursts into empty space. In tests, a copy of the Vaygr Battlecruiser's forward gun (40% accuracy against frigates) struck a still frigate with 8 of 20 bursts; the same gun with 100% accuracy struck with all 10 of 10.

#### Where a shot is fired

A shot leaves along the weapon's own aim, which depends on how the weapon is mounted (see [StartWeaponConfig](Function;-StartWeaponConfig)):

- **A turret** turns to track its target. **A gimble** doesn't turn: like a `Fixed` weapon it points along its hardpoint, but it can fire at a target anywhere inside its cone (`setAngles`). Both aim ahead of a moving target by themselves (_native_ leading), with no ballistic lead at all. In tests they did this well, **much better than ballistic lead does** (see [Ballistic lead on turrets and gimbles](#ballistic-lead-on-turrets-and-gimbles)). These weapons may still have ballistic lead added to them regardless, in which case the two types of leading will be blended (which is almost always a reduction in accuracy in this case).
- **A `Fixed` weapon** never aims itself: its aim is its hardpoint's direction, wherever the target is. With no ballistic lead it only strikes a target in its line of fire.

The ship's [attack style](Variable;-AttackStyles#effect-on-weapon-fire) can also shift that aim for a few seconds at a time (the stock `frontal_frigate` does, while firing).

A shot marked as a 'miss' is turned off that aim by a random angle within the miss cone. [Ballistic lead](#ballistic-lead) only changes the aim of a shot marked as a 'hit'.

#### Steered shots

`steering = 1`, the default.

- **Marked as a 'hit':** fired along the weapon's own aim (see [Where a shot is fired](#where-a-shot-is-fired)), then turns towards the target every update as it flies (it homes in), as long as the target is still ahead of it.
- **Marked as a 'miss':** fired off-target, and usually phases straight through whatever it runs into. It strikes only under the following conditions:
  - **hits a ship of a family flagged with `damage` in [setAccuracy](Function;-setAccuracy)**, always. A family's entry there can take a second, undocumented key, `damage`: `{Frigate = 0.6, damage = 1}`.
    - The order of the two keys doesn't matter, and neither does the case of `damage` (`Damage` works too).
    - Any non-zero number flags the family, including fractions and negative numbers. `0`, or a value that isn't a number, doesn't.
    - Always put it in the same entry as its family: an entry with only `damage` in it doesn't flag anything.

    No stock weapon uses this functionality.
  - **hits any other ship that's nearly holding still**, by chance. The chance depends on the ship's current speed against its `mainEngineMaxSpeed` (the `.ship` file's value) divided by `Formation.VelocityMultiplier` from `scripts/tuning.lua` (`0.7` in the stock game). So with the stock tuning, a ship is judged against about 1.43 times its `mainEngineMaxSpeed`:
    - under about 7% of its `mainEngineMaxSpeed`: always struck;
    - between about 7% and 43%: struck by chance, falling evenly from certain to never. Each roll's chance is `(0.30 - 0.7 * speed / mainEngineMaxSpeed) / 0.25`: 92% at 10% of its `mainEngineMaxSpeed`, 78% at 15%, 50% at 25%, 22% at 35%;
    - over about 43%: never struck.

    The chance is rolled each time the shot crosses the ship's hull: once going in, and once coming out. So a shot passing through a ship normally gets **two rolls**, however long it spends inside (in tests, 150/s shots were struck about as often as 600/s ones). A shot fast enough to cross the whole hull within one game update only gets one. Shares of steered shots marked as a 'miss' that struck a frigate flying straight at the weapon (four to five runs of about 40 shots each, 600/s shots):

    | Frigate's speed, of its `mainEngineMaxSpeed` | Struck | One roll | Two rolls (expected) |
    |---|---|---|---|
    | 10% | 90–100% | 92–95% | 99–100% |
    | 15% | 82–95% | 78–79% | 95–96% |
    | 25% | 68–77% | 50–51% | 75–76% |
    | 35% | 23–44% | 22–23% | 39–41% |
    | 15% (a frigate with `mainEngineMaxSpeed` 1000, at 148/s) | 90–100% | 78–79% | 95–96% |

    A mod that changes `Formation.VelocityMultiplier` (described in `tuning.lua` as the fraction of the slowest ship's max speed that formations fly at) moves these limits with it.

  Anything that isn't a ship (asteroids, etc.) is always phased through.

#### Ballistic shots

`steering = 0`.

- **Marked as a 'hit':** fired along the weapon's own aim (see [Where a shot is fired](#where-a-shot-is-fired)), adjusted by any [ballistic lead](#ballistic-lead), and flies straight. It strikes whatever it runs into first: the target, or anything in the way.
- **Marked as a 'miss':** fired off-target, and flies straight. It strikes whatever it runs into first, ship or not, regardless of how fast the thing it collided with is moving.

A ship on the firing ship's own side or an allied one takes only part of the damage when struck: the weapon's damage times `WeaponFire.FriendlyFireRatio` in `scripts/tuning.lua` (`0.5` in the stock game). `0` turns friendly fire off, and so does leaving `FriendlyFireRatio` out of `tuning.lua`. In tests, a friendly frigate in the way took half the damage an enemy one did.

#### Ballistic lead

`lead_min` and `lead_max` add ballistic lead to shots marked as a 'hit' (never to those marked as a 'miss'), and only for `Bullet` weapons. Each such shot picks a random fraction between `lead_min` and `lead_max` (so `lead_max` spreads shots out); `0` turns it off.

**How ballistic lead predicts.** For each shot, the weapon works out how long the shot would take to reach the target _where it is now_, then aims at where the target will be after that long (blended with the weapon's own aim, including any native leading, by the shot's lead fraction). It doesn't check how long the shot takes to reach that new aim point, which is only the same if the target keeps the same distance from the weapon. For example, with 600/s shots and a target 3,000 away, the weapon works out 5 seconds of flight and aims at where the target will be in 5 seconds:

- **A target holding its distance** (still, or crossing straight in front as it passes the nearest point): the aim point is still about 3,000 away, the shot takes about 5 seconds, and it arrives with the target. Ballistic lead is accurate.
- **An approaching target**: the aim point is nearer (say 2,500 away), so the shot gets there in about 4.2 seconds, before the target does, and passes in **front of its nose**. It has aimed too far ahead.
- **A receding target**: the aim point is further away, so the shot gets there after the target has passed and goes **behind its tail**. It hasn't aimed far enough ahead.

The error grows quickly with the target's speed, and it shifts during an engagement as the target's distance changes (even a target crossing straight in front comes closer, then moves away again). In-game tests with a fixed (non-turreted) ballistic weapon, full ballistic lead (`lead_min = 1`), 600/s shots, and a frigate about 3,000 away (ten runs of about 8 shots each; the firing ship used the `justshoot` [attack style](Variable;-AttackStyles), so nothing but the weapon decided its aim):

| Target | Shots that struck (of about 80) |
|---|---|
| crossing straight in front at 20/s, 31/s or 51/s | 78 |
| crossing straight in front at 206/s | 40 (a block of about four shots in a row in each run, early on) |
| approaching at 45° at 103/s | 60 (the later shots, as it got closer) |
| receding at 45° at 103/s | 20 (only the first one or two shots) |
| flying straight away at 31/s | all |

A shot struck this frigate when it passed within about 65 units of its centre, so the faster and the more head-on or tail-on the target, the less ballistic lead helps. (Stock weapons only use ballistic lead at `0.9` and `0.96`, on ballistic weapons.)

##### Ballistic lead on turrets and gimbles

A turret or gimble already aims ahead of a moving target on its own (native leading; see [Where a shot is fired](#where-a-shot-is-fired)), and its native aim is far better than ballistic lead's. With full (`1`) ballistic lead, its native aim is replaced by ballistic lead's prediction, so it does no better than a fixed weapon; with `0.9`, a tenth of its native aim is kept. The same tests, with the same 600/s shots (ten runs of about 8 shots each; strikes of about 80; gimble / turret):

| Target | Fixed, ballistic lead `1` | Ballistic lead `1` | Ballistic lead `0.9` | **No ballistic lead** (native only) |
|---|---|---|---|---|
| approaching at 45° at 103/s | 60 | 56 / 54 | 76 / 71 | **79 / 69** |
| receding at 45° at 103/s | 20 | 17 / 16 | 42 / 36 | **69 / 61** |
| crossing straight in front at 206/s | 40 | 39 / 39 | 42 / 43 | **80 / 76** |
| crossing straight in front at 51/s | 78 | 80 / 76 | 79 / 80 | 80 / 77 |
| crossing straight in front at 31/s | 78 | 78 / 78 | 72 / 79 | 77 / 80 |
| crossing straight in front at 20/s | 78 | 77 / 80 | 80 / 76 | 79 / 78 |
| flying straight away at 31/s | all | 78 / 79 | 74 / 79 | 77 / 79 |

The firing ships used the `justshoot` attack style. With the stock `frontal_frigate` style, the no-lead gimble struck noticeably less (55 against the 206/s crossing, 54 against the approaching one): see [Attack styles](Variable;-AttackStyles#effect-on-weapon-fire).

So on a turret or gimble, ballistic lead makes fast targets _harder_ to hit, and the stock `0.9` only partly so. Ballistic lead is therefore only worth considering for `Fixed` weapons, which have no native aim.

##### Ballistic lead's 90° limit

**Ballistic lead can't aim more than 90° away from the weapon's own direction.** A fixed weapon with full ballistic lead, firing one shot a second for a minute at a still target, over three runs:

| Target's angle off the weapon's axis | Shots that struck |
|---|---|
| 0° | 55–56 of 56 |
| 45° | 53–56 of 56 |
| 80° | 49–56 of 56 |
| 100° | **0 of 56** |
| 135° | **0 of 56** |

Against a target more than 90° round, the shot is fired as if the weapon had no ballistic lead: along the weapon's own direction (for a fixed weapon, its axis), so every shot flies off into empty space while the weapon keeps firing. The same happens to a moving target: one passing the weapon's side stopped being struck as it neared 90°. A turret, which turns to follow its target, should rarely run into this; fixed weapons do.

#### Other fire types

- **`Missile` and `Mine`**: `setBallistics` has no effect.
- **`InstantHit`**: no ballistic lead and no steering; the beam follows the weapon's aim. A beam marked as a 'miss' is pointed slightly off that aim (by roughly 1–2°).
  - Steered: a beam marked as a 'miss' goes through the same things a steered bullet would ([Steered shots](#steered-shots)) and carries on.
  - Ballistic: a beam marked as a 'miss' strikes whatever it crosses.
  - Unlike a bullet, a beam marked as a 'miss' that strikes something does full damage (`setMissProperties`' damage range isn't applied).
- **`SphereBurst`**: no ballistic lead and no steering. Bursts are spawned by another weapon's shots (`AddWeaponResult(..., "SpawnWeaponFire", ...)`). Anything spawned that way (a burst, or a spawned bullet or beam) is always marked as a 'hit', whatever its own accuracy and `setBallistics`, so a burst affects every ship in its radius, at any speed. In tests, a steered or ballistic burst with almost every burst meant to be marked as a 'miss', and a burst spawned by a shot marked as a 'miss', all damaged a frigate flying at full speed with every burst, and dealt the same damage as an ordinary burst.

#### Arguments

| **Param** | **Type** | **Description** |
|---|---|---|
| `weapon` | `UserData` | The weapon being defined; this should be `NewWeaponType`. |
| `steering` | `number` (`0` or `1`) | `1`: steered shots (the default). `0`: ballistic shots. Note that `0` is the one that _enables_ ballistics. |
| `lead_min` | `number` | The smallest fraction of [ballistic lead](#ballistic-lead) given to a shot marked as a 'hit'. `0` turns ballistic lead off. |
| `lead_max` | `number?` | The largest fraction of ballistic lead. Defaults to `lead_min`, giving every shot marked as a 'hit' the same lead. |

#### Examples

From the stock weapons:

```lua
setBallistics(NewWeaponType, 1, 0.0); -- steered, no ballistic lead (the classic Homeworld 2 behaviour)
setBallistics(NewWeaponType, 0, 0.0); -- ballistic, fired straight at the target
setBallistics(NewWeaponType, 0, 0.9); -- ballistic, with 90% ballistic lead
```

Picking the ballistic lead at random for each shot spreads them along the target's path:

```lua
setBallistics(NewWeaponType, 0, 0.7, 1.0); -- ballistic, each shot marked as a 'hit' gets between 70% and 100% ballistic lead
```

#### Scope

- [Weapon](Scope;-Weapon)

#### Related Pages

- [setAccuracy](Function;-setAccuracy)
- [setAccuracyFalloff](Function;-setAccuracyFalloff)
- [setMissProperties](Function;-setMissProperties)
- [StartWeaponConfig](Function;-StartWeaponConfig)
- [Function Reference](Function-Reference)


## Comments

- Corrections welcome.
- **History:** the original Homeworld (Homeworld 1 / "Classic") aimed its projectiles ballistically, while Homeworld 2 used only steered shots driven by its accuracy tables. Remastered runs on the Homeworld 2 engine, so steered stays the default (`1`), and ballistic (`0`) is the mode HWRM added. That's likely why the first argument reads as "steering" rather than "ballistics enabled".
- In the stock weapons, ballistics is chosen per weapon rather than per game: of the 47 weapons that set it to `0`, 29 belong to Homeworld 1 races (Kushan, Taiidan, Kadeshi, Turanic) and 18 to Homeworld 2 races (Hiigaran, Vaygr). Most stock weapons don't call `setBallistics` at all, so they're steered.
- Of the stock weapons that call it, most use `setBallistics(NewWeaponType, 0, 0.0)`. Ballistic lead is only used with ballistic shots (`0`), at `0.9` or `0.96`.
- Earlier findings: [Discord](https://discord.com/channels/128196211969753088/500389732954537984/843956894954684436), [Gearbox forums](https://forums.gearboxsoftware.com/t/ballistics-modelling-better-but-not-100/1507324). From the latter:

> On weapons with steering (non ballistic), the engine ensures that a percentage of shots fired will strike the target based on the accuracy table within the weapon. On weapons without steering (ballistic), the weapon aims directly at the target and fires (or ahead of/behind, if deflection capable), and whether it hits or not is subject to bullet speed, target speed, weapon range and target behavior. The accuracy table is used to determine the number of shots that are considered "aimed". An aimed shot does full damage if it strikes the target, an unaimed shot is subject to the miss rules (miss cone, Hi/Lo damage, miss speed and miss lifetime) to determine bullet damage and behavior.
