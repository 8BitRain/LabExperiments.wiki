<html><body>
<!--StartFragment--><html><head></head><body><h1>AI and Behavior Designer</h1>
<p>Enemy AI is built on <strong>Behavior Designer</strong> (<code>BehaviorDesigner.Runtime</code>, <code>BehaviorDesigner.Runtime.Tasks</code>), a Unity behavior-tree asset. This codebase supplies its own custom tree nodes — Behavior Designer's editor is used to compose these into actual trees (not present in the C# source, since trees are typically serialized as scene/asset data rather than code).</p>
<h2>Custom Actions (<code>BehaviorDesigner/Actions/</code>)</h2>
<p>Each is a subclass of Behavior Designer's <code>Action</code>, overriding <code>OnStart()</code>/<code>OnUpdate()</code> and returning a <code>TaskStatus</code> (<code>Running</code> / <code>Success</code> / <code>Failure</code>):</p>

Action | What it does
-- | --
Chase | Moves toward targetGameObject, either via NavMeshAgent or direct Vector3.MoveTowards, with an option to lock the Y position. Returns Failure once within stoppingDistance (used as a branch condition, not literal failure).
StartCombat | Triggers a melee attack against the target via MeleeAttackController.PerformMelee(), with optional head-targeting (TargetLock).
Walk, Jump, Fall, Idle, Retreat | Movement/animation state actions.
Gaurd, CancelGaurd, Feint | Defensive AI behaviors.
Damage, Knockdown | Reaction actions when the AI takes a hit.
PlayAnimation | Generic animation trigger.
MoveLevel, SetLevelDestination | Movement tied to procedurally generated level assets (see ProceduralGeneration/).
SpawnLevelAsset, SpawnBossLevelAsset, SpawnWave | Spawning hooks, likely called from boss/wave-intro trees.
OffNavMeshLinkPositionCheck / -Status (conditionals) | NavMesh link traversal checks.


<p><code>WithinCombatRange</code> is worth reading if you're adding a new range-based gate — the <code>CombatRangeType</code> enum + <code>GetRangeTypeValue()</code> switch is the pattern the rest of the conditionals loosely follow.</p>
<h2><code>AIDirector</code> — wave spawning</h2>
<p><code>Directors/AIDirector.cs</code> is the encounter director, not itself a Behavior Designer node:</p>
<ul>
<li>Holds <code>Wave[] Waves</code> and <code>Wave[] BossWaves</code> (ScriptableObject wave definitions — see <code>ScriptableObjects/Wave.cs</code>), plus <code>Enemy[] AIEnemies</code> / <code>Enemy[] BossAI</code> prefab pools.</li>
<li>Builds a lookup dictionary (<code>AIUnit.AIUnitType</code> → <code>Enemy</code> prefab) at <code>Start()</code> so <code>SpawnAIUnits(Wave wave)</code> can spawn the correct prefab for each entry in a wave's unit list.</li>
<li>Tracks <code>spawnedWave</code> (a <code>List&lt;GameObject&gt;</code>) and, in <code>Update()</code>, fires <code>EventsManager.instance.onBossDefeated</code> once a boss wave has been spawned and the tracked list empties out — i.e., "boss defeated" is inferred from "all spawned boss-wave units are gone," not from a dedicated boss-HP event.</li>
</ul>
<h2>Adversary hierarchy</h2>
<p><code>Adversary/</code> holds the enemy class hierarchy: <code>Adversary</code> (base), <code>Enemy</code>, <code>FlyingUnit</code>, <code>WoodenDummy</code> (a static training-dummy target, useful for testing combat/AI actions without a full enemy). Concrete enemies like <code>Bladeclubber.cs</code> / <code>BladeclubberElite.cs</code> (top-level) build on top of this alongside the Behavior Designer trees driving their decision-making.</p></body></html><!--EndFragment-->
</body>
</html>