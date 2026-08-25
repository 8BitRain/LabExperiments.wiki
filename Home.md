<html><body>
<!--StartFragment--><html><head></head><body><h1>LabExperiments Wiki</h1>
<blockquote>
<p>A Unity sandbox for prototyping movement mechanics, combat, AI behavior, and dialogue systems, built as a testbed for game design patterns (Flyweight, Command, Observer) and code modularity.</p>
</blockquote>
<p>This wiki documents the code in <a href="https://github.com/8BitRain/LabExperiments"><code>8BitRain/LabExperiments</code></a>. The repo's own description sums up its purpose:</p>
<blockquote>
<p>"The Lab is a coding space to experiment with different movement mechanics, game design patterns like flyweight, command, and observer, and general refactors."</p>
</blockquote>
<p>That framing matters for how you should read this codebase: it's a <strong>lab</strong>, not a shipped game. Expect commented-out experiments, <code>TODO</code>s, and a few "why did I do it this way" moments — that's the point of the repo, and this wiki calls those out rather than papering over them.</p>
<h2>Pages</h2>
<ul>
<li><strong>[[Architecture-Overview]]</strong> — folder map, how systems talk to each other, third-party libraries in use</li>
<li><strong>[[Design-Patterns]]</strong> — where and how Flyweight, Command, and Observer actually show up in the code, with file/line-level pointers</li>
<li><strong>[[Combat-System]]</strong> — hitboxes/hurtboxes, the melee combo system, the ability/skill system</li>
<li><strong>[[AI-and-Behavior-Designer]]</strong> — Behavior Designer actions/conditionals, <code>AIDirector</code>, wave spawning</li>
<li><strong>[[Dialogue-and-Yarn-Spinner]]</strong> — how Yarn Spinner is wired into the dialogue UI</li>
<li><strong>[[Events-and-Data-Architecture]]</strong> — the ScriptableObject-driven event bus and data layer</li>
</ul>
<h2>Quick orientation</h2>

If you want to understand... | Start here
-- | --
How an attack actually deals damage | [[Combat-System]] → "Hitboxes and Hurtboxes"
Why abilities are ScriptableObjects | [[Design-Patterns]] → "Flyweight"
How enemies decide what to do | [[AI-and-Behavior-Designer]]
How dialogue triggers gameplay (portraits, etc.) | [[Dialogue-and-Yarn-Spinner]]
How disconnected systems communicate without direct references | [[Events-and-Data-Architecture]]


<h2>Third-party assets/libraries referenced in code</h2>
<ul>
<li><strong>Behavior Designer</strong> (<code>BehaviorDesigner.Runtime</code>, <code>BehaviorDesigner.Runtime.Tasks</code>) — AI behavior trees</li>
<li><strong>Yarn Spinner</strong> (<code>Yarn.Unity</code>) — branching dialogue, via <code>[YarnCommand]</code></li>
<li><strong>Cinemachine</strong> — camera rigs, screen shake</li>
<li><strong>DOTween</strong> (<code>DG.Tweening</code>) — tweened movement, knockback, VFX timing</li>
<li><strong>Unity's new Input System</strong> (<code>UnityEngine.InputSystem</code>) — all player input</li>
</ul>
<p>This page is a map, not a changelog — it reflects the structure of the code as read, not every commit.</p></body></html><!--EndFragment-->
</body>
</html># LabExperiments Wiki

> A Unity sandbox for prototyping movement mechanics, combat, AI behavior, and dialogue systems, built as a testbed for game design patterns (Flyweight, Command, Observer) and code modularity.

This wiki documents the code in [`[8BitRain/LabExperiments](https://github.com/8BitRain/LabExperiments)`](https://github.com/8BitRain/LabExperiments). The repo's own description sums up its purpose:

> "The Lab is a coding space to experiment with different movement mechanics, game design patterns like flyweight, command, and observer, and general refactors."

That framing matters for how you should read this codebase: it's a **lab**, not a shipped game. Expect commented-out experiments, `TODO`s, and a few "why did I do it this way" moments — that's the point of the repo, and this wiki calls those out rather than papering over them.

## Pages

- **[[Architecture-Overview]]** — folder map, how systems talk to each other, third-party libraries in use
- **[[Design-Patterns]]** — where and how Flyweight, Command, and Observer actually show up in the code, with file/line-level pointers
- **[[Combat-System]]** — hitboxes/hurtboxes, the melee combo system, the ability/skill system
- **[[AI-and-Behavior-Designer]]** — Behavior Designer actions/conditionals, `AIDirector`, wave spawning
- **[[Dialogue-and-Yarn-Spinner]]** — how Yarn Spinner is wired into the dialogue UI
- **[[Events-and-Data-Architecture]]** — the ScriptableObject-driven event bus and data layer

## Quick orientation

| If you want to understand... | Start here |
|---|---|
| How an attack actually deals damage | [[Combat-System]] → "Hitboxes and Hurtboxes" |
| Why abilities are ScriptableObjects | [[Design-Patterns]] → "Flyweight" |
| How enemies decide what to do | [[AI-and-Behavior-Designer]] |
| How dialogue triggers gameplay (portraits, etc.) | [[Dialogue-and-Yarn-Spinner]] |
| How disconnected systems communicate without direct references | [[Events-and-Data-Architecture]] |

## Third-party assets/libraries referenced in code

- **Behavior Designer** (`BehaviorDesigner.Runtime`, `BehaviorDesigner.Runtime.Tasks`) — AI behavior trees
- **Yarn Spinner** (`Yarn.Unity`) — branching dialogue, via `[YarnCommand]`
- **Cinemachine** — camera rigs, screen shake
- **DOTween** (`DG.Tweening`) — tweened movement, knockback, VFX timing
- **Unity's new Input System** (`UnityEngine.InputSystem`) — all player input

This page is a map, not a changelog — it reflects the structure of the code as read, not every commit.