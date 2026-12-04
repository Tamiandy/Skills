# Chatbox Skills Collection

> AI 漫剧制作技能包集合，用于 Chatbox AI Agent

## 📦 技能列表

### ai-drama-producer v3.0.0

AI 漫剧项目制片与流程管理技能包。

**功能**
- 监管模式：项目文件树管理、环节状态追踪、工作流提示词生成、分析报告
- 顾问模式：市场趋势分析、平台政策解读、美术风格优化建议
- 多模型支持：Seedance / Wan / MiniMaxH3 三类主力视频生成模型特化

**版本追踪**
- 版本：3.0.0
- 更新日期：2026-12-04
- 来源追踪：[source.json](./ai-drama-producer/source.json)
- 变更记录：[CHANGELOG.md](./ai-drama-producer/CHANGELOG.md)

**快速开始**

```bash
# 克隆仓库
git clone https://github.com/Tamiandy/Skills.git

# Chatbox 技能安装（方法一：手动）
cp -r Skills/ai-drama-producer ~/Library/Application\ Support/xyz.chatboxapp.app/skills/
# Windows: xcopy /E /I Skills\ai-drama-producer %APPDATA%\xyz.chatboxapp.app\skills\ai-drama-producer\

# Chatbox 技能安装（方法二：技能管理界面）
# 1. 打开 Chatbox → Skills 管理
# 2. 点击「添加技能」→ 选择本地路径
# 3. 指向：Skills/ai-drama-producer
```

**详细文档**
- [技能说明](./ai-drama-producer/SKILL.md)
- [环节检查清单](./ai-drama-producer/references/01_环节检查清单与评分标准.md)
- [模型特化_Seedance](./ai-drama-producer/references/11_模型特化_Seedance.md)
- [模型特化_Wan](./ai-drama-producer/references/12_模型特化_Wan.md)
- [模型特化_MiniMaxH3](./ai-drama-producer/references/13_模型特化_MiniMaxH3.md)

---

## 🛠️ 依赖

- [forest-laoli-h3 v2.1.1](https://github.com/lixiaoxiao9888-create/forest-laoli-h3) - MiniMaxH3 核心约束提取来源

---

## 📄 许可

本仓库技能包仅供个人学习与非商业使用。

---

## 📮 联系

- GitHub: [@Tamiandy](https://github.com/Tamiandy)
- 邮箱: 2030873943@qq.com
