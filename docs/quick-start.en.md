# TheMagic Spell Editor · Alpha 11

Choose **English** in the editor header. The editor remembers your language setting in this browser. Spell IDs, rune bindings, and names and descriptions saved to the game keep their original values.

| Minecraft | NeoForge | Tested TheMagic build |
|---|---|---|
| 1.21.1 | 21.1.268 | `0.1.0-alpha.9-place-break` for 1.21.1 |
| 26.3 | 26.3.0.119 | `0.1.0-alpha.9-place-break` for 26.3 |

## Create a spell and cast it with a staff

1. Create a blank spell with the ID `example:training_mark` and the display name `Training Mark`. You can also open a built-in template and save a copy to your project.
2. Add a **Windup** node and set it as the entry node. In its `start` hook, add `themagic:trait`. Set the target to the caster, the trait ID to `example:marked`, and the duration to `200` ticks.
3. In rune bindings, choose the fire element. Enter `WD` and verify that it points to `example:training_mark`. To preserve a fire spellbook customized by another data pack, import that spellbook before adding the binding. Minecraft selects the entire spellbook for a resource ID according to data pack priority.
4. Export a data pack for your Minecraft version, review the checks, and confirm the fire spellbook override. Place the ZIP in your world's `datapacks/` directory. Check `/datapack list` to make sure it is enabled, then run `/reload`.
5. With a fire staff that supports at least two runes, enter `WD` and cast. If you have command permissions, run `/themagic_dev spell trait @s example:marked` before the trait expires to confirm the result. Use `/themagic_dev spell cast @s example:training_mark` to test the spell directly.

## Edit the spell graph

The entry node starts the spell, and components in a hook run in list order. To connect a flight node to a hit resolution node, select the flight node, click its **Hit** hook, and click the target node. Click the empty canvas or press Esc to cancel. A node with no incoming connection can still run as an entry point or when called by another spell or a Java component. The game validates all nodes and both branches of each condition, even when they do not run.

The browser saves project spells and layouts locally. Download a project file when moving work to a different browser or site address. To use add-on components, import the author's JSON descriptor in the editor and install the matching game add-on in Minecraft. Client-side visual effects also require the add-on on the client.

[Spell Probe descriptor sample](../examples/spell-probe.descriptor.json)
