# Dialogue and Yarn Spinner

The `Dialogue/` folder is small — two scripts — and the actual dialogue authoring (the `.yarn` files, dialogue runner setup, node graph) isn't present in this view of the repo, which suggests either those assets live elsewhere in the Unity project (not synced here) or dialogue is still early-stage. What *is* here is the glue between Yarn Spinner and this game's UI.

## `PortraitAndDialogueController` — the `[YarnCommand]` bridge

`Dialogue/PortraitAndDialogueController.cs` is where Yarn Spinner actually talks to gameplay code:

```csharp
using Yarn.Unity;
// ...
[YarnCommand("set_portrait")]
public void SetPortrait(string portraitOwner)
{
    switch (portraitOwner)
    {
        case "angel": /* show angel portrait, set textbox tint */ return;
        case "oji":   /* show oji portrait, set textbox tint */ return;
        case "luck":  /* show luck portrait, set textbox tint */ return;
        case "curse": /* show curse portrait, set textbox tint */ return;
        default: return;
    }
}
```

`[YarnCommand("set_portrait")]` registers this method as a **custom command** callable from `.yarn` script, meaning a dialogue node can call:

```
<<set_portrait "angel">>
```

and this method swaps which of four portrait `Image`s is active and recolors the dialogue textbox background to match the speaker (each of the four named characters — angel, oji, luck, curse — gets its own tint). This is the standard Yarn Spinner integration pattern: dialogue content stays in `.yarn` files, and anything that needs to touch actual GameObjects (portraits, VFX, camera cuts, unlocking a door) goes through a `[YarnCommand]`-tagged method like this one.

If you're adding a new speaker or a new dialogue-triggered effect, this is the file to extend — either add a case to `SetPortrait` for a new character, or add a new `[YarnCommand]`-tagged method for a new effect (e.g. `set_camera_angle`, `play_sfx`).

## `ContinueButtonListener`

`Dialogue/ContinueButtonListener.cs` is currently a thin shell — it has an `OnAim` input callback and a `Button` reference, but its `Update()` is an empty stub (`//if()`). Read this as scaffolding for "press a button to advance dialogue" rather than a finished implementation; there's no visible call into Yarn Spinner's dialogue runner (e.g. no `DialogueRunner.Continue()` call) yet.

## What to check before extending this

Because there's no dialogue runner or `.yarn` asset visible in this slice of the repo, confirm in the Unity Editor:
- Which GameObject has the actual Yarn Spinner `DialogueRunner` component, and whether `PortraitAndDialogueController` is attached to the same object or a sibling it can reach.
- Whether `ContinueButtonListener.button` is wired to `DialogueRunner`'s continue action in the Inspector (since it isn't wired in code).