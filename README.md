# TheMagic Spell Editor

A browser-based spell editor for **TheMagic**, a Minecraft mod for NeoForge. Create a spell from scratch or start with one of 71 built-in templates, connect stages on a visual canvas, and export a data pack for your world.

**[Open the Spell Editor](https://lunargentsilverfox.github.io/themagic-editor/)** · [English Quick Start](docs/quick-start.en.md) · [中文快速入门](docs/作者快速入门.md)

**Editor version** `0.1.0-alpha.11` · **Interface** English / 简体中文

## Create your first spell

1. Create a **Blank Spell** with an ID such as `example:training_mark`, or save a copy of a built-in template to your project.
2. Add a **Windup** node and set it as the entry. In its `start` hook, add `themagic:trait`. Set **Target** to the caster, **Trait ID** to `example:marked`, and **Duration** to `200` ticks.
3. Open **Rune Bindings**, choose the fire element, and bind an unused code such as `WD`. A two-rune code requires a staff that supports at least two runes. If another data pack already customizes your fire spellbook, import it first so you can keep its bindings.
4. Export a **Data Pack** for your Minecraft version. Put the ZIP in your world's `datapacks/` folder, check `/datapack list enabled`, and run `/reload`. Cast the spell with a fire staff, or use `/themagic_dev spell cast @s example:training_mark` if you have command permissions.

To connect stages, select the source node, click a hook such as **Hit**, then click the target node. Use the validation panel to find missing parameters or broken references before exporting.

## Compatibility

| Minecraft | NeoForge | Tested TheMagic build |
|---|---|---|
| 1.21.1 | 21.1.268 | `0.1.0-alpha.9-place-break` |
| 26.3 | 26.3.0.119 | `0.1.0-alpha.9-place-break` |

The Alpha 11 editor runs in the browser. To cast exported spells, install the matching TheMagic mod in Minecraft. Drafts are saved locally in your browser. Use **Save Project** to back up your spells, bindings, and layouts or move them to another browser. You can switch between English and Simplified Chinese in the header. The language setting affects the editor interface, while the spell data keeps its original text and values.

## For add-on authors

Share a `.descriptor.json` alongside your add-on so players can import it under **Add-on Components**. The editor uses that description to show component settings, visual effects, and validation messages. Your add-on registers and runs those features in Minecraft. Players who want to see custom visual effects also need the corresponding client-side add-on. [Descriptor guide](docs/附属描述手册.md) · [Spell Probe example](examples/spell-probe.descriptor.json)

## 简体中文

这是 **TheMagic** 的网页法术编辑器。你可以从空白画布或 71 招内置模板开始，添加阶段和组件、连接钩子、绑定符文，再导出 Minecraft 数据包。右上角可切换语言，切换时保留项目和原始法术数据。

**第一招**　新建法术 → 添加前摇并设为入口 → 在入场钩子添加组件 → 绑定火系符文 → 选择 Minecraft 版本导出 ZIP。把 ZIP 放进存档的 `datapacks/`，确认启用后执行 `/reload`，即可用相应法杖出牌。浏览器会自动保存项目，也可以用「保存项目」下载备份。 [打开编辑器](https://lunargentsilverfox.github.io/themagic-editor/) · [中文快速入门](docs/作者快速入门.md)

附属作者可以随 Mod 分发描述 JSON。玩家导入后即可在编辑器里配置组件，实际施法仍由游戏里的附属执行。 [附属描述手册](docs/附属描述手册.md) · [描述样例](examples/spell-probe.descriptor.json)

[Third-party notices / 第三方许可](THIRD-PARTY-NOTICES.md)
