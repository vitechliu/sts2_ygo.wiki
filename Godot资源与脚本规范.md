# Godot 资源与脚本规范

## 资源目录

所有 Mod 资源位于 `VYgo/` 目录：

```
VYgo/
├── images/          # 卡图 cards/{CardId}.png、立绘 monster/{CardId}.png、卡框 frame/ 等
├── scenes/          # 怪兽场景 monsters/{CardId}.tscn、召唤动画 summon/、VFX vfx/
├── shaders/         # GDShader
├── sounds/、banks/  # 音频与 FMOD bank
├── ui/              # UI 资源
├── localization/    # 本地化 JSON
└── db.json          # 核心卡数据
```

## 路径约定

- 资源路径统一用 **`res://VYgo/...`** 或 `res://Core/...`，**避免绝对路径进入资源文件**。
- `Entry.ResPath` 常量即 `res://VYgo`。

## uid 与导入文件

- `.cs.uid`、`.gdshader.uid`、`.import` 等文件**由 Godot 管理，不要手写 uid**。
- 首次修改 Godot 资源前，先用 Godot 打开项目一次，生成 `.godot/` 和导入文件。

## C# 脚本与 Godot 的集成

- `Scripts/Cards/.gdignore` 用于防止 Godot 扫描卡牌 C# 目录。
- 新增挂到场景上的 C# 脚本（Godot 节点脚本）时，确保 `Entry.Initialize()` 的 `EnsureGodotScriptsRegistered(assembly, Logger)` 能发现对应类型。
- VFX 节点多在 `Core/Effects/`，对应场景在 `VYgo/scenes/summon/`、`VYgo/scenes/vfx/` 或怪兽场景目录。

## 导出

- `export_presets.cfg` 中的**预设名必须和 `env.props` 的 `GodotPreset` 一致**。
- Godot 资源（场景、图片、shader、bank、本地化）改动后需要 `./publish.sh` 重新导出 pck，仅 `dotnet build` 不会更新资源。
