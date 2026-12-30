# Extending with code

You can add skills, powers, foe behaviors, boss moves, rules and lines of gear without changing a file of the package. On the page **Extend** of the Action RPG Studio choose what you want, give it a name and press **Create script**. A short script that already works opens, and its asset is made as soon as Unity has read the script. Press **Use it for...** to give it to a skill, a unique, a foe or a boss.

| What | Class | Where it is chosen |
|---|---|---|
| A skill | `CustomSkill` | field Custom of a skill |
| A power for unique gear | `CustomPower` | field Custom of a unique |
| A foe behavior | `CustomFoe` | field Custom of a foe |
| A move of a boss | `CustomMove` | Custom in its moves, the asset in Custom Moves |
| A rule that is always on | `CustomRule` | list on the page Extend |
| A line of gear | `CustomStat` | field Custom of an option |

Rules and powers hear what happens: `FoeHit`, `FoeFell`, `Drops`, `Hurt`, `LevelUp`, `SkillUsed`, `Dodged`, `Took`, `Wore`, `Step` and others. Some may change it: `Drops` what a foe leaves, `Hurt` the damage, `Sum` all values of the hero.

What code may do is on [Scripting API](api.md).

## Three habits keep a game sound

- An asset is shared by all games that run, also by tests. Keep nothing in its fields that changes while playing. `hero.Note("name", value)` keeps a number that is saved. `foe.timer` and `foe.step` are free for a behavior.
- Use `world.rng` for chance, never `Random`. Then the same seed gives the same game.
- Do not take or add foes while you go through `world.foes`. `Call` adds one safely.

## News for the rest of your game

The rest of your game listens to `GameEvents`: `FoeDefeated`, `BossDefeated`, `ItemDropped`, `ItemTaken`, `ItemWorn`, `HeroHit`, `HeroFell`, `LevelUp`, `ChestOpened`, `SkillUsed`, `ShrineUsed`, `GoldTaken` and `AreaEntered`. Sign up in `OnEnable`, sign off in `OnDisable`. Tests never raise these events.

## Examples

The examples are in the folder `Examples`, each a page long: a skill (`ThunderWalk`), a power (`RingOfBolts`), a foe (`GoldThief`), a boss move (`CrossOfFire`), a rule (`DoubleGoldWeekend`), a line of gear (`Might`) and a quest that listens to events (`HuntQuest`). The sample game does not use them, so the folder can be deleted.

## Saves

Saves stay safe when an extension is deleted. The hero, the gear and the notes load, the power is simply gone, and it is back when the extension is. The Studio tells you when a rule in its list is missing.

A whole power, as short as it can be:

```csharp
using PixelActionRpg;
using UnityEngine;

/// Every foe that falls bursts in fire.
[CreateAssetMenu(menuName = "My Game/Fire Harvest")]
public class FireHarvest : CustomPower
{
    public float radius = 2, damage = 1.2f;
    public override string About => "Every foe that falls bursts in fire.";
    public override void FoeFell(World w, Foe f) => w.Burst(f.pos, radius, damage * w.totals.attack, Element.Fire, .1f);
}
```

## Tests

`Window ▸ General ▸ Test Runner ▸ EditMode` has tests for every game in the project: no problems in the data, every map can be finished, drops follow the chances, the bag never loses or doubles anything, a saved hero comes back the same, and the first land can be won.
