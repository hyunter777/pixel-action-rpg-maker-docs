# FAQ and troubleshooting

## My change is not in the game

Stop the game and press Play again.

## I deleted something that was in use

Ctrl+Z, or press **Mend all** in the list of problems.

## Can I go back to the sample?

One entry: three dots, **Set back to the sample**. All of it: **Snapshots**, **Compare with the sample**.

## Characters are pink or missing

The project does not use the Universal Render Pipeline yet. Choose a URP asset in **Edit ▸ Project Settings ▸ Graphics**, and the same in **Quality**.

## Compile errors after import

Install the **Input System** and the **Universal Render Pipeline** from the Package Manager.

## My hero never finds a new item

Open the page **Gear** and read the line under **How often it drops**. It says which heroes can find it. Turn on the kind for the hero on the page **Hero**.

## An item in the bag is dark and cannot be put on

It belongs to another hero. This happens with saves from before you changed what a hero can use. Sell it.

## Can one hero use all weapons?

Yes. Turn on all switches of the hero on the page **Hero**.

## Does it work with the Built-in pipeline or HDRP?

No. It needs the Universal Render Pipeline.

## Where is the save?

In `save.json` in Unity's persistent data folder. **Play** in the Action RPG Studio uses a folder of its own and never touches it.
