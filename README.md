# AI-model-creater

面向电商、品牌摄影和时装视觉的 Codex Skill。用一段需求或几张参考图建立可复用的 AI 模特设定，并输出可直接复制到生图工具的提示词。默认按欧美市场方向设计，可以指定不同的外貌、年龄、体型和品牌风格。

## 安装到 Codex

使用有权访问本仓库的 GitHub 账号，将完整仓库克隆到 Codex 的个人 skills 目录。

**Windows PowerShell**

```powershell
$skillsDir = Join-Path $env:USERPROFILE '.agents/skills'
New-Item -ItemType Directory -Path $skillsDir -Force | Out-Null
git clone https://github.com/Yunwuxin-666/AI-model-creater.git (Join-Path $skillsDir 'AI-model-creater')
```

**macOS / Linux**

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/Yunwuxin-666/AI-model-creater.git "$HOME/.agents/skills/AI-model-creater"
```

安装后，在 Codex CLI 或 IDE 扩展中输入 `$`，选择 `AI-model-creater`。列表未显示时，重启 Codex 再查看。安装目录和调用方式见 [Codex Skills 官方文档](https://learn.chatgpt.com/docs/build-skills)。

## 第一次使用

```text
$AI-model-creater 为女装电商设计一位 25–30 岁的欧美成年模特。
品牌风格简洁，妆容自然，体型偏运动。请先给人物设定，再给四种标准图各自完整的中文生图提示词。
```

有参考图时，在请求里标明每张图的用途，例如图 1 定脸、图 2 定体型、图 3 定服装。需要出图时，可以在请求里指定可用的生图工具。

## 默认输出

| 标准图 | 用途 |
| --- | --- |
| 正面特写 | 确认五官、肤色、妆容和发型，作为定脸基准。 |
| 头部多视角 | 对照正面、45°、90° 侧面和背面的头部结构。 |
| 正面全身 | 确认从头到脚的身体比例、站姿及基准服装。 |
| 全身多视角 | 对照不同角度下的体型、服装和人物身份。 |

建议先确认正面特写和正面全身图，再生成多视角图。需要时装广告或品牌主视觉时，可以追加一条独立的时装主视觉提示词。

## 仓库内容

- [SKILL.md](SKILL.md) 包含工作流程、四类标准图规格与一致性验收方法。
- [随机灵感指南](references/random-seed-ideation.md) 用于初稿和换方案时探索尚未锁定的设计字段。
- [可复制的调用示例](examples/usage.md) 涵盖参考图复用、时装主视觉和局部修正。
