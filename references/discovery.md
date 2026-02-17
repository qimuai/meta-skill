# Discovery: Finding Existing Skills

The discovery phase is about "buying before building" - finding existing skills before creating new ones.

## Discovery Channels

### 1. skills.sh (Primary)

The premier agent skills directory and leaderboard.

```bash
npx skills search <query>
npx skills list
```

**Leaderboards:**
- All-time (most installed)
- Trending (recently popular)
- New (recently added)

### 2. Plugin Marketplaces

Official and community plugin marketplaces.

```bash
# Add official Anthropic skills
/plugin marketplace add anthropics/skills

# Browse available skills
/plugin menu

# Install a specific skill
/plugin install <skill-name>@marketplace
```

### 3. GitHub Repositories

**Official:**
- github.com/anthropics/skills - Official Anthropic skills repository

**Curated Lists:**
- github.com/travisvn/awesome-claude-skills - Community-curated list
- github.com/VoltAgent/awesome-agent-skills - 300+ skills, compatible with multiple AI CLI tools

### 4. Community Directories

- prompts.chat - Skill discovery and sharing
- mcpmarket.com - MCP tools and skills marketplace
- claude-plugins.dev - 6000+ public skills registry

## Search Strategies

### Function-Based Search

Search by what the skill does:

```
"code review" "PDF processing" "frontend scaffolding"
"database migration" "API testing" "documentation generation"
```

### Tool-Based Search

Search by tools or integrations:

```
"github integration" "postgres query" "docker deployment"
"aws lambda" "kubernetes" "rest api"
```

### Domain-Based Search

Search by domain or industry:

```
"legal contracts" "financial reports" "security audit"
"scientific papers" "healthcare data" "education"
```

## Discovery Workflow

1. **Identify the Problem**: Clearly define what you need the skill to do

2. **Generate Search Terms**: Create 3-5 different search queries using different strategies

3. **Search Multiple Channels**: Don't rely on a single source

4. **Document Findings**: Keep track of:
   - Skills found
   - Their source URLs
   - Brief description of capabilities
   - Installation/usage requirements

5. **Compare Options**: Evaluate which skills best match your requirements

## Decision Matrix

When evaluating discovered skills, consider:

| Factor | Weight | Questions |
|--------|--------|-----------|
| **Feature Match** | High | Does it do 80%+ of what you need? |
| **Activity** | Medium | When was it last updated? Are issues being addressed? |
| **Adoption** | Medium | How many stars/installs? Are there reviews? |
| **Documentation** | Medium | Is it well-documented? Are there examples? |
| **License** | Low | Is the license compatible with your use case? |

## When to Proceed to Evaluation

Move to the Evaluation phase when:
- You found 1-3 candidate skills worth investigating
- You can articulate how each skill meets (or doesn't meet) your needs
- You've documented the pros and cons of each option

## When to Proceed to Creation

Skip to Creation when:
- No existing skills match 50%+ of your requirements
- Existing skills are abandoned (no updates in 6+ months)
- Existing skills have critical issues (security, compatibility)
- Your use case is highly specialized or proprietary

## Pro Tips

1. **Search Broadly**: Use synonyms and related terms
2. **Check Dates**: Prioritize recently updated skills
3. **Read Issues**: GitHub issues often reveal real-world problems
4. **Look for Examples**: Skills with examples are easier to evaluate
5. **Consider Dependencies**: Does the skill require other tools/services?
