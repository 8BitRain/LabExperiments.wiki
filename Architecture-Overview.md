<html><body>
<!--StartFragment--><html><head></head><body><h1>Architecture Overview</h1>
<h2>Folder map</h2>
<p>The repo is flat by Unity standards — most folders sit at project root rather than nested under <code>Assets/Scripts/...</code> in the view GitHub shows, and a fair number of one-off scripts (<code>Grapple.cs</code>, <code>Orogene.cs</code>, <code>Asteroid.cs</code>, <code>AfterImage.cs</code>) live at the very top level as loose experiments rather than inside a folder. Roughly, the folders break down into:</p>
<p><strong>Core combat &amp; abilities</strong></p>
<ul>
<li><code>Combat/</code> — hitboxes, hurtboxes, the player's melee combo state machine (<code>CombatController</code>), the central <code>EventsManager</code></li>
<li><code>MeleeAttack/</code> — a second, more modular melee-attack pipeline (<code>MeleeAttackController</code>, <code>MeleeAttackComponent</code>, <code>ModularAttackElement</code>)</li>
<li><code>Abilitiy/</code> <em>(sic — folder name is misspelled in the repo)</em> — the special-ability/skill system (<code>Skill</code>, <code>AbilityController</code>, <code>AbilityEntity</code>, plus concrete abilities like <code>MoonBolt</code>, <code>Darknet</code>, <code>ShadowLine</code>)</li>
<li><code>EstonAbilities/</code> — a second set of concrete abilities (<code>GoldenOrbisAbility</code>, <code>GrapplerAbility</code>, <code>ReflectorAbility</code>) built on the <code>Abilitiy/</code> framework</li>
<li><code>Weapon/</code>, <code>Weapon.cs</code> — weapon components</li>
</ul>
<p><strong>AI</strong></p>
<ul>
<li><code>BehaviorDesigner/Actions/</code> and <code>BehaviorDesigner/Conditionals/</code> — Behavior Designer tree nodes (see [[AI-and-Behavior-Designer]])</li>
<li><code>Directors/</code> — <code>AIDirector</code>, which spawns waves of enemies</li>
<li><code>Adversary/</code> — enemy base classes (<code>Adversary</code>, <code>Enemy</code>, <code>FlyingUnit</code>, <code>WoodenDummy</code>)</li>
</ul>
<p><strong>Data &amp; events</strong></p>
<ul>
<li><code>ScriptableObjects/</code> — the data/config layer; also contains <code>ScriptableObjects/Events/</code>, a small ScriptableObject-based event system (<code>GameEvent</code>, <code>IGameEventListener</code>) lifted from Ryan Hipple's "Game Architecture with Scriptable Objects" talk (credited in-code)</li>
<li><code>Enums/</code> — shared enums (<code>Animations</code>, <code>DamageAnimations</code>, <code>DefenseAnimations</code>)</li>
</ul>
<p><strong>Presentation</strong></p>
<ul>
<li><code>Dialogue/</code> — Yarn Spinner integration (see [[Dialogue-and-Yarn-Spinner]])</li>
<li><code>UI/</code>, <code>Animation/</code>, <code>VFX/</code>, <code>Camera/</code>, <code>Audio/</code> — supporting presentation layers</li>
<li><code>Effects/</code>, <code>Physics/</code> — small standalone effect/physics helpers</li>
</ul>
<p><strong>Movement &amp; misc</strong></p>
<ul>
<li><code>Player/</code>, <code>Movement/</code> — player movement components</li>
<li><code>ProceduralGeneration/</code> — level asset generation</li>
<li><code>Pickups/</code>, <code>Quests/</code>, <code>Status/</code>, <code>Tutorial/</code>, <code>Debug/</code>, <code>Helpers/</code> — smaller supporting systems</li>
<li><code>Mix&amp;Jam Freeflow Combat/</code> — a self-contained combat prototype, apparently adapted from a Mix and Jam tutorial; it doesn't share code with <code>Combat/</code> or <code>MeleeAttack/</code></li>
</ul>
<h2>How the pieces talk to each other</h2>
<p>There isn't one single event bus — there are effectively <strong>three communication mechanisms</strong> layered on top of each other, which is worth knowing going in:</p>
<ol>
<li><strong><code>EventsManager</code> (singleton MonoBehaviour, <code>Combat/EventsManager.cs</code>)</strong> — C# <code>event Action&lt;...&gt;</code> fields plus <code>UnityEvent</code>s for things like <code>onParry</code>, <code>onPlayerDefeated</code>, <code>onLoadBoss</code>. Most combat/UI code calls <code>EventsManager.instance.OnX(...)</code>.</li>
<li><strong>Static C# events on individual components</strong> — e.g. <code>CombatController.onEnterTargetAttackState</code>, <code>HitBox.collision</code>, <code>HurtBox.recievedCollision</code>, <code>AbilityController.onActivateAbilityWindow</code>. These are subscribed to directly (<code>HurtBox.recievedCollision += ApplyDamagedLogic</code>) rather than routed through <code>EventsManager</code>.</li>
<li><strong>ScriptableObject <code>GameEvent</code>s</strong> (<code>ScriptableObjects/Events/</code>) — a decoupled, asset-based event channel where listeners register themselves (<code>UnityGameEventListener</code>). This is used more sparingly than the other two.</li>
</ol>
<p>See [[Events-and-Data-Architecture]] for detail on why this matters and how the ScriptableObject layer works.</p>
<h2>Two melee systems, side by side</h2>
<p>Worth flagging explicitly since it's easy to miss: <code>Combat/</code> and <code>MeleeAttack/</code> are <strong>two different, not-fully-unified implementations of player melee combat</strong>.</p>
<ul>
<li><code>Combat/CombatController.cs</code> drives combos through <code>Attack</code> structs (<code>Attack001</code>–<code>Attack006</code>) and raw <code>HitBoxController</code> calls.</li>
<li><code>MeleeAttack/MeleeAttackController.cs</code> drives combos through <code>MeleeAttackBase</code> instances pulled from ScriptableObject <code>MeleeAttackComponent</code>s (the Flyweight-flavored version — see [[Design-Patterns]]).</li>
</ul>
<p>If you're extending combat, check which controller a given prefab actually uses before assuming the other one applies.</p>
<h2>Third-party dependencies (inferred from <code>using</code> statements)</h2>

Namespace | Library | Used for
-- | -- | --
BehaviorDesigner.Runtime, BehaviorDesigner.Runtime.Tasks | Behavior Designer | AI trees
Yarn.Unity | Yarn Spinner | Dialogue, [YarnCommand] hooks
Cinemachine | Cinemachine | Camera rigs, CinemachineScreenShake
DG.Tweening | DOTween | Movement tweens, knockback, delayed calls
UnityEngine.InputSystem | Unity Input System | All input binding
UnityEngine.Timeline / Playables | Unity Timeline | Referenced in CombatController (usage looks partial/unused in what's shown)

</body></html><!--EndFragment-->
</body>
</html>