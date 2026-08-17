# Web 卡牌管理后台

`Web/` 是一个 Node.js + Express + SQLite 的本地后台，用于卡牌数据查询和资源自动生成，是新增卡牌的主力工具。

## 启动

```bash
cd Web
npm install
npm start
```

默认运行在 http://localhost:3000，启动时自动打开浏览器。

**自动化测试 / 频繁重启时禁止自动打开浏览器：**

```bash
OPEN_BROWSER=false npm start   # 也支持 0 或 no
```

## 主要功能

- 查询 ygocdb 卡牌数据（名称翻译、效果文本等）
- 从外部目录查找卡图和立绘
- 裁剪/缩放卡图 → `VYgo/images/cards/{CardId}.png`
- 复制立绘 → `VYgo/images/monster/{CardId}.png`
- 基于模板 `VYgo/scenes/monsters/0_sample.tscn` 生成怪兽场景
- 生成怪兽随从脚本 → `Scripts/Monsters/YGO/`（**仅最小 `BaseMonster` 子类，复杂行为需手写**）
- 生成单张或批量本地化
- 导出单张或全部核心卡数据 → `VYgo/db.json`

## 数据库

| 文件 | 用途 | 是否提交 |
|---|---|---|
| `Web/cards.db` | 卡牌数据库 | ✅ 团队共享意图，应提交 |
| `Web/config.db` | 个人配置（外部资源路径、`locale_prefix` 等） | ❌ 不应提交 |

## 外部资源准备

后台需要从萌卡（MyCard）克隆的两个资源仓库中查找图片：

- 立绘：https://code.moenext.com/mycard/ygopro2-closeup
- 高清卡图：https://code.moenext.com/mycard/hd-arts

克隆后在后台设置页（http://localhost:3000）配置对应目录路径即可。

## 字段数据源（External/ygopro 子模块）

卡牌字段由 `External/ygopro` 子模块的 `cards.cdb` 和 `strings.conf` 提供：

```bash
# 首次克隆后初始化
git submodule update --init External/ygopro

# 需要更新上游数据时（显式操作，并审查 submodule 指针变化）
git submodule update --remote --merge External/ygopro
git add External/ygopro
```

- 上游数据**不会**由 Web 服务自动更新。
- 导出 `db.json` 时从上游数据库实时生成 `archetypes` 数组；子模块未初始化或卡片不存在时会警告并导出空数组。

## 其他

- 静态资源代理：`/VYgo` 映射项目根目录的 `VYgo/`，可直接在浏览器预览卡图等资源。
- 主要依赖：Express、SQLite、Sharp（图像处理）、Axios。
- 改动资源生成逻辑时，**同时检查 Web 后台和 C# 读取路径**两端是否一致。
