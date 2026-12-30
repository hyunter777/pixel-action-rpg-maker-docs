# Scripting API

Everything is in the namespace `PixelActionRpg`. All rules are plain C# in `Assets/PixelActionRpg/Core`.

## The game in the scene

`GameRoot` sits in the scene and runs the game.

| Member | What it does |
|---|---|
| `NewRun(int seed, string kit = null, string difficulty = null)` | Starts a new game. `kit` is the id of a hero, such as `mage`; without one the hero can use all gear |
| `Continue()` | Goes on with the save. Returns `false` when there is none |
| `Title()` | Goes to the title screen |
| `SetLanguage(int index)` | Changes the language and remembers it |
| `World` | The game that is running |
| `database` | The `ActionRPGDatabase` with everything the Action RPG Studio edits |

`database.Word("Find {0}", name)` gives the words of the chosen language. `database.rules` and `database.magic` hold the numbers of the pages Rules and Magic.

## The world

`World.Step(float time, Command command)` moves the game on, and `events` tells what happened, so the rules also run without a scene. These methods are made for your own skills, powers, foes and rules:

| Method | What it does |
|---|---|
| `Hit(foe, damage, element, push, heavy)` | One hit on one foe. Returns whether it was critical |
| `HitAround(at, radius, damage, element, push, heavy)` | Hits everyone in a circle and says how many. No picture |
| `Burst(at, radius, damage, element, wait, strong)` | A burst of magic with picture and sound |
| `Pull(at, radius, seconds, damage, element)` | Pulls foes together, then bursts |
| `Lightning(foe, damage)` | Lightning from above |
| `Meteor(at, radius, damage, element)` | A meteor that lands after a moment |
| `Bolt(from, way, reach, damage, element, pierce, speed, quiet)` | A bolt of magic |
| `Freeze(foe, seconds)`, `Stun(foe, seconds)`, `Enchant(foe, element)` | What magic leaves on a foe |
| `HealHero(health)`, `GiveGold(gold)`, `GiveXp(xp)` | Gifts for the hero |
| `MarkPlace(by, at, seconds, radius, damage)` | A place that hurts the hero after the warning |
| `FoeShot(by, to, speed, radius, look)` | A shot of a foe that can be dodged |
| `Warn(foe, seconds, at, size)` | Begins the warning of a blow |
| `Approach(foe, pace)`, `Walk(foe, way, pace)`, `Jump(foe, to)` | Moves a foe |
| `Call(foeDef, at)` | Brings a foe into the fight |
| `DropAt(at, items, gold, heart)` | Gear, gold or a heart fly out of a place |
| `RollItem(least, luck)` | A random piece of gear that this hero can use |
| `Nearest(at, within, except)` | The nearest foe that stands, or `null` |
| `Say(at, words, color, size)`, `Play(sound, loud, pitch)`, `Show(effect, at, size)` | Words, sounds and effects |

`Kit` is the hero that is played, `hero` its state, `totals` all its values, `mode` the difficulty and `rng` the chance of this game.

## The hero

| Member of `HeroState` | What it does |
|---|---|
| `kit` | Id of the hero in the data. Empty for one who can use everything |
| `Fits(db, item)` | Whether this hero can use an item |
| `Wear(db, item)` | Puts an item from the bag on. Returns `false` when the hero cannot use it |
| `Gain(db, item)` | How much stronger the hero would be with it |
| `Note(name)`, `Note(name, value)` | A number of your own that is saved with the hero |

## Drops

| Member of `DropRoller` | What it does |
|---|---|
| `RollKill(...)` | What one fallen foe leaves. The game and the Action RPG Studio both use it |
| `RollItem(db, level, luck, rng, least, kit)` | One piece of gear. With a hero given, one that hero can use |
| `Make(db, gear, rarity, level, rng, unique)` | A certain piece |
| `Simulate(db, foe, level, kills, seed, elite, kit)` | Many kills at once |

## News

`GameEvents` tells the rest of your game what happens in the game that is played. Tests and the title never raise these events.

| Event | Arguments |
|---|---|
| `AreaEntered`, `HeroFell`, `LevelUp`, `ChestOpened` | `World` |
| `FoeDefeated`, `BossDefeated` | `World`, `Foe` |
| `ItemDropped`, `ItemTaken`, `ItemWorn` | `World`, `Item` |
| `HeroHit` | `World`, `float` damage |
| `SkillUsed` | `World`, `SkillDef` |
| `ShrineUsed` | `World`, `Blessing` |
| `GoldTaken` | `World`, `int` gold |

```csharp
using PixelActionRpg;
using UnityEngine;

public class BossCounter : MonoBehaviour
{
    void OnEnable() => GameEvents.BossDefeated += Count;
    void OnDisable() => GameEvents.BossDefeated -= Count;
    void Count(World w, Foe boss) => Debug.Log(boss.def.name + " fell at level " + w.hero.level);
}
```

## Playing without a player

`Bot` plays by itself through the same commands as a player. `Bot.Run(database, seed)` plays a whole land without pictures and gives back a report.
