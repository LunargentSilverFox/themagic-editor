# Your first spell · Training Mark

[Open the editor](https://lunargentsilverfox.github.io/themagic-editor/) · [简体中文](作者快速入门.md) · [Add-on API](addon-api.en.md) · [Home](../README.md)

Cast `WD` with a fire staff to give yourself the `example:marked` trait for 200 game ticks, about 10 seconds at normal speed. Training Mark uses only built-in components. Use the command below to inspect this internal trait.

## Start with the sample

1. Open the [Training Mark project](../examples/training-mark.themagic-project.json) on GitHub and select **Download raw file**. Save your current work, then open the downloaded JSON as a project. You can switch to English in the editor header.
2. Select the **Windup** entry node. Under the `start` hook, look for `themagic:trait`. Its target is the caster, the trait ID is `example:marked`, and the duration is `200` ticks.
3. Check the fire spellbook under rune bindings. `WD` should point to `example:training_mark`.

To build it yourself, create a blank spell named `example:training_mark`, add a Windup node and set it as the entry. Add the component and rune binding above. You can also save a built-in template under a new ID in your namespace.

## Export and test

| Minecraft | NeoForge version used | TheMagic |
|---|---|---|
| 1.21.1 | 21.1.268 | 0.1.0-beta.1 |
| 26.3 | 26.3.0.119 | 0.1.0-beta.1 |

1. Export a data pack for your Minecraft version. Review the fire spellbook override. **Minecraft selects one complete spellbook per ID according to pack priority.** If your world already has a customized fire spellbook, import that book first and add the binding there.
2. Install the matching TheMagic build. Put the exported ZIP in the test world's `datapacks/` folder. Run `/reload` and check `/datapack list` to confirm the pack is enabled.
3. Cast `WD` with a fire staff that supports at least two runes. With command permissions, run this before the trait expires.

```mcfunction
/themagic_dev spell trait @s example:marked
```

If the trait is missing, cast directly and check again. If that works, check staff quality, the rune binding and data pack priority.

```mcfunction
/themagic_dev spell cast @s example:training_mark
/themagic_dev spell trait @s example:marked
```

## Explore more templates

- **Graph links**. In a copy, connect a Flight node's hit hook to an Impact node. Look for `activate` under `flight.hit`. The loader checks even nodes that never run.
- **Light DAA**. Inspect `success_visual` in `themagic:cleanse`. The point effect plays only when a harmful effect is removed.
- **Dark AAA**. Inspect `oriented_box` on a zero-duration `impact` or `death` node targeting `entity` or `player`. Each half-size must be positive and at most 32 blocks.
- **Custom components**. Follow the [add-on API guide](addon-api.en.md) to import Spell Probe. You can inspect the form using the descriptor alone. Running the custom behavior in Minecraft requires a matching Java add-on.

Drafts are local to the browser and site. Save a project file before moving to another browser, device or site. Use the project JSON to keep editing and the exported ZIP to play in a world.
