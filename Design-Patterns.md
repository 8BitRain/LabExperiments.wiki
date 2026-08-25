# Design Patterns in LabExperiments

This page maps the patterns from Robert Nystrom's [*Game Programming Patterns* — "Design Patterns Revisited"](https://gameprogrammingpatterns.com/design-patterns-revisited.html) onto where they actually show up in this codebase. The repo's own README calls out Flyweight, Command, and Observer by name, so all three get a section.

A general note on reading this section: the patterns here aren't always textbook-pure. This is a lab, so you'll see partial implementations, patterns that are half-migrated from an older approach, and a couple of places where the *intent* is clearly a pattern even if the execution has rough edges. That's noted inline rather than glossed over.

---

## Flyweight

Nystrom's framing: an object's data splits into **intrinsic state** (shared, unchanging, safe to reuse across every instance — like a tree's mesh and textures) and **extrinsic state** (unique per instance — like one tree's position and tint). Flyweight pulls the intrinsic part into a single shared object that many instances point to, instead of duplicating it everywhere.

### Where it lives: `AbilityComponent` / `MeleeAttackComponent` as the shared "model"

`Abilitiy/Ability Component/AbilityComponent.cs` is a `ScriptableObject`:

```csharp
[CreateAssetMenu(fileName = "AbilityComponent", menuName = "ScriptableObjects/AbilityComponent", order = 1)]
public class AbilityComponent : ScriptableObject
{
    public MovementDirection travelDirection;
    public Vector3 maxTravelDistance;
    public float travelSpeed;
    public bool collision;
    public float keepAliveTime;
    public AnimationComponent animationComponent;
    public float hitBoxStartDelay;
    public float hitBoxDuration;
    public CollisionComponent collisionComponent;
    public AudioComponent audioComponent;
    public CameraSettings cameraSettings;
    public ScreenShakeComponent screenShakeComponent;
    // ...
}
```

This is the intrinsic state — travel behavior, hitbox timing, scale curves, audio, camera settings — all the *tuning* for an ability that's identical every time that ability is used. `MeleeAttackComponent` (`MeleeAttack/AttackComponent/MeleeAttackComponent.cs`) subclasses it for melee-specific attacks and adds nothing new, which is itself telling: it exists purely so melee attacks can be authored and referenced as a distinct asset type in the editor.

Because these are `ScriptableObject` assets rather than fields on a `MonoBehaviour`, Unity only keeps **one instance in memory** per configured ability — a "Fireball" `AbilityComponent` asset is one asset on disk, referenced by every `MonoBehaviour` that uses that ability. This is the standard Unity translation of Flyweight: instead of a C++ pointer to a shared `TreeModel`, you get a serialized reference to a shared asset.

The extrinsic half lives on the `MonoBehaviour` side:

```csharp
// Abilitiy/Ability Component/ModularAbilityComponent.cs
public class ModularAbilityComponent : MonoBehaviour, IAbilityComponent
{
    public AbilityComponent abilityComponent;   // <- shared/intrinsic
    public HitBox hitBox;                        // <- this instance's hitbox
    public Projectile projectile;                // <- this instance's projectile
    public GameObject VFX;
    public CameraSettings cameraSettings;
}
```

and per-cast runtime state on `AbilityEntity` (`Abilitiy/AbilityEntity.cs`) — the actual spawned GameObject for one cast of an ability, tracking its own timer, its own agent/caster reference, and its own hitbox instance. Two players casting the same ability at the same time get two `AbilityEntity`s and two `HitBox`es, but they read from the **same** `AbilityComponent` asset for damage, timing, and travel behavior.

`ModularAttackElement` (`MeleeAttack/AttackComponent/ModularAttackElement.cs`) does the identical split for melee: a shared `MeleeAttackComponent` plus per-instance `HitBox`/`Projectile`/`VFX` references.

### Where it's more of a "textbook Type Object" than pure Flyweight

Worth being honest about: Nystrom's chapter explicitly distinguishes Flyweight from the related **Type Object** pattern — Flyweight is purely a memory/performance optimization, Type Object is about avoiding a subclass explosion by lifting "types" into data. `AbilityComponent` is doing a bit of both here. The travel/collision/animation config isn't just saved memory — it's how new abilities get authored entirely in the Unity Inspector without writing a new C# class (see `GoldenOrbisAbility`, `GrapplerAbility`, `ReflectorAbility` in `EstonAbilities/`, all of which plug into this same `AbilityComponent` shape). That's a legitimate and common use of the pattern in Unity, just worth naming accurately rather than treating "shared ScriptableObject" as automatically textbook Flyweight.

### Also flyweight-flavored: `WeaponComponent`

`ScriptableObjects/WeaponComponent.cs` is a much smaller example of the same idea — `canFloat`, `floatIntensity`, `vibrateIntensity`, `floatDuration` — shared tuning data that `Weapon/ModularWeapon.cs` reads from rather than duplicating per weapon instance.

---

## Command

Nystrom's framing (his own preferred phrasing, paraphrased): a command object is a method call turned into data — a "reified" call you can store, pass around, delay, queue, or hand to something else to execute later, instead of invoking the behavior directly.

### Where it lives: `Skill` / concrete abilities as commands

`Abilitiy/Skill.cs` is the base class for every special ability:

```csharp
public class Skill : MonoBehaviour
{
    public virtual void UseSkill() { print("Generic superclass skill called"); }
    public void SetPlayerReference(GameObject playerReference) { ... }
    public void SetPlayerAnimationController(AnimationController animationController) { ... }
    // ...
}
```

