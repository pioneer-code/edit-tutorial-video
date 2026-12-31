# 知识科普与实操教学视频智能剪辑 Skill

`edit-tutorial-video` 是一套面向中文知识科普、财经讲解、软件实操和真人口播视频的剪辑工作流。它以实际口播为主线，规划真人画面、动态 PPT、录屏、写实场景、字幕、章节导航和互动片尾，并把隐私脱敏纳入制作与交付检查。

这是 **Agent Skill**，不是独立的视频剪辑软件。实际可产出的文件取决于运行环境中的视频理解、素材生成、剪辑和渲染工具，以及你提供的素材。缺少工具或素材时，Skill 要求明确说明已完成的部分和能力缺口。

## 能做什么

- 根据口播语义安排主画面，保持连续讲解和实操镜头的稳定性。
- 为概念、比较、流程和数据设计逐步出现的动态知识画面。
- 对齐真实录屏、口播、中文字幕、全局章节与局部操作步骤。
- 检查画面、音频和衍生文件中的个人与金融隐私，并规划遮挡和复检。
- 在工具支持时交付 MP4、SRT、分镜时间轴、隐私审核报告及可编辑素材。

详细规范见 [SKILL.md](SKILL.md)。视觉设计与节奏检查见 [references/visual-direction.md](references/visual-direction.md)，隐私和交付字段见 [references/privacy-and-delivery.md](references/privacy-and-delivery.md)。

## 安装

把本仓库放到 Codex 的 skills 目录，使目录结构如下：

```text
~/.codex/skills/edit-tutorial-video/
├── SKILL.md
├── agents/openai.yaml
├── assets/
└── references/
```

例如：

```bash
git clone https://github.com/pioneer-code/edit-tutorial-video.git ~/.codex/skills/edit-tutorial-video
```

重新打开会话后，调用 `$edit-tutorial-video`，并提供口播、脚本、录屏及可用的参考素材。首次使用可直接说：

> 使用 $edit-tutorial-video，把我的口播和录屏剪辑成中文 16:9 教学视频。请先检查素材和隐私，再按口播规划分镜并制作可交付的成果。

如果只需要分镜或局部试剪，请在请求中说明。没有真实录音时，Skill 只会规划语义段落，不会虚构精确时间戳。

## 仓库结构

| 路径 | 用途 |
| --- | --- |
| `SKILL.md` | 主工作流和质量要求 |
| `agents/openai.yaml` | Skill 的显示名称、描述和默认提示词 |
| `references/visual-direction.md` | 样例选择、版式与节奏复检 |
| `references/privacy-and-delivery.md` | 隐私清单、分镜字段和交付检查 |
| `assets/icon.svg` | Skill 图标 |
| `assets/outro-zh.mp4` | 4 秒、1920×1080、30 fps 的无声中文互动片尾 |

## 使用素材与隐私

请只使用自己拥有或获授权的素材。上传录屏前，建议先移除密钥、验证码、证件号、银行卡、钱包地址和二维码等高敏感信息。成片的遮挡不能消除原始上传文件的风险。AI 生成的写实镜头应标明示意，真实操作和数据需要对应的原始依据。

本仓库只包含 Skill、参考文档、图标和片尾素材，不包含示例项目的原始口播、录屏、个人数据或剪辑工程。

## 许可证

本项目采用 [MIT License](LICENSE)。
