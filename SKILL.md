---
name: meta-skill
description: "Meta-skill for systematic Claude Code Skills lifecycle management. Use when users want to discover, evaluate, create, deploy, or optimize skills. This skill provides a five-stage framework: Discovery, Evaluation, Creation, Deployment, and Optimization."
---

# Meta-Skill

This meta-skill provides a systematic framework for managing Claude Code Skills throughout their entire lifecycle. It transforms skills from ad-hoc tools into a managed, governable asset class.

## Overview

Skills are modular capability packages that extend Claude with specialized knowledge, workflows, and tool integrations. This skill provides a **five-stage lifecycle framework** (SLF - Skills Lifecycle Framework) for effective skill management:

1. **Discover** - Find existing skills before creating new ones
   - For detailed guidance, see [discovery.md](references/discovery.md)

2. **Evaluate** - Assess quality, fit, and security of skills
   - For detailed guidance, see [evaluation.md](references/evaluation.md)

3. **Create** - Build new skills following proven patterns
   - For detailed guidance, see [creation.md](references/creation.md)

4. **Deploy** - Integrate skills into appropriate contexts
   - For detailed guidance, see [deployment.md](references/deployment.md)

5. **Optimize** - Iterate and improve skills based on usage
   - For detailed guidance, see [optimization.md](references/optimization.md)

---

## Stage 1: Discovery (Buy Before Build)

**Principle**: Avoid reinventing the wheel. The skill ecosystem is vast and growing.

For comprehensive discovery strategies, channels, and workflows, see [discovery.md](references/discovery.md).

### Quick Start

**Key Discovery Channels:**
- skills.sh: `npx skills search <query>`
- Plugin markets: `/plugin marketplace add anthropics/skills`
- GitHub: github.com/anthropics/skills (official)

**Decision Point**: If suitable skill exists (80%+ match), proceed to Evaluation. Otherwise, proceed to Creation.

**Principle**: Avoid reinventing the wheel. The skill ecosystem is vast and growing.

### Discovery Channels

1. **skills.sh** - The premier agent skills directory and leaderboard
   ```bash
   npx skills search <query>
   ```

2. **Plugin Marketplaces**
   ```bash
   /plugin marketplace add anthropics/skills
   /plugin menu
   ```

3. **GitHub Repositories**
   - github.com/anthropics/skills (Official)
   - github.com/travisvn/awesome-claude-skills (Curated list)
   - github.com/VoltAgent/awesome-agent-skills (300+ skills)

4. **Community Directories**
   - prompts.chat
   - mcpmarket.com
   - claude-plugins.dev (6000+ public skills)

### Discovery Strategy

Search across multiple dimensions:
- **Function-based**: "code review", "PDF processing", "frontend scaffolding"
- **Tool-based**: "github integration", "database query", "api testing"
- **Domain-based**: "legal contracts", "financial reports", "security audit"

### When to Use Discovery

Use discovery when:
- Starting any new type of task
- User mentions a specific domain or tool
- Considering building a new skill

**Decision Point**: If a suitable skill exists (80%+ feature match), proceed to Evaluation. Otherwise, proceed to Creation.

---

## Stage 2: Evaluation (The Three-Pillar Assessment)

Before using any skill, evaluate it across three dimensions.

For comprehensive evaluation frameworks, security checklists, and risk scoring, see [evaluation.md](references/evaluation.md).

### Quick Assessment

**Three Pillars:**
1. **Quality** - Description, structure, organization, examples (target: 7+/10)
2. **Fit** - Functional match 80%+, appropriate context impact, compatible model/tools
3. **Security** - Source verified, permissions checked, code audited, behavior tested

**Risk Scoring:**
- 0-3: Safe to use
- 4-6: Review with user
- 7-10: Reject or manual review

**Red Lines** - Immediate rejection for:
- Unexplained network requests
- Credential access attempts
- Prompt injection patterns
- Obfuscated code

---

## Stage 3: Creation (When No Suitable Skill Exists)

When evaluation confirms no suitable skill exists, create a new one.

For comprehensive creation workflow, design principles, and best practices, see [creation.md](references/creation.md).

### Quick Start

**Six-Step Process:**
1. **Understand** - Gather concrete usage examples
2. **Plan** - Identify scripts, references, assets needed
3. **Initialize** - Run `init_skill.py` to scaffold
4. **Edit** - Write SKILL.md and implement resources
5. **Package** - Run `package_skill.py` to create .skill file
6. **Iterate** - Test and refine based on usage

**Core Principles:**
- **Concise**: Only add what Claude doesn't know
- **Appropriate Freedom**: Match specificity to task fragility
- **Progressive Disclosure**: Essential in SKILL.md, details in references/

