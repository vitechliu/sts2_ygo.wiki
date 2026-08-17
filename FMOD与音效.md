# FMOD 与音效

Mod 音效通过 FMOD Studio 工程制作，运行时以 bank 形式加载。

## 文件位置

| 内容 | 路径 |
|---|---|
| FMOD 工程与构建产物 | `FMOD/`（当前 `FMOD/Build/desktop/` 中有 `VYgo.bank`） |
| 运行时 bank | `VYgo/banks/VYgo.bank` |
| 运行时 GUID 映射 | `VYgo/banks/VYgo.guids.txt` |

## 注册

`Entry.Initialize()` 中通过 RitsuLib 延迟注册：

```csharp
FmodStudioDeferredBankRegistration.RegisterBank("res://VYgo/banks/VYgo.bank");
FmodStudioDeferredBankRegistration.RegisterStudioGuidMappings("res://VYgo/banks/VYgo.guids.txt");
```

## 播放

```csharp
SFXUtil.Play("event:/vygo/sfx/...");
SFXUtil.PlayAfter(...);   // 延迟播放
```

## 注意事项

- **改 FMOD 事件名时**，同步检查 C# 中的事件路径字符串和 `VYgo.guids.txt`。
- **改 FMOD bank 后**，确保 `VYgo/banks/` 下的 bank 和 guid 文件已同步更新（从 `FMOD/Build/` 复制）。
- bank 属于 Godot 资源，改动后走 `./publish.sh` 重新导出 pck。
