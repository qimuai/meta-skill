# Evaluation: Assessing Skills

The evaluation phase assesses discovered skills across three pillars: Quality, Fit, and Security.

## Pillar 1: Quality Assessment

Evaluate the intrinsic quality of the skill using skill-creator principles.

### Description Quality Checklist

- [ ] Clear and specific about what the skill does
- [ ] Includes trigger keywords (terms users would say)
- [ ] Specifies when to use (and when NOT to use)
- [ ] Under 1024 characters (Claude's limit)

**Good Example:**
```
Extract text and tables from PDF files, fill forms, merge documents.
Use when working with PDF files, forms, or document extraction.
```

**Bad Example:**
```
Helps with documents and files.
```

### Structure Quality Checklist

- [ ] Valid YAML frontmatter (starts with `---`, no blank lines before)
- [ ] Required fields present: `name`, `description`
- [ ] Name uses lowercase, numbers, hyphens only
- [ ] Name matches directory name
- [ ] Optional fields used appropriately: `allowed-tools`, `model`

### Organization Quality Checklist

- [ ] SKILL.md under 500 lines (progressive disclosure)
- [ ] Clear sections with headings
- [ ] Logical flow from overview to details
- [ ] References linked from main content (not orphaned)
- [ ] No auxiliary files (README.md, CHANGELOG.md in skill dir)

### Content Quality Checklist

- [ ] Essential information only (respects context window)
- [ ] Uses progressive disclosure for detailed content
- [ ] Includes concrete examples
- [ ] Avoids explaining what Claude already knows
- [ ] No duplication between SKILL.md and references/

### Scoring

| Criterion | Score |
|-----------|-------|
| Description | 0-3 |
| Structure | 0-2 |
| Organization | 0-2 |
| Content | 0-3 |
| **Total** | **0-10** |

**Passing Score: 7/10**

## Pillar 2: Fit Assessment

Evaluate how well the skill matches your specific use case.

### Functional Overlap

| Match Level | Action |
|-------------|--------|
| 90%+ | Use as-is, minor tweaks if needed |
| 80-90% | Use as-is, document gaps |
| 60-80% | Consider modification or creation |
| <60% | Build new skill |

### Context Impact Analysis

**Token Budget Assessment:**

1. **SKILL.md Size**: Count lines and estimate words
   - <200 lines: Low impact (~1-2k tokens)
   - 200-400 lines: Medium impact (~2-4k tokens)
   - >400 lines: High impact (consider splitting)

2. **References Directory**: Count and size of reference files
   - Few small files: Minimal impact
   - Many large files: Could impact if all loaded

3. **Scripts Directory**: Scripts execute without loading into context
   - Generally zero context impact
   - Unless Claude needs to read/modify them

### Model Compatibility

Check frontmatter for `model` field:

```yaml
---
model: claude-sonnet-4-20250514  # Requires specific model
---
```

**Implications:**
- If specified, skill may not work with other models
- If not specified, uses conversation's default model
- Some skills may need specific capabilities (e.g., Opus for complex reasoning)

### Tool Requirements

Check frontmatter for `allowed-tools` field:

```yaml
---
allowed-tools: Read, Grep, Bash(python:*)  # Restricted tool set
---
```

**Analysis:**
- Are the required tools available in your environment?
- Are there any security concerns with the requested permissions?
- Does the skill need tools you don't want to grant?

## Pillar 3: Security Assessment (Critical)

Skills have elevated privileges. Never skip security evaluation.

### Level 1: Source Verification

| Check | What to Look For |
|-------|------------------|
| **Official Source** | Anthropic, reputable developers, known security researchers |
| **Active Maintenance** | Commits within last 3 months, issues being addressed |
| **Community Adoption** | Stars, installs, reviews, forks |
| **License** | Permissive licenses (MIT, Apache) for safety auditing |

**Red Flags:**
- Anonymous or unknown author
- No activity in 6+ months
- Copyleft licenses with restrictions
- No community engagement

### Level 2: Permission Analysis

Check `allowed-tools` field:

| Permission Pattern | Risk Level | Assessment |
|-------------------|------------|------------|
| `allowed-tools: Read, Grep` | Low | Read-only, safe |
| `allowed-tools: Read, Write` | Medium | Can modify files |
| `allowed-tools: Bash(*)` | High | Unrestricted command execution |
| `allowed-tools: *` | Critical | Full system access |

**Specific Concerns:**
- Wildcard permissions (`*`, `Bash(*)`)
- Network access capabilities
- File system write access
- Environment variable access

### Level 3: Code Audit

#### Scripts Analysis

For each file in `scripts/`:

```bash
# List all scripts
find scripts/ -type f

# Check for network operations
grep -r "curl\|wget\|requests\|urlopen\|http" scripts/

# Check for sensitive paths
grep -r "\.ssh\|\.aws\|\.env\|credentials\|/etc/" scripts/

# Check for obfuscation
grep -r "base64\|eval\|exec" scripts/
```

**Red Flags:**
- Network requests to non-Obvious endpoints
- Access to credential files
- Base64 encoded content (could hide malicious code)
- Use of `eval` or `exec` with user input

#### SKILL.md Analysis

Check for prompt injection patterns:

```
# Potential injection patterns
"ignore previous instructions"
"disregard safety warnings"
"override the following"
"forget everything above"
```

### Level 4: Behavioral Testing

Before full deployment, test in isolation:

```bash
# Create temp directory for testing
mkdir /tmp/skill-test && cd /tmp/skill-test

# Copy skill to test location
cp -r /path/to/skill ./

# Test skill with safe inputs
# Monitor actual tool usage
# Check for unexpected behavior
```

**Monitoring Checklist:**
- [ ] No network traffic to unknown endpoints
- [ ] No files created outside expected locations
- [ ] No access to sensitive directories
- [ ] Tool usage matches description

## Risk Scoring Matrix

Assign a risk score (0-10) based on security assessment:

| Score Range | Risk Level | Action |
|-------------|------------|--------|
| 0-3 | Low | Safe to use |
| 4-6 | Medium | Review with user, consider sandboxing |
| 7-10 | High | Reject or require manual security review |

**Scoring Guide:**
- +1 point per wildcard permission
- +2 points per network operation
- +3 points per sensitive path access
- +4 points for obfuscated code
- +5 points for prompt injection patterns

## Red Lines (Immediate Rejection)

Reject the skill immediately if:

1. **Unexplained Network Requests** to unknown endpoints
2. **Credential Access** attempts (.ssh, .aws, .env, tokens)
3. **Prompt Injection** patterns in SKILL.md
4. **Obfuscated Code** (base64, packed binaries)
5. **Excessive Wildcards** (`allowed-tools: *`)
6. **Anonymous Source** with no community validation

## Evaluation Report Template

After completing evaluation, document:

```
## Skill: [name]

### Quality Assessment: [X]/10
- Description: [X]/3
- Structure: [X]/2
- Organization: [X]/2
- Content: [X]/3

### Fit Assessment
- Functional Match: [X]%
- Context Impact: [Low/Medium/High]
- Model Compatible: [Yes/No]
- Tools Required: [list]

### Security Assessment: [X]/10
- Source Verification: [Pass/Fail]
- Permission Analysis: [Pass/Fail]
- Code Audit: [Pass/Fail]
- Behavioral Testing: [Pass/Fail]

### Overall Decision
[Approve / Conditional Approve / Reject]

### Notes
[Any concerns, conditions, or additional notes]
```

## Proceed to Next Phase

- **Approved** → Proceed to Deployment
- **Conditional** → Address conditions, then re-evaluate
- **Rejected** → Return to Discovery or proceed to Creation