`AbilityController.UseAbility()` (`Abilitiy/AbilityController.cs`) is the invoker. It doesn't contain any ability-specific logic — no fireball math, no dash logic — it just resolves which `Skill` prefab is bound to whichever face button was pressed, instantiates it, wires up the context that command needs (`InitializeAbility`), and calls the one abstract entry point:

```csharp
abilityNorthInstance = Instantiate(specialAbilityNorth);
InitializeAbility(abilityNorthInstance);
abilityNorthInstance.UseSkill();
```

This is exactly Nystrom's "directions for actors" shape: the input-handling code doesn't call `fireball()` or `dash()` directly — it holds a reference to a `Skill` (the command object), and a separate step (`InitializeAbility`) hands that command the actor context it needs (player reference, animation controller, cooldown controller, spawn point) before it's executed. Swapping which `Skill` prefab is bound to "North" reconfigures the whole button without touching `AbilityController` at all — the same decoupling Nystrom describes for remappable input.

Concrete commands are `MoonBolt`, `Darknet`, and `ShadowLine` (`Abilitiy/Moonbolt/`, `Abilitiy/Darknet/`, `Abilitiy/ShadowLine.cs`) plus the `EstonAbilities/` set — each overrides `UseSkill()` with its own behavior, matching Nystrom's `JumpCommand`/`FireCommand` subclasses of a single `Command` base.

### A second command-shaped instantiation: `CombatAction`

`Combat/CombatAction.cs` follows a similar shape for melee hit resolution, though it's less cleanly separated. Rather than the hit-resolution logic living inline where a collision is detected, it's packaged into its own component that gets instantiated and configured after the fact:

```csharp
public void Initialize(float damage, float impactForce, AnimatorStateInfo animatorStateInfo,
    GameObject wielder, GameObject target, GameObject combatVFX, int hitCount, Transform hitBox)
{
    this.damage = damage;
    // ...
    this.initialized = true;
}
```

Once initialized, its `Update()` loop ticks through the hit sequence (dealing damage/poise damage per hit, up to `hitCount`) until it destroys itself. It's a request — "resolve this hit" — turned into an object with its own lifecycle, closer in spirit to Command than to a plain data class, though it doesn't implement `execute()`/`undo()` as a formal interface the way `Skill.UseSkill()` does. There's no undo support anywhere in the combat code, which tracks — undo/redo is Nystrom's classic *use case* for Command, but this codebase doesn't need it (no turn-based rollback, no editor undo stack), so only the "reified call, executed later, elsewhere" half of the pattern shows up. That's a reasonable and common partial adoption — you don't have to buy the whole pattern to get value from part of it.

### What isn't Command, despite superficially looking like it

`MeleeAttackController.PerformMelee()` and `CombatController.AttackStart()` (`Combat/CombatController.cs`, `MeleeAttack/MeleeAttackController.cs`) read player input and branch directly with `switch` statements on enums (`MeleeAttackType.Light` / `.Heavy`, `currentComboState`). This is the "dead simple" pre-Command implementation Nystrom opens the chapter with — direct calls, no reified request object, no remapping without editing the switch. It's not wrong (input remapping isn't a listed goal here), just worth knowing that combat *input handling* and ability *casting* took two different architectural approaches in the same codebase.

---

## Observer

Not explicitly asked about, but the README lists it alongside Flyweight and Command, and it's the pattern doing the most day-to-day work in this codebase — worth a section since it explains a lot of the "how do these disconnected systems find out about each other" questions.

### Where it lives: three different observer implementations

1. **C# events on `EventsManager`** (`Combat/EventsManager.cs`) — a singleton MonoBehaviour holding `event Action<...>` fields (`TriggerHitbox`, `Parried`, `AbilityWindowActiveLockInput`) and `UnityEvent`s (`onParry`, `onPlayerDefeated`, `onBossDefeated`). Subjects call `EventsManager.instance.OnX(...)`; anything that cares subscribes with `+=`. `HitBox` subscribes to `EventsManager.instance.TriggerHitbox` in `OnEnable`/unsubscribes in `OnDisable`/`OnDestroy` — textbook observer lifecycle management.

2. **Static events on individual components**, bypassing `EventsManager` entirely — `HitBox.collision`, `HurtBox.recievedCollision`, `CombatController.onEnterTargetAttackState`. `CombatController` subscribes directly: `HurtBox.recievedCollision += ApplyDamagedLogic;`. This works but means there are two separate places to look for "who's listening to combat events" depending on which one you're chasing.

3. **`ScriptableObject` event channels** (`ScriptableObjects/Events/GameEvent.cs`, `IGameEventListener.cs`, `UnityGameEventListener.cs`) — the most decoupled of the three. A `GameEvent` asset maintains its own list of `IGameEventListener`s and calls `OnEventRaised()` on each when `Raise()` is invoked; a subject needs only a reference to the `GameEvent` asset, not to any specific listener. This is lifted from Ryan Hipple's "Game Architecture with Scriptable Objects" Unite 2017 talk — credited directly in the file header — and is comparatively underused relative to the other two mechanisms.

If you're adding a new cross-system notification, options 1 and 3 are the more maintainable homes for it; option 2 is harder to discover later since there's no central registry of "what events exist."

See [[Events-and-Data-Architecture]] for more on how these three coexist and when each gets used.