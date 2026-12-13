# Add-on API · Describe a component for the editor

[Open the editor](https://lunargentsilverfox.github.io/themagic-editor/) · [中文完整参考](附属描述手册.md) · [Quick start](quick-start.en.md) · [Home](../README.md)

TheMagic `0.1.0-beta.1` uses catalog `themagic:beta1` and descriptor schema `1`. A descriptor supplies forms and validation rules. A Java add-on supplies the actual component or visual effect in Minecraft. Distribute the descriptor alongside your add-on so authors can edit its parameters.

## Try the sample

1. Download the [Spell Probe descriptor](../examples/spell-probe.descriptor.json) using **Download raw file** on GitHub. Import it in the editor's add-on component panel and enable it. The sample retains its original `themagic:05.9-place-break` declaration, which Beta 1 accepts.
2. Create `example:probe_demo`. Add an Impact node and set it as the entry. In `impact.start`, add `themagic_spell_probe:mark`, set `trait` to `probe` and select `caster` for `target`. The default `primary` requires an existing primary target.
3. In the same hook, add `themagic:visual`, select `themagic_spell_probe:sparks` in `point` mode and set `count` to `8`. Review the add-on dependency in the export preview.

`mark` supports `impact.start`, `flight.start` and `death.start`. It requires `trait` and applies the mark for 600 ticks. Optional `activate` takes a local node ID to trigger on success. `sparks` accepts integers from 1 through 16 and defaults to 8. Use `8` rather than a decimal string such as `8.0`.

The sample includes the descriptor only. In-game execution requires a compatible server add-on and the visual effect also needs the client add-on. For a project using built-in components only, try [Training Mark](../examples/training-mark.themagic-project.json).

## Define your own component

Copy the [minimal JSON example](附属描述手册.md#最小描述) into `example.descriptor.json`. It describes a separate, hypothetical `example:mark` component for the `start` hook of an Impact node. It accepts an integer `duration_ticks` between 1 and 1200 with a default of 100. You can change the text labels without changing field IDs.

| Field | Contract |
|---|---|
| `catalog_id`, `namespace` | Give the descriptor a unique ID. Use your own namespace for component, visual and shared type IDs. |
| `supported_targets`, `engine_artifacts` | List compatible Minecraft versions and editor catalogs. Use `themagic:beta1` for this release. Limit each descriptor to 256 KiB and enable at most 16 at once. |
| `placement` | Map each supported stage to its allowed hooks. |
| `params` | Define the component's fields. Use `required` for mandatory input. `default` documents the runtime fallback. Opening a form leaves omitted values unset. |
| `type` | Use `boolean`, `integer`, `number`, `string`, `enum`, `resource_id`, `node_ref`, `array`, `object`, `one_of`, `ref` or `component_list`. |
| Bounds and choices | `min` and `max` include endpoints. `exclusive_min` and `exclusive_max` exclude them. Each `enum.values` entry has a `value` and `label`. |
| `ref`, `pattern` | Reference local or built-in shared types. References must expand finitely. Patterns support anchored literals and bounded ASCII classes such as `^[a-z0-9_.-]{1,32}$`. |
| `rules` | Each rule has an optional `when`, an `assert` and a `message`. Use `present`, `eq`, `in`, `and`, `or` or `not`. Paths are relative to the current object, `params` or `args`. Stage and hook are available as `$stage` and `$hook`. |
| `visuals` | Provide `label`, `description`, `modes` and `args`. Use `point` or `follow` modes with flat scalar arguments. |

## Register and test in Minecraft

Register a server component using `SpellComponents.register(SpellStage, id, compiler)` in `FMLCommonSetupEvent.enqueueWork`. The `ComponentCompiler` reads parameters and returns the component to run when casting. Register visual effects on the physical client with `VisualEffects.registry().register(id, factory)`.

`ComponentContext.targetId()` identifies the original primary target. To respect shield filtering for the current hook, use `effectPrimary()` for a single target or `effectTargets()` for the target list. A custom component can refer to a local node by name at runtime. The graph draws links only for known static activation components.

Check valid input, missing parameters, out-of-range values and unsupported hooks. Install matching add-ons, export the ZIP for your Minecraft version, put it in a test world's `datapacks/` folder and run `/reload`. Include the descriptor when sharing an editable project.