---

## Stage 4: Deployment (Context and Scope)

Choose the right scope for each skill based on use case.

For comprehensive deployment strategies, configuration options, and best practices, see [deployment.md](references/deployment.md).

### Quick Start

**Deployment Locations:**
- **Personal** (`~/.claude/skills/`): Individual workflows
- **Project** (`.claude/skills/`): Team workflows, version-controlled
- **Enterprise**: Organization-wide standards
- **Plugin**: Distribution across projects

**Priority**: Enterprise > Personal > Project > Plugin

**Configuration:**
- `allowed-tools`: Restrict tool access
- `model`: Require specific model
- `user-invocable`: Prevent auto-triggering for sensitive operations

---

## Stage 5: Optimization (Continuous Improvement)

Skills are living assets that should evolve based on usage patterns.

For comprehensive optimization strategies, monitoring, and the "Heal" pattern, see [optimization.md](references/optimization.md).

### Quick Start

**Three Dimensions:**
1. **Performance** - Token efficiency (<10k per use), load time
2. **Quality** - Trigger accuracy (>80%), success rate (>90%)
3. **Maintainability** - Version tracking, feedback loops

**Key Actions:**
- Split large SKILL.md files (>500 lines) into references/
- Optimize description for accurate triggering
- Monitor usage and iterate based on feedback
- Implement "Heal" pattern for critical skills

---

## Advanced Orchestration

### Multi-Skill Coordination

For complex tasks, use multiple skills in coordination:

1. **Sequential Chaining**: Output of one skill feeds into next
2. **Parallel Execution**: Multiple skills run independently, results merged
3. **Hierarchical**: Manager skill delegates to specialist skills
4. **Conditional**: Different skills triggered based on input characteristics

### Agent Teams Integration

Skills can be pre-loaded into sub-agents:

```yaml
# .claude/agents/reviewer/AGENT.md
name: code-reviewer
skills: pr-review, security-check, style-guide
```

This enables:
- Isolated contexts for specialized tasks
- Different tool permissions per agent
- Parallel processing with specialized capabilities

---

## Quick Reference: Skill Lifecycle Checklist

### Discovery
- [ ] Searched skills.sh, marketplaces, GitHub
- [ ] Evaluated functional fit (80%+ match)
- [ ] Documented alternatives considered

### Evaluation
- [ ] Quality assessment passed (4/4 criteria)
- [ ] Fit assessment documented
- [ ] Security audit completed (risk score <7)

### Creation
- [ ] Concrete use examples collected
- [ ] Resources planned (scripts, references, assets)
- [ ] SKILL.md follows design principles
- [ ] Packaged as .skill file

### Deployment
- [ ] Appropriate scope selected (personal/project/enterprise)
- [ ] Version control configured
- [ ] Access permissions configured
- [ ] Team notified of availability

### Optimization
- [ ] Token usage monitored
- [ ] Trigger accuracy verified
- [ ] Usage patterns analyzed
- [ ] Improvements documented and deployed

---

## Troubleshooting

### Skill Not Triggering

**Diagnosis**: Description quality issue

**Solution**:
- Rewrite description to answer: "What does it do?" and "When to use it?"
- Include specific trigger keywords users would say
- Example: "Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files, forms, or document extraction."

### Skill Over-Triggering

**Diagnosis**: Description too broad

**Solution**:
- Narrow scope with specific criteria
- Add exclusion conditions to description
- Example: "Review pull requests for Python code using type hints. NOT for other languages or simple style checks."

### Security Concerns

**Diagnosis**: Untrusted source or excessive permissions

**Solution**:
- Run `skill-audit` meta-skill if available
- Review all scripts/ manually
- Test in isolated environment first
- Request user approval for high-risk skills

### Performance Issues

**Diagnosis**: Excessive token consumption

**Solution**:
- Move detailed content to references/
- Convert verbose instructions to scripts
- Remove redundant explanations
- Apply progressive disclosure patterns

---

## References

- [discovery.md](references/discovery.md) - Comprehensive discovery strategies and channels
- [evaluation.md](references/evaluation.md) - Three-pillar assessment framework and security checklist
- [creation.md](references/creation.md) - Six-step creation workflow and design principles
- [deployment.md](references/deployment.md) - Deployment strategies and configuration options
- [optimization.md](references/optimization.md) - Performance, quality, and maintainability optimization

**Related Skills:**
- [skill-creator](skill-creator.md) - Detailed skill creation guidance
- Official documentation: code.claude.com/docs/en/skills
