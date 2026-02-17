# Deployment: Integrating Skills

Choose the right deployment scope and configure skills for optimal use.

## Deployment Locations

### Overview Table

| Location | Path | Scope | Governance | Use When |
|----------|------|-------|------------|----------|
| **Personal** | `~/.claude/skills/` | Single user, all projects | User-controlled | Individual workflows, reusable across projects |
| **Project** | `.claude/skills/` | Anyone in this repository | Version-controlled | Team-specific workflows, project standards |
| **Enterprise** | Managed settings | Organization-wide | IT-governed | Company-wide standards, compliance requirements |
| **Plugin** | Plugin `skills/` | Anyone with plugin | Marketplace | Distribution across multiple projects/public sharing |

### Skill Priority

When duplicate skill names exist across locations:

```
Enterprise > Personal > Project > Plugin
```

Higher priority overrides lower. Use this to customize or override skills at different levels.

## Personal Skills

### Location

```bash
~/.claude/skills/skill-name/SKILL.md
```

### When to Use

- Personal workflows and preferences
- Skills you reuse across multiple projects
- Experimental skills in development
- Skills customized to your coding style

### Setup

```bash
# Create directory if needed
mkdir -p ~/.claude/skills

# Copy or create skill
cp -r my-skill ~/.claude/skills/
```

### Management

```bash
# List personal skills
ls ~/.claude/skills/

# Remove a skill
rm -rf ~/.claude/skills/skill-name

# Update a skill
# Edit SKILL.md directly, then restart Claude Code
```

### Version Control (Optional)

```bash
# Create a Git repo for personal skills
cd ~/.claude/skills
git init
git add .
git commit -m "Initial skill collection"

# Back up to GitHub
git remote add origin https://github.com/yourname/claude-skills.git
git push -u origin main
```

## Project Skills

### Location

```bash
/project-root/.claude/skills/skill-name/SKILL.md
```

### When to Use

- Team-specific workflows and standards
- Project-specific domain knowledge
- Skills that should travel with the codebase
- Ensuring team consistency

### Setup

```bash
# In project root
mkdir -p .claude/skills

# Copy skill to project
cp -r path/to/skill .claude/skills/

# Commit to version control
git add .claude/skills/
git commit -m "Add project skill: skill-name"
```

### Team Deployment

**1. Commit to Repository:**

```bash
git add .claude/skills/skill-name/
git commit -m "Add skill-name for team use"
git push
```

**2. Team Members Install:**

```bash
git pull
# Skill is now available, restart Claude Code
```

**3. Version Alignment:**

Ensure all team members use same skill version:

```bash
# Tag skill version
git tag -a skill-name-v1.0 -m "Skill name v1.0"

# Team members checkout specific version
git checkout skill-name-v1.0
```

### Project-Skill Best Practices

1. **Document in README:**

```markdown
## Project Skills

This project uses custom Claude Code Skills:

- `company-style`: Enforces company coding standards
- `api-schema`: Knowledge of our API structure

Skills are automatically loaded when using Claude Code in this project.
```

2. **Review Process:**

```bash
# Create pull request for skill changes
git checkout -b update-skill-name
# Make changes
git add .claude/skills/skill-name/
git commit -m "Update skill-name"
git push
# Create PR for team review
```

3. **Changelog in SKILL.md:**

```markdown
## Version History

- v1.2 (2025-01-15): Added support for new API endpoints
- v1.1 (2024-12-01): Fixed bug in data processing
- v1.0 (2024-11-01): Initial release
```

## Enterprise Skills

### Location

Determined by enterprise management settings. Typically:

```
/enterprise/claude/skills/  # Managed by IT
```

### When to Use

- Company-wide coding standards
- Compliance and security policies
- Shared domain knowledge across teams
- Centralized skill management

### Deployment Methods

**1. Managed Settings (Admin):**

Contact IT administrators to deploy skills organization-wide.

**2. Configuration File:**

```json
// Enterprise Claude config
{
  "skills": {
    "enterprisePath": "/shared/claude/skills",
    "mandatory": ["security-audit", "code-standards"]
  }
}
```

### Governance

1. **Approval Process:**
   - Security review before deployment
   - Compatibility testing across teams
   - Documentation requirements

2. **Version Management:**
   - Centralized version control
   - Rollback capability
   - Change notifications to users

3. **Access Control:**
   - Read-only for most users
   - Admin access for modifications
   - Audit trails for changes

## Plugin Skills

### Location

```bash
/plugin-directory/skills/skill-name/SKILL.md
```

### When to Use

- Distributing skills to wider audience
- Sharing across multiple unrelated projects
- Publishing to marketplace
- Commercial skill distribution

