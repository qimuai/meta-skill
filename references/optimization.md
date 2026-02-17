# Optimization: Continuous Improvement

Skills are living assets that require ongoing optimization based on usage patterns and feedback.

## Optimization Dimensions

| Dimension | Focus | Metrics |
|-----------|-------|---------|
| **Performance** | Token efficiency, load time | Tokens per use, trigger rate |
| **Quality** | Accuracy, consistency | Success rate, error frequency |
| **Maintainability** | Updates, documentation | Changelog freshness, bug reports |

## Performance Optimization

### Token Efficiency

**Measure Current Usage:**

```bash
# Monitor token consumption during skill use
# Claude Code shows token usage per request
# Track: "How many tokens does this skill consume?"
```

**Optimization Strategies:**

1. **Split Large SKILL.md Files**

   When SKILL.md exceeds 500 lines:

   ```markdown
   ## Overview
   [Keep essential info here]

   ## Detailed Topics
   - For advanced patterns, see [patterns.md](references/patterns.md)
   - For API reference, see [api.md](references/api.md)
   - For examples, see [examples.md](references/examples.md)
   ```

2. **Move Repeated Code to Scripts**

   If same code appears frequently:

   ```markdown
   ❌ Before: Code example in SKILL.md (loaded every time)

   ✓ After: python scripts/process.py (executed, not loaded)
   ```

3. **Remove Redundant Content**

   Audit for duplication:
   - Same info in SKILL.md and references/
   - Explanations of things Claude knows
   - Multiple examples saying the same thing

4. **Use Progressive Disclosure**

   ```markdown
   ## Quick Start
   [80% of use cases - 10 lines]

   ## Advanced
   For complex scenarios, see [advanced.md](references/advanced.md)
   ```

**Target Metrics:**

| Component | Target |
|-----------|--------|
| SKILL.md | <500 lines, <5k words |
| Description | <1024 characters |
| Total per-use | <10k tokens including references |

### Loading Performance

**Optimize Description for Triggering:**

Good descriptions balance specificity with discoverability:

```
❌ Too vague: "Helps with code"

❌ Too narrow: "Reviews Python async functions using type hints for API endpoints"

✓ Just right: "Review code for quality, security, and best practices.
Use when user mentions: code review, pr review, check code, audit code."
```

**Reduce File Dependencies:**

```markdown
## Dependencies
This skill requires: pandas, numpy, scikit-learn

Install:
pip install pandas numpy scikit-learn
```

Don't create unnecessary reference files that are rarely used.

**Profile Reference Usage:**

Track which references are actually loaded:
- Frequently used: Keep in SKILL.md
- Rarely used: Move to references/
- Never used: Remove

## Quality Optimization

### Trigger Accuracy

**Problem: Skill Not Triggering**

**Diagnosis:** Description lacks trigger keywords

**Solution:**
1. Identify what users say when they want this skill
2. Add those phrases to description

```yaml
---
name: sql-generator
description: Generate SQL queries from natural language.
Use when user mentions: sql, query, database, select from, postgres, mysql.
---
```

**Problem: Skill Over-Triggering**

**Diagnosis:** Description too broad

**Solution:**
1. Narrow scope with specific criteria
2. Add exclusion conditions

```yaml
---
name: python-review
description: Review Python code for quality and best practices.
Use ONLY for Python code, not other languages.
Focus on: type hints, docstrings, PEP 8, error handling.
---
```

### Output Consistency

**Add Examples for Edge Cases:**

```markdown
## Examples

### Basic Usage
Input: "Select all users"
Output: "SELECT * FROM users;"

### Edge Cases
Input: "Users with null email"
Output: "SELECT * FROM users WHERE email IS NULL;"

Input: "Complex join"
Output: [detailed example with JOIN syntax]
```

**Include Templates:**

```markdown
## Output Template

All SQL queries should:
1. Use uppercase for keywords
2. Include table aliases for joins
3. Format with proper indentation
4. Include comments for complex logic
```

