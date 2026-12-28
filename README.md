# Minsc Rage

A small Baldur's Gate 3 mod that gives Minsc a unique Rage ability that he can use even when he has not been reclassed into a Barbarian, similar to the older Baldur's Gate games. (I think. I haven't played them.)
This mod was made to translate a piece of his character backstory to gameplay.

## What it does

- Minsc can use **Rage** without taking any Barbarian levels.
- He has **3 Rage Charges**, which are restored after a Long Rest.
- If he takes a level in Barbarian, the mod's Rage steps aside and he uses the class's own Rage instead, so the two don't stack.

Nobody else is affected.

It has no other requirements, and doesn't need Script Extender.

##Conflicts with other mods

Another mod that edits Minsc's origin may conflict with this one.

## How it works

The mod was made in Larian's official Baldur's Gate 3 Toolkit. It has two parts:

- **A passive**, `MR_Minsc_Rage_Passive`, in [`Passive.txt`](Data/Public/MinscRage_38d80d4b-bd67-b7b9-64b4-e950a78de6f7/Stats/Generated/Data/Passive.txt). It unlocks Rage and grants the charges, but only while the character has no Barbarian levels:

  ```
  IF(not ClassLevelHigherOrEqualThan(1, 'Barbarian', context.Source)):UnlockSpell(Shout_Rage)
  IF(not ClassLevelHigherOrEqualThan(1, 'Barbarian', context.Source)):ActionResource(Rage,3,0)
  ```

- **A change to Minsc's origin**, in [`Origins.lsx`](Data/Public/MinscRage_38d80d4b-bd67-b7b9-64b4-e950a78de6f7/Origins/Origins.lsx), which adds that passive to him.

```
<attribute id="Passives" type="LSString" value="DeathSavingThrows;MR_Minsc_Rage_Passive"/>
```
## Licence

[MIT](LICENSE). This covers my work on the mod, not Baldur's Gate 3 itself.

---

This is an unofficial fan-made mod. Baldur's Gate 3 and its characters belong to their respective owners.