### Plugin Structure

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── skills/
│   ├── skill-one/
│   │   └── SKILL.md
│   └── skill-two/
│       └── SKILL.md
└── README.md                # User-facing docs
```

### plugin.json Configuration

```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Description of plugin",
  "skills": ["skill-one", "skill-two"]
}
```

### Publishing to Marketplace

```bash
# Add to marketplace
/plugin marketplace publish

# Users install
/plugin install my-plugin@marketplace
```

## Deployment Configuration

### Frontmatter Settings

Configure skill behavior in YAML frontmatter:

```yaml
---
name: skill-name
description: What it does and when to use it

# Restrict tools (optional)
allowed-tools: Read, Grep, Bash(python:*)

# Require specific model (optional)
model: claude-sonnet-4-20250514

# User-invocable only (optional)
user-invocable: true
---
```

### allowed-tools

Restrict what tools the skill can use:

**Examples:**

```yaml
# Read-only skill
allowed-tools: Read, Grep, Glob

# Python execution only
allowed-tools: Read, Write, Bash(python:*)

# Full access (not recommended)
allowed-tools: *
```

**When to Use:**
- Security-sensitive workflows
- Read-only operations
- Skills with specific tool requirements

### model Specification

Require specific model for optimal performance:

```yaml
# Requires Sonnet
model: claude-sonnet-4-20250514

# Requires Opus for complex reasoning
model: claude-opus-4-20250514
```

**When to Use:**
- Skill relies on specific model capabilities
- Performance optimization (cheaper vs premium models)
- Feature compatibility

### user-invocable

Prevent automatic triggering:

```yaml
user-invocable: true
```

**When to Use:**
- Skills with side effects (deployments, destructive operations)
- Explicit user preference required
- Costly operations

## Deployment Checklist

### Pre-Deployment

- [ ] Skill tested in target environment
- [ ] Security evaluation completed
- [ ] Documentation updated
- [ ] Version number assigned
- [ ] Changelog documented

### Personal Deployment

- [ ] Copied to `~/.claude/skills/`
- [ ] Restarted Claude Code
- [ ] Tested skill activation

### Project Deployment

- [ ] Added to `.claude/skills/`
- [ ] Committed to version control
- [ ] Team notified
- [ ] Project documentation updated
- [ ] Pull request reviewed (if applicable)

### Enterprise Deployment

- [ ] Security approval obtained
- [ ] Tested in staging environment
- [ ] Change management approved
- [ ] Deployment scheduled
- [ ] Users notified

### Plugin Deployment

- [ ] Plugin structure validated
- [ ] plugin.json configured
- [ ] README.md written
- [ ] Published to marketplace
- [ ] Installation tested

## Post-Deployment

### Verification

```bash
# Check skill is available
# In Claude Code, ask: "What skills are available?"

# Test skill triggers
# Ask Claude something that should trigger the skill

# Verify skill behavior
# Run through test scenarios
```

### Monitoring

Monitor skill usage:

- Trigger frequency (is it being used?)
- Trigger accuracy (correctly triggered?)
- Performance issues
- User feedback

### Updates

```bash
# Update skill
# Edit SKILL.md
# Restart Claude Code

# For project skills
git add .claude/skills/skill-name/
git commit -m "Update skill-name to v1.1"
git push
```

### Rollback

If issues occur:

```bash
# Personal: Remove skill
rm -rf ~/.claude/skills/problematic-skill

# Project: Revert commit
git revert <commit-hash>

# Enterprise: Contact IT admin
```

## Troubleshooting Deployment

### Skill Not Appearing

**Check:**
```bash
# Verify file location
ls -la ~/.claude/skills/skill-name/SKILL.md

# Verify YAML syntax
head -n 10 ~/.claude/skills/skill-name/SKILL.md
```

**Common Issues:**
- Wrong directory
- SKILL.md not exactly named (case-sensitive)
- Invalid YAML frontmatter
- Claude Code not restarted

### Skill Wrong Version

```bash
# Check which version is loaded
# In Claude Code: "Show me the skill-name skill"

# Clear plugin cache if plugin skill
rm -rf ~/.claude/plugins/cache
```

### Permission Issues

```bash
# Check file permissions
ls -la ~/.claude/skills/skill-name/

# Fix permissions
chmod -R 755 ~/.claude/skills/skill-name/
```

## Deployment Strategy

### Phase 1: Personal (Development)

1. Develop skill in personal directory
2. Test thoroughly
3. Iterate based on usage

### Phase 2: Project (Team)

1. Move successful skills to project
2. Team testing and feedback
3. Refine based on team input

### Phase 3: Enterprise (Standardization)

1. Identify high-value skills for organization
2. Security and compliance review
3. Enterprise deployment

### Phase 4: Plugin (Distribution)

1. Package for public consumption
2. Publish to marketplace
3. Community feedback and iteration
