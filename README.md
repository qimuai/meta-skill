# Meta-Skill

[English](#english) | [中文](#中文)

---

## 中文

一个用于系统化管理 Claude Code 技能生命周期的元技能。

## 简介

这个技能提供了 **五阶段生命周期框架 (SLF)** 来管理 Claude Code 技能：

1. **发现** - 在创建新技能之前先寻找现有技能
2. **评估** - 评估技能的质量、适配度和安全性
3. **创建** - 遵循经过验证的模式构建新技能
4. **部署** - 将技能集成到合适的上下文中
5. **优化** - 基于使用情况迭代和改进技能

## 安装

### 项目级（推荐团队使用）

```bash
# 将此仓库克隆到项目的 .claude/skills 目录
git clone https://github.com/qimuai/meta-skill.git .claude/skills/meta-skill
```

### 个人级

```bash
# 克隆到个人技能目录
git clone https://github.com/qimuai/meta-skill.git ~/.claude/skills/meta-skill
```

## 使用

这个技能是**模型调用的** - 当您询问以下内容时，Claude 会自动使用它：

- 查找或发现技能
- 评估技能质量或安全性
- 创建新技能
- 部署或管理技能
- 优化或改进技能

## 结构

```
meta-skill/
├── SKILL.md                    # 核心框架（快速参考）
└── references/
    ├── discovery.md            # 发现策略和渠道
    ├── evaluation.md           # 评估框架和安全检查清单
    ├── creation.md             # 创建工作流和设计原则
    ├── deployment.md           # 部署策略和配置
    └── optimization.md         # 优化策略和监控
```

## 框架概要

### 发现
- **原则**：先买后造（Buy before build）
- **渠道**：skills.sh、插件市场、GitHub、社区目录
- **目标**：找到 80%+ 功能匹配的现有技能

### 评估
- **质量**：描述、结构、组织、示例（目标：7+/10）
- **适配度**：功能重叠、上下文影响、模型兼容性
- **安全性**：来源验证、权限分析、代码审计（风险评分 0-10）

### 创建
- **工作流**：理解 → 规划 → 初始化 → 编辑 → 打包 → 迭代
- **原则**：简洁、适当的自由度、渐进式披露
- **工具**：使用 skill-creator 获取详细指导

### 部署
- **个人级**：`~/.claude/skills/` - 个人工作流
- **项目级**：`.claude/skills/` - 团队工作流，版本控制
- **企业级**：组织范围的标准
- **插件**：跨项目分发

### 优化
- **性能**：Token 效率（每次使用 <10k）、加载时间
- **质量**：触发准确率（>80%）、成功率（>90%）
- **可维护性**：版本跟踪、反馈循环、"Heal"模式

## 贡献

欢迎贡献！请随时提交问题或拉取请求。

## 许可证

MIT License - 详见 LICENSE 文件

## 作者

使用 [Claude Code](https://claude.com/claude-code) 创建

---

## English

A meta-skill for systematic Claude Code Skills lifecycle management.

## Overview

This skill provides a **five-stage lifecycle framework (SLF)** for managing Claude Code Skills:

1. **Discover** - Find existing skills before creating new ones
2. **Evaluate** - Assess quality, fit, and security of skills
3. **Create** - Build new skills following proven patterns
4. **Deploy** - Integrate skills into appropriate contexts
5. **Optimize** - Iterate and improve skills based on usage

## Installation

### Project-Level (Recommended for Teams)

```bash
# Clone this repository to your project's .claude/skills directory
git clone https://github.com/qimuai/meta-skill.git .claude/skills/meta-skill
```

### Personal

```bash
# Clone to your personal skills directory
git clone https://github.com/qimuai/meta-skill.git ~/.claude/skills/meta-skill
```

## Usage

This skill is **model-invoked** - Claude automatically uses it when you ask about:

- Finding or discovering skills
- Evaluating skill quality or security
- Creating new skills
- Deploying or managing skills
- Optimizing or improving skills

## Structure

```
meta-skill/
├── SKILL.md                    # Core framework (quick reference)
└── references/
    ├── discovery.md            # Discovery strategies and channels
    ├── evaluation.md           # Evaluation framework and security checklist
    ├── creation.md             # Creation workflow and design principles
    ├── deployment.md           # Deployment strategies and configuration
    └── optimization.md         # Optimization strategies and monitoring
```

## Framework Summary

### Discovery
- **Principle**: Buy before build
- **Channels**: skills.sh, plugin markets, GitHub, community directories
- **Goal**: Find existing skills with 80%+ feature match

### Evaluation
- **Quality**: Description, structure, organization, examples (target: 7+/10)
- **Fit**: Functional overlap, context impact, model compatibility
- **Security**: Source verification, permission analysis, code audit (risk score 0-10)

### Creation
- **Workflow**: Understand → Plan → Initialize → Edit → Package → Iterate
- **Principles**: Concise, appropriate freedom, progressive disclosure
- **Tool**: Use skill-creator for detailed guidance

### Deployment
- **Personal**: `~/.claude/skills/` - Individual workflows
- **Project**: `.claude/skills/` - Team workflows, version-controlled
- **Enterprise**: Organization-wide standards
- **Plugin**: Distribution across projects

### Optimization
- **Performance**: Token efficiency (<10k per use), load time
- **Quality**: Trigger accuracy (>80%), success rate (>90%)
- **Maintainability**: Version tracking, feedback loops, "Heal" pattern

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT License - See LICENSE file for details

## Author

Created with [Claude Code](https://claude.com/claude-code)