**Specify Error Handling:**

```markdown
## Error Handling

When SQL cannot be generated:
1. Clarify the ambiguous requirement
2. Ask for missing table/column names
3. Suggest alternative approaches
4. Never guess at schema details
```

### Edge Cases

**Document Known Limitations:**

```markdown
## Limitations

This skill does NOT handle:
- Window functions (use manual SQL)
- Stored procedures (requires DB-specific knowledge)
- Complex CTEs (may need manual refinement)
```

**Add Conditional Logic:**

```markdown
## Decision Tree

If user wants:
- Simple SELECT: Generate directly
- JOINs: Ask for table relationships
- Aggregations: Clarify grouping requirements
- Modifications: Confirm destructive operations
```

**Create Fallback Patterns:**

```markdown
## Fallback

If generation fails:
1. Ask user for schema details
2. Break into smaller queries
3. Suggest manual SQL with comments
4. Offer to learn from example queries
```

## Maintainability Optimization

### Version Management

**Maintain Changelog in SKILL.md:**

```markdown
## Version History

### v1.3 (2025-02-01)
- Added support for CTEs
- Improved JOIN handling
- Fixed bug in WHERE clause generation

### v1.2 (2025-01-15)
- Added edge case examples
- Improved error messages

### v1.1 (2024-12-01)
- Optimized description for better triggering
- Removed rarely-used reference files

### v1.0 (2024-11-01)
- Initial release
```

**Tag Versions in Git:**

```bash
# For project skills
git tag -a sql-generator-v1.3 -m "SQL Generator v1.3"
git push origin sql-generator-v1.3
```

**Communicate Breaking Changes:**

```markdown
## Version History

### v2.0 (2025-03-01) [BREAKING CHANGES]
- Removed deprecated `legacy-mode`
- Changed output format (see examples)
- Migration guide: see [migration.md](references/migration.md)

### v1.x ...
```

### Feedback Loops

**Create Issue Tracker:**

For project skills, use GitHub Issues:

```markdown
## Feedback

Report issues or request features at:
github.com/yourname/project/issues

Label with: `skill: sql-generator`
```

**Monitor Usage Patterns:**

Track:
- How often skill triggers (weekly/monthly)
- What triggers work well
- What triggers fail
- Common user requests

**Identify Unused Skills:**

```bash
# Audit personal skills
# Check which haven't been used in 3+ months

# Archive instead of delete
mkdir ~/.claude/skills/_archive
mv ~/.claude/skills/unused-skill ~/.claude/skills/_archive/
```

**User Feedback Collection:**

```markdown
## Feedback

This skill works best when:
- [x] You have specific feedback
- [ ] You want to suggest improvements
- [ ] You found a bug

Please share: [feedback link]
```

## The "Heal" Pattern (Reflex Skills)

For critical skills, implement self-healing capabilities.

### Concept

Skills that monitor their own execution and automatically improve based on failures.

### Implementation

```markdown
## Self-Improvement

This skill learns from failures:

### Monitoring
When this skill fails, it captures:
1. The error message
2. The input that caused failure
3. The context of the request

### Analysis
Patterns in failures are analyzed to identify:
- Missing edge cases
- Unclear instructions
- Incomplete examples

### Improvement
Based on analysis, SKILL.md is updated to:
- Add missing examples
- Clarify ambiguous instructions
- Add new edge case handling

### Version Tracking
All improvements are documented in version history.
```

### Example: PDF Processing Skill

```markdown
## Self-Improvement

### Known Failure Patterns

1. **Encrypted PDFs**
   - Problem: Script crashes on encrypted files
   - Fix: Added encryption check in script
   - Version: v1.2

2. **Scanned Documents**
   - Problem: Text extraction returns empty
   - Fix: Added OCR fallback with clear message
   - Version: v1.3

3. **Large Files**
   - Problem: Memory issues with >100MB PDFs
   - Fix: Added file size check and warning
   - Version: v1.4
```

