# Minsc Rage

A small Baldur's Gate 3 mod that lets Minsc Rage, even though he isn't a Barbarian.

## Why I made it

Because it fits Minsc's character. He is a berserker at heart: a warrior of Rashemen's Berserker Lodge who charges into battle shouting about the backsides of evil. In the original Baldur's Gate games he was a Ranger who could still fly into a berserk rage. In Baldur's Gate 3 he joins you as a Ranger with no Rage at all, so this mod gives it back to him.

## What it does

- Minsc can use **Rage** without taking any Barbarian levels.
- He has **3 Rage Charges**, which are restored after a Long Rest.
- If he takes a level in Barbarian, the mod's Rage steps aside and he uses the class's own Rage instead, so the two don't stack.

Nobody else is affected.

## Installing

1. Download the `.pak` file from the [`dist`](dist) folder.
2. Import it with a mod manager, such as [BG3 Mod Manager](https://github.com/LaughingLeader/BG3ModManager), and enable it.

It has no other requirements, and doesn't need Script Extender.

## How it works

The mod was made in Larian's official Baldur's Gate 3 Toolkit. It has two parts:

- **A passive**, `MR_Minsc_Rage_Passive`, in [`Passive.txt`](Data/Public/MinscRage_38d80d4b-bd67-b7b9-64b4-e950a78de6f7/Stats/Generated/Data/Passive.txt). It unlocks Rage and grants the charges, but only while the character has no Barbarian levels:

  ```
  IF(not ClassLevelHigherOrEqualThan(1, 'Barbarian', context.Source)):UnlockSpell(Shout_Rage)
  IF(not ClassLevelHigherOrEqualThan(1, 'Barbarian', context.Source)):ActionResource(Rage,3,0)
  ```

- **A change to Minsc's origin**, in [`Origins.lsx`](Data/Public/MinscRage_38d80d4b-bd67-b7b9-64b4-e950a78de6f7/Origins/Origins.lsx), which adds that passive to him. Another mod that edits Minsc's origin may conflict with this one.

To open it in the Toolkit, copy the contents of [`Data`](Data) into the game's own `Data` folder.

## Licence

[MIT](LICENSE). This covers my work on the mod, not Baldur's Gate 3 itself.

---

This is an unofficial fan-made mod. Baldur's Gate 3 and its characters belong to their respective owners.
