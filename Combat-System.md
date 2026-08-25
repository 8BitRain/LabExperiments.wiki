# Combat System

Combat is spread across `Combat/`, `MeleeAttack/`, and `Abilitiy/`. As noted in [[Architecture-Overview]], `Combat/` and `MeleeAttack/` are two parallel melee implementations — this page documents both, plus the shared hit-detection layer they both build on.

## Hitboxes and Hurtboxes

The core collision model is a standard hitbox/hurtbox split:

- **`HitBox`** (`Combat/HitBox.cs`) — attached to the attacker (or an attack's VFX/weapon), carries an `AbilityComponent` reference for damage/knockback/timing data, and fires static events (`collidedWithTarget`, `collision`) on `OnTriggerEnter` when it overlaps a layer-matched collider.
- **`HurtBox`** (`Combat/HurtBox.cs`) — attached to anything that can take damage, subscribes to `HitBox`'s static events in `OnEnable`, and filters for collisions that actually belong to *this* hurtbox instance (`if(this.gameObject != hurtBoxInstance) return;`) before re-broadcasting its own `recievedCollision` / `gotCollision` events.

This double layer of events (`HitBox` broadcasts → `HurtBox` filters and re-broadcasts) exists so that the code applying damage (`CombatController.ApplyDamagedLogic`) doesn't need any reference to the attacker — it just listens for "did *my* hurtbox get hit."

`HitBoxController` (`Combat/HitBoxController.cs`) activates/deactivates groups of hitboxes keyed by `AttackEnums.Attacks`, so each attack animation can turn on only the hitboxes relevant to that swing.

Multi-hit protection is handled per-hitbox: `HitBox.HasHitBoxCollidedWithTarget()` tracks a list of targets already hit during the current active window so one swing can't double-hit the same enemy.

## The `Combat/` melee pipeline

`CombatController` (`Combat/CombatController.cs`) drives the player's light-attack combo:

- `Attack` (`Combat/Attack.cs`) is a plain `MonoBehaviour`-attached config struct-like class: name, animation, cooldown, damage, knockback, VFX. Six are wired up as `Attack001`–`Attack006`.
- `Update()` reads the light-melee input action and switches on `currentComboState` (currently only states `0` and `1` are wired — a two-hit combo — see the "What isn't Command" note in [[Design-Patterns]]).
- `AttackStart(Attack, bool isComboTransition)` clears old hitboxes, sets the current attack, plays the attack SFX, fires `onEnterTargetAttackState`, updates the animator, and activates the new hitboxes.
- Blocking (`StartBlock`/`EndBlock`) freezes the animator (`animator.speed = 0`) and swaps into `State.DEFENDING`.
- `ApplyDamagedLogic` is the actual damage entry point, subscribed to `HurtBox.recievedCollision`.

`Combat/CombatAction.cs` is a separate, self-contained hit-resolution object (see [[Design-Patterns]] → Command) that gets `Instantiate`d and `Initialize()`d with a specific damage/target/hitCount, then ticks through applying damage, poise damage, and knockback (`FloatTarget`) once per frame until `hitCount` is reached, at which point it destroys itself.

## The `MeleeAttack/` pipeline (ScriptableObject-driven)

`MeleeAttackController` (`MeleeAttack/MeleeAttackController.cs`) is the more modular alternative:

- Light/heavy attacks are `MeleeAttackBase` prefabs, pulled from a `MeleeAttackBase[] lightAttacks` array to support light-attack combo chains, plus a single `heavyAttack`.
- Each `MeleeAttackBase` carries an `attackComponent` → `ModularAttackElement` → `MeleeAttackComponent` (the Flyweight-style shared config — see [[Design-Patterns]]).
- `PerformMelee()` checks stamina cost (read from the attack's shared `CollisionComponent.staminaCost`) before committing to the attack, supports **dash-in** (`DashIn()` — tweens the attacker toward a locked target if they're out of range, then performs the attack on arrival), and instantiates the attack instance via `InitializeAbility()`.
- `TargetingController` supplies the current lock-on target(s) for dash-in and attack-facing.

If you're adding a new player melee move, check `AIDirector`/prefab wiring to confirm which of the two systems (`Combat/` or `MeleeAttack/`) a given character actually uses — they don't currently share attack data.

## The ability/skill system

See [[Design-Patterns]] → Command for the full pattern breakdown. In short: `AbilityController` (`Abilitiy/AbilityController.cs`) maps four face buttons to four `Skill` prefabs, tracks a simple cooldown state per button (`0` = ready, `1` = cooling down, `2` = actively in use), and on press does `Instantiate` → `InitializeAbility` (wires up player reference, animation controller, cooldown controller, spawn point) → `UseSkill()`.

Concrete abilities live in `Abilitiy/` (`MoonBolt`, `Darknet`, `ShadowLine`) and `EstonAbilities/` (`GoldenOrbisAbility`, `GrapplerAbility`, `ReflectorAbility`). Each spawns an `AbilityEntity` — a per-cast GameObject that owns its own lifetime timer and hitbox, reading shared tuning from an `AbilityComponent` asset (see [[Design-Patterns]] → Flyweight).

`AbilityController` also owns dodge (`Dodge()` — tweens the player out of the way, briefly disables movement/gravity, has its own cooldown) and guard (`Gaurd()` *(sic)* — freezes movement, spawns a block VFX, drains stamina).

## Status and poise

- **`Status.cs`** (`Status/Status.cs`) — HP/stamina tracking (referenced throughout combat as `GetComponent<Status>()`).
- **`PoiseMeter.cs`** — a stagger meter separate from HP; when poise hits zero, `CombatAction.FloatTarget()` triggers a "float" knockdown state via `Bladeclubber.HandleFloatState()`.