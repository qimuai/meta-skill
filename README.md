# Meta-Skill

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