### Automated Healing (Advanced)

For teams with critical skills:

```bash
# scripts/heal_skill.py

import json
import re
from pathlib import Path

def analyze_errors(error_log):
    """Find patterns in skill failures"""
    patterns = {}
    for error in error_log:
        # Extract error type
        # Count occurrences
        # Identify common causes
    return patterns

def suggest_fixes(patterns):
    """Suggest SKILL.md improvements"""
    fixes = []
    for pattern in patterns:
        # Generate specific fix
        fixes.append(generate_fix(pattern))
    return fixes

def apply_fixes(skill_path, fixes):
    """Apply fixes to SKILL.md"""
    skill_md = Path(skill_path) / "SKILL.md"
    content = skill_md.read_text()
    for fix in fixes:
        content = apply_fix(content, fix)
    skill_md.write_text(content)
```

## Optimization Workflow

### Continuous Cycle

```
┌─────────────────────────────────────────┐
│  1. Monitor Usage                        │
│     - Trigger frequency                  │
│     - Success rate                       │
│     - Token consumption                  │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  2. Identify Issues                      │
│     - Performance problems               │
│     - Quality issues                     │
│     - User feedback                      │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  3. Design Improvements                  │
│     - Split large files                  │
│     - Add missing examples               │
│     - Optimize description               │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  4. Implement Changes                    │
│     - Edit SKILL.md                      │
│     - Update scripts                     │
│     - Add version note                   │
└──────────────┬──────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────┐
│  5. Test & Validate                      │
│     - Run test scenarios                 │
│     - Verify improvements                │
│     - Document results                   │
└──────────────┬──────────────────────────┘
               │
               ▼
         (Back to Monitor)
```

### Optimization Checklist

#### Weekly
- [ ] Review skill usage statistics
- [ ] Check for user feedback
- [ ] Identify top 3 issues

#### Monthly
- [ ] Prioritize improvements
- [ ] Implement high-impact fixes
- [ ] Update version history

#### Quarterly
- [ ] Comprehensive skill audit
- [ ] Archive unused skills
- [ ] Major version updates if needed

## Optimization Metrics

### Track These Metrics

| Metric | How to Measure | Target |
|--------|---------------|--------|
| **Trigger Rate** | Times triggered / relevant requests | >80% |
| **Success Rate** | Successful executions / total triggers | >90% |
| **Token Efficiency** | Tokens per use | <10k |
| **User Satisfaction** | Positive feedback / total feedback | >80% |
| **Response Time** | Perceived latency | <5 seconds |

### Tools for Tracking

```bash
# Simple usage tracking
# In SKILL.md, add:

## Usage Tracking

Track effectiveness:
- Date: [when used]
- Trigger: [what triggered it]
- Success: [yes/no]
- Issues: [any problems]
```

## A/B Testing Skills

For critical skills, test improvements:

```markdown
## Testing

### v1.3 (Current)
- Description: [current text]
- Trigger rate: 75%

### v1.4 (Testing)
- Description: [improved text]
- Trigger rate: [measuring]

Compare after 50 uses each.
```

## When to Retire a Skill

### Retirement Criteria

Consider retiring when:
- Not used in 6+ months
- Superseded by better skill
- Underlying tool/service deprecated
- Maintenance burden exceeds value

### Retirement Process

1. **Deprecate First:**
   ```markdown
   ## Deprecated

   This skill is deprecated as of v2.0.
   Use [new-skill](new-skill) instead.
   Will be removed in future version.
   ```

2. **Archive:**
   ```bash
   mv ~/.claude/skills/deprecated-skill ~/.claude/skills/_archive/
   ```

3. **Document:**
   ```markdown
   ## Archived Skills

   - deprecated-skill: Removed 2025-03-01, use new-skill
   ```

## Summary: Optimization Mindset

Treat skills like production code:
- Monitor usage
- Gather feedback
- Iterate regularly
- Document changes
- Know when to retire

The best skills evolve with use.
