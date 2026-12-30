# Controls and bag

## Controls

| | Keyboard and mouse | Gamepad |
|---|---|---|
| Move | WASD or arrows | Left stick |
| Strike | Left mouse or J | X |
| Dodge | Space | A |
| Three skills | Q, right mouse, R (or 1, 2, 3) | Y, B, RB |
| Choose skills | K | D-pad down |
| Potion | C or 4 | LB |
| Use stairs or the shop | E | RT |
| Put on the last find | F | D-pad up |
| Show all item names | Alt | LT |
| Bag | Tab or I | View |
| Pause | Esc | Menu |

Players can change the keys under **Settings ▸ Keys**. Volume, damage numbers, full screen and the language are there too.

## Bag, gear and trader

![The bag](assets/images/bag.png)

**Tab** opens the bag. The hero stands on the left with everything worn, the bag is in the middle, and a card on the right compares the chosen piece with the one that is worn. Green numbers show what gets better, red ones what gets worse. The box below the bag lists all powers of the gear.

| | Mouse | Keyboard | Gamepad |
|---|---|---|---|
| Put on, at the trader sell | Left button | Enter | A |
| The other one of the two | Right button | X | X |
| Keep, so that it is never sold | Middle button | V | Y |
| One kind of gear only | Press a small picture | | LB and RB |

- An arrow and a number on a piece tell how much power it adds. A green stone marks what is new.
- **Sort** puts the better pieces first. **Sell all weaker** sells everything below unique that is worse than what is worn and not kept. Unique pieces ask once more before they are sold.
- Press a worn piece to take it off. The weapon stays.
- When the bag is full, the weakest piece that is not kept turns into gold.
- The trader also makes worn pieces stronger, sells potions, and gives back the last things that were sold for the same gold.

## Saving

The game saves on the stairs, every 20 seconds and on quitting. The save is `save.json` in the persistent data folder, and the one before it is kept in case a file is damaged. Tests from the Studio use a folder of their own and never touch it.

## When the hero falls

The hero wakes at the start of the area with all gear and loses a fifth of the gold. After each fall in the same area foes hurt a little less and the hero strikes a little harder, so everyone gets through in the end. All of this can be changed on the page Rules, tab Fight.
