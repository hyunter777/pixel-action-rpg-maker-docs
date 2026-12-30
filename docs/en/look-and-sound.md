# Pictures, sounds and words

## Your own pictures

Open the page **Your Art**, choose the picture to change and press **Use a PNG of your own**. Your files are kept in `Assets/My Action RPG Art`, so an update of the package never touches them.

- **Icons** are about 40 x 40 pixels. Pure red with green shades takes the color of the blade, pure blue that of the cloth.
- **Trees, stones and other things**: 32 pixels are one step of the map.
- **Ground** has to be seamless.
- **The title screen** is made of six layers, `title_sky` to `title_ledge`. Change them one by one, or give a single picture on the page **Screens**.
- **Characters**: press **+ Add a character** and choose one picture with frames of the same size. Each row is one motion, the frames go from left to right. One direction is enough, it is mirrored for the other side. Four and eight directions also work. For a blow, say in which picture it lands: the ones before it are shown while the foe draws back, so the player sees it coming. Characters of about 40 pixels in height fit the sample, bosses are about twice as tall.

![The page Your Art](assets/images/art.png)

## Sounds

The page **Sounds** lists every sound of the game. Press the arrow to hear one. Drop a clip of your own on it to change it, take it out again to have the usual one back. **More** adds further clips, one of which is played by chance, and sets the pitch, the shortest time between two and whether it is heard at all. At the end are music for each area and boss and sounds of your own, which code can play by name.

## Words and languages

The page **Words** lists everything the player reads.

- **Other words:** add the language English and type what should stand in place of a word.
- **Another language:** add it by the name it gives itself, for example Deutsch. If it needs letters that the usual fonts do not have, choose a font for it. With two or more languages the player can choose one in the settings, and the game remembers it.
- **Translators:** **Export table** writes a file that any spreadsheet opens, with one column for each language. **Import table** reads it back. A new column becomes a new language, an empty cell changes nothing.
- `{0}` in a line is where the game puts a number or a name. The translation needs it as well. The Studio marks a line that has lost it.
- For languages that put words in another order, translate `{0} {1}`, for example as `{1} {0}`. It joins a word like Mighty with the name of the gear.

**Only missing** shows what is left to translate. Words of your own screens appear in the list when the game has shown them once in the editor, if they go through `database.Word("...")`.
