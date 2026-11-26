# AllBuy-H3 Image Skill

面向 **MiniMax H3 Image** 的图像提示词 Skill。把创意、参考图或已有出图问题转成可直接复制的提示词，结合 MiniMax 官方写法与 AllBuy 实测经验。

| 任务 | 交付 |
| --- | --- |
| 文生图 | 把创意写成完整画面，明确构图、主体关系、材质和文字内容。 |
| 看图复刻 | 观察原图并反推文生图提示词，生成时只输入文字。 |
| 参考图编辑 | 按模型收到的图片顺序说明来源，明确要改、要保留或要借用的内容。 |
| 漫转真 | 把动漫或插画中的角色、物件和场景写成具体的摄影画面。 |
| 提示词优化 | 对照目标、原词和生成结果，定位偏差并给出完整修正版。 |

## 安装到 Codex

使用有仓库读取权限的 GitHub 账号下载源码，将包含 `SKILL.md` 的整个目录放入 Codex 技能目录，文件夹命名为 `allbuy-h3-image-skill`。已登录 GitHub CLI 的 Windows 用户可以在 PowerShell 运行：

```powershell
$skillHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $env:USERPROFILE '.codex' }
$skillPath = Join-Path $skillHome 'skills\allbuy-h3-image-skill'
gh repo clone 3ALLBUY14/allbuy-h3-image-skill "$skillPath"
```

安装后打开新的 Codex 对话，输入 `$allbuy-h3-image-skill` 调用。

## 安装到其他 Agent

### 放入技能目录

选一行，把克隆或解压得到的 `allbuy-h3-image-skill` 文件夹放进对应的技能目录。确认该文件夹下直接包含 `SKILL.md`、`references/` 和 `agents/`。个人目录对本机多个项目可用，项目目录从当前项目根目录算起。Windows 上的 `~` 对应 `%USERPROFILE%`。

| Agent | 个人技能目录 | 项目或工作区技能目录 | 官方说明 |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` | [Claude Code Skills](https://code.claude.com/docs/en/skills) |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` | [Cursor Skills](https://prod.cursor.com/help/customization/skills) |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` | [Gemini CLI Skills](https://geminicli.com/docs/cli/skills/) |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` | [OpenCode Skills](https://opencode.ai/docs/skills) |
| VS Code（GitHub Copilot） | `~/.copilot/skills/` | `.github/skills/` | [VS Code Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills) |
| TRAE 中国版 | `~/.trae-cn/skills/` | `.trae/skills/` | [TRAE 技能](https://docs.trae.cn/ide_skills) |
| OpenClaw | `~/.openclaw/skills/` | OpenClaw 工作区的 `skills/` | [OpenClaw Skills](https://docs.openclaw.ai/tools/skills) |
| Devin Local | `~/.config/devin/skills/` | `.devin/skills/`，也读取 `.windsurf/skills/` | [Devin Local Customizations](https://docs.devin.ai/desktop/devin-local/customizations) |

以 Windows 上的 Claude Code 个人安装为例，用有仓库读取权限的账号登录 GitHub CLI 后运行：

```powershell
$skillPath = Join-Path $env:USERPROFILE '.claude\skills\allbuy-h3-image-skill'
gh repo clone 3ALLBUY14/allbuy-h3-image-skill "$skillPath"
```

装到其他 Agent 时，换成表中对应的目录。Cursor、Gemini CLI 和 OpenCode 也可共用 `~/.agents/skills/allbuy-h3-image-skill/`。重新打开 Agent 会话后，可以用自然语言说「使用 allbuy-h3-image-skill，为我写一条 H3 Image 提示词」。Claude Code 也可直接输入 `/allbuy-h3-image-skill`，Gemini CLI 可用 `/skills list` 查看是否识别。

### 在界面导入 ZIP

在克隆后的仓库根目录运行下列命令，将入口和配套资料打包到 `allbuy-h3-image-skill.zip`：

```shell
git archive --format=zip --prefix=allbuy-h3-image-skill/ --output=allbuy-h3-image-skill.zip HEAD -- SKILL.md agents references
```

- **WorkBuddy**：打开技能面板，选择「添加技能 → 上传技能」，导入 ZIP 后在对话中按名称调用。[WorkBuddy 技能文档](https://www.tencentcloud.com/zh/document/product/1316/84503)
- **Claude 网页版**：打开「Customize → Skills → ＋ → Create skill → Upload a skill」，选择 ZIP 并启用。[Claude 技能文档](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## 使用示例

```text
使用 $allbuy-h3-image-skill 写一张 4:5 的茶饮海报。主体是透明玻璃杯和冰抹茶，左侧留白，杯身标签写「春日抹茶」。
```

```text
使用 $allbuy-h3-image-skill 写参考图编辑词。图 1 是原商品照，图 2 只提供背景配色。把背景改成图 2 的暖米色，保留图 1 的瓶身、标签、镜头角度和构图。
```

默认交付一条完整的英文图像提示词，保留指定的画面文字，按需另列画幅和输入图片顺序。将成品词用于你的 H3 Image 生成工作流。

## 随附资料

- [Skill 入口](SKILL.md)
- [文生图与复刻](references/text-to-image.md) · [参考图编辑](references/editing.md) · [漫转真](references/anime-to-photo.md)
- [缺陷诊断与优化](references/optimization.md) · [官方来源、实测依据与适用范围](references/sources.md)
