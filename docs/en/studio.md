# The Action RPG Studio

![The Action RPG Studio](assets/images/studio.png)

Open **Tools ▸ Pixel Action RPG Maker ▸ Action RPG Studio**. Everything in the game is edited in this one window.

- The box at the top left shows which game you are editing. Drop another database there to edit that one.
- **No problems** turns red when something does not fit together. Press it to go to the first problem. A list at the bottom says what is wrong. **Mend** solves one problem, **Mend all** solves all of them. Undo takes it back.
- **Play** starts the game at once. Your real save is not touched.
- Every field has a tip. Hold the mouse over it.

## Good to know first

- **Ctrl+Z** takes back every change, also large ones.
- A snapshot of your game is kept every day you open the Studio. See [Project](#project).
- The page **Start** has five things to try.

## Lists

Gear, options, uniques, foes, elites, regions, looks, skills and weapons are lists.

| You want to | Do this |
|---|---|
| Find an entry in this list | Ctrl+F, or write into the search box |
| Find anything in the game | Ctrl+K |
| Show one kind only | The box below the search, such as a slot or a kind of foe |
| Make a new one | **+ Add** |
| Copy one | Ctrl+D |
| Delete | Del |
| Change the order | Alt+Up and Alt+Down |
| Change several at once | Select them with Ctrl or Shift. The page then changes all of them |
| Take an entry to another game | Ctrl+C, open the other database, Ctrl+V |
| Undo all edits of one entry | The menu with three dots, **Set back to the sample** |

An **id** is the hidden name that other entries use. When you change it, everything that uses it follows.

## The pages

### Items
- **Gear**: what can be found. Choose a picture and the two colors, and see the hero wear it. Weapons show their damage each second. **Try it now** starts the game with the item at the hero's feet.
- **Options**: the lines on magic gear, with how often each appears.
- **Uniques**: named gear with a power of its own.
- **Rarities**: chance, color, price and number of options for each rarity.

### World
- **Foes**: a moving picture with every motion in eight directions. Red shapes show where a blow lands. Below are the level at which the hero first meets it, how long it lasts, and how many of its hits the hero can take.
- **Elites**: the stronger foes that hide in packs.
- **Regions**: a field and a dungeon each. Roll the dice for another map, use the wheel to zoom, or press one of the small maps. You see foes, gold, experience and items for the whole area.
- **Looks**: ground, trees, things, lights and weather.

### Hero
- **Hero**: gear at the start, growth, and the heroes a player can choose from.
- **Skills**: what each skill hits, shown around the hero, with damage for one foe and for eight.
- **Weapons**: the blows of each kind of weapon. Press a blow in the time bar to edit it. The red line is the moment it lands.
- **Magic**: names, colors and rules of fire, ice, lightning and arcane, and what happens when two meet.
- **Rules**: difficulty, dodge, bag, potions, gold, trader, bosses, camera and all other numbers.

### Look and sound
- **Screens**: title, logo, colors and fonts, with a live picture of the title screen and of the game.
- **Your Art**: use a PNG of your own in place of any icon, prop, ground, screen part or effect. Yours and the sample are shown side by side, and **Set back to the sample** brings the old one back. Your files are kept in `Assets/My Action RPG Art`, so an update of the package never touches them. **+ Add a character** brings in a hero or foe of your own.
- **Words**: every word of the game, in as many languages as you like.
- **Sounds**: hear and change every sound and all music.

### All at once
- **Tables**: gear, options, uniques, rarities, foes, elites, skills, weapons and heroes as a table. Write into the cells, press the head of a column to sort. Select lines, choose a column, *times* 1.1 and **Change** gives all of them 10% more.
- **Export CSV** and **Import CSV** work with any spreadsheet program. Before an import changes anything, you see a list of all changes. Lines that are missing in the file are not deleted.
- **Balance**: a careful guess of how strong the hero is in each area, against what the foes ask for. Words below the chart name areas that are too hard or too easy. It counts plain blows, not skill or luck, so also play the area.
- **Drop Test**: defeats many foes in a moment and shows what they left.
- **Play Test**: starts in the area, at the level and with the gear you choose.

### Project
- **New Game**: name it, choose lands, foes, skills and heroes, or press **Start small**. It makes a database and a scene. The first game stays as it is.
- **Snapshots**: keep the state of now under a name. **Compare** lists every difference and can take back a single one. **Bring back** restores all of it and keeps the state from before. The files are in the folder `ActionRPGBackups` next to `Assets`.
- **Build**: name, version, icon, platform and scene, then **Build my game**. For another platform than your own, add its module in the Unity Hub first.
- **Extend**: add skills, powers, foes, boss moves and rules with a short script of your own.
