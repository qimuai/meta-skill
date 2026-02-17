# Creation: Building New Skills

When no suitable existing skill is found, create a new one following proven methodologies.

## Prerequisites

Before creating a skill:
- [ ] Completed Discovery phase with no viable alternatives
- [ ] Documented why existing skills don't meet requirements
- [ ] Identified concrete use cases and examples
- [ ] Understood the skill-creation framework

## Creation Workflow (6 Steps)

### Step 1: Understand - Gather Concrete Examples

**Goal**: Clearly understand how the skill will be used in practice.

**Questions to Ask:**

1. **Functionality**
   - What specific tasks should this skill handle?
   - What are the inputs and expected outputs?
   - Are there variations or edge cases to consider?

2. **Usage Scenarios**
   - Can you give 2-3 concrete examples of how this skill would be used?
   - What would a user say to trigger this skill?
   - What should happen when the skill runs?

3. **Trigger Conditions**
   - What keywords or phrases should trigger this skill?
   - Are there situations where this skill should NOT be used?
   - How does this skill differ from similar skills?

**Example Gathering Pattern:**

```
User: "I need a skill for reviewing pull requests"

You: "Great! Let me understand the requirements:
- What should the review focus on? (code quality, security, style?)
- What output format do you need? (comments, report, score?)
- Are there specific rules or standards to apply?
- Can you give me an example PR and what the review should look like?"
```

**Output**: A list of 3-5 concrete usage examples with expected inputs/outputs.

### Step 2: Plan - Design Skill Structure

**Goal**: Identify what resources (scripts, references, assets) the skill needs.

**Analysis Framework:**

For each usage example from Step 1:

1. **Execution Analysis**: How would Claude do this from scratch?
2. **Repetition Check**: Would the same code/pattern be written repeatedly?
3. **Resource Needs**: What would make this more efficient?

**Resource Decision Matrix:**

| Pattern | Resource Type | When to Use |
|---------|--------------|-------------|
| Repeated code generation | `scripts/` | Same code written 3+ times |
| Complex calculations | `scripts/` | Deterministic, error-prone logic |
| External API calls | `scripts/` | Requires specific libraries/protocols |
| Domain documentation | `references/` | Detailed info Claude needs to reference |
| API specs / schemas | `references/` | Large structured data |
| Output templates | `assets/` | Files that appear in final output |
| Brand resources | `assets/` | Logos, fonts, styles |

**Example Planning:**

```
Usage: "Rotate PDF 90 degrees clockwise"

Analysis:
- Requires pypdf library
- Same rotation code every time
- 4 rotation options (90, 180, 270, 360)

Resources Needed:
- scripts/rotate_pdf.py - Handle rotation logic
- references/pdf-libraries.md - API reference for pypdf
```

**Output**: A planned directory structure with list of files to create.

### Step 3: Initialize - Scaffold the Skill

**Goal**: Create the skill directory structure with proper templates.

**Using init_skill.py (Recommended)**:

```bash
python /path/to/anthropic-skills/skill-creator/scripts/init_skill.py <skill-name> --path <output-dir>
```

**What it creates:**
```
skill-name/
├── SKILL.md (with frontmatter template)
├── scripts/
│   └── example.py
├── references/
│   └── example.md
└── assets/
    └── example.txt
```

**Manual Creation (if script unavailable):**

```bash
mkdir -p skill-name/{scripts,references,assets}
touch skill-name/SKILL.md
```

**Output**: Skill directory with SKILL.md template and placeholder resource directories.

### Step 4: Edit - Implement the Skill

**Goal**: Write SKILL.md and create all planned resources.

#### 4.1 Implement Scripts First

**Why first**: Scripts are tested code that SKILL.md will reference.

**Script Best Practices:**
- Use clear function names
- Include docstrings
- Handle errors gracefully
- Accept command-line arguments
- Print results to stdout (for Claude to capture)

**Example Script Structure:**

```python
#!/usr/bin/env python3
"""
Process PDF files according to specified operations.

Usage:
    python process_pdf.py <input_file> <operation> [args]
"""

import sys
import pypdf

def rotate_pdf(input_path, degrees):
    """Rotate PDF by specified degrees."""
    # Implementation
    pass

def merge_pdfs(input_paths, output_path):
    """Merge multiple PDFs into one."""
    # Implementation
    pass

if __name__ == "__main__":
    # Parse arguments and execute
    pass
```

**Test Each Script:**
```bash
python scripts/your_script.py test_input
```

#### 4.2 Create Reference Files

**Reference File Guidelines:**
- Focused on single domain/topic
- Include table of contents if >100 lines
- Link from SKILL.md (Claude won't find them otherwise)
- Don't duplicate SKILL.md content

**Example Reference Structure:**

```markdown
# API Reference

## Table of Contents
- Authentication
- Endpoints
- Data Models
- Error Handling

## Authentication
[Detailed auth info...]

## Endpoints
[Detailed endpoint info...]
```

#### 4.3 Create Asset Files (if needed)

**Asset Guidelines:**
- Files used in output, not loaded into context
- Templates, boilerplate, brand resources
- Can be binary (images, fonts, compiled files)

**Example Assets:**
```
assets/
├── logo.png
├── template.html
└── fonts/
    └── brand-font.ttf
```

#### 4.4 Write SKILL.md

**Frontmatter:**

```yaml
---
name: your-skill-name
description: Clear description with capabilities AND trigger keywords. Use when [specific scenarios].
---
```

**Body Structure:**

```markdown
# Skill Name

## Quick Start
[Brief intro with 2-3 line example]

## Instructions
[Step-by-step guidance]

## Resources
- For [topic], see [reference.md](reference.md)
- For [other topic], see [other.md](other.md)

## Examples
[Concrete usage examples]
```

**Writing Guidelines:**
- Use imperative/infinitive form ("Create X", not "Creates X")
- Keep under 500 lines
- Link to all reference files
- Include concrete examples
- Remove generated placeholders

**Output**: Complete skill with tested scripts, references, assets, and SKILL.md.

### Step 5: Package - Create Distributable

**Goal**: Package skill into .skill file for distribution.

**Using package_skill.py:**

```bash
python /path/to/anthropic-skills/skill-creator/scripts/package_skill.py /path/to/skill-folder
```

**With custom output directory:**

```bash
python scripts/package_skill.py /path/to/skill-folder ./dist
```

**What it does:**
1. Validates skill (YAML, structure, description quality)
2. Creates .skill file (ZIP with renamed extension)
3. Reports validation errors if any

**Output**: `skill-name.skill` file ready for distribution.

### Step 6: Iterate - Refine Based on Usage

**Goal**: Improve skill based on real-world testing.

**Iteration Workflow:**

1. **Deploy** skill to test environment
2. **Use** on real tasks (3-5 different scenarios)
3. **Observe** where Claude struggles or deviates
4. **Identify** specific improvements needed
5. **Implement** changes to SKILL.md or resources
6. **Test** again with similar scenarios

**Common Improvements:**

| Issue | Fix |
|-------|-----|
| Skill doesn't trigger | Improve description with trigger keywords |
| Wrong output format | Add template or example in SKILL.md |
| Misses edge cases | Add conditional logic or examples |
| Too verbose | Move details to references/ |
| Inconsistent behavior | Convert to script for determinism |

**Heal Pattern (Self-Improving Skills):**

For critical skills, implement automatic improvement:

```markdown
## Self-Improvement

If this skill fails:
1. Capture the error and context
2. Analyze what went wrong
3. Update SKILL.md to prevent recurrence
4. Document the change in a version note
```

**Output**: Refined skill v1.1, v1.2, etc. with documented improvements.

## Design Principles

### Concise is Key

> "The context window is a public good."

**Guidelines:**
- Claude already knows programming basics
- Only add domain-specific knowledge
- Challenge each sentence: "Is this necessary?"
- Prefer examples over explanations

**Example:**

❌ Bad (verbose):
```
Python is a programming language. To read a file in Python,
you use the open() function which returns a file object...
```

✓ Good (concise):
```
Use pdfplumber for PDF extraction:
```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
```

### Appropriate Degrees of Freedom

Match specificity to task fragility:

| Freedom Level | Use When | Pattern |
|---------------|----------|---------|
| **High** | Multiple valid approaches, creative tasks | Text instructions |
| **Medium** | Preferred pattern exists, some variation | Pseudocode + parameters |
| **Low** | Fragile, error-prone, must be consistent | Specific scripts |

**Examples:**

- **High Freedom**: "Write a function to sort data" (many valid approaches)
- **Medium Freedom**: "Use quicksort with configurable pivot selection"
- **Low Freedom**: "Run `python scripts/sort.py --algorithm=quicksort`"

### Progressive Disclosure

Three-level loading system:

1. **Metadata** (always loaded): name + description (~100 tokens)
2. **SKILL.md** (when triggered): core instructions (<5k tokens)
3. **Resources** (as needed): references, scripts, assets (unlimited scripts)

**Implementation:**
```markdown
## Quick Start
[Essential info for 80% of use cases]

## Advanced Topics
For [complex feature], see [advanced.md](advanced.md)
For [other feature], see [other.md](other.md)
```

## Common Anti-Patterns to Avoid

| Anti-Pattern | Why Bad | Fix |
|--------------|---------|-----|
| **Verbosity** | Wastes tokens | Remove what Claude knows |
| **Duplication** | Confusing, wasteful | Info lives in ONE place |
| **Missing Links** | Claude can't find references | Link from SKILL.md |
| **Over-Specification** | Wrong tool for task | Use appropriate freedom level |
| **Auxiliary Files** | Clutters skill directory | Keep only essential files |

## Skill Template

```markdown
---
name: your-skill-name
description: What it does + when to use it. Include trigger keywords.
---

# Skill Name

## Quick Start
[2-3 lines most common usage]

## Instructions
[Step-by-step workflow]

## Resources
- For [topic], see [reference.md](reference.md)

## Examples
[2-3 concrete examples]

## Notes
[Any important caveats or limitations]
```

## Creation Checklist

- [ ] Concrete examples gathered from user
- [ ] Resources planned (scripts, references, assets)
- [ ] Directory structure initialized
- [ ] All scripts written and tested
- [ ] Reference files created (if needed)
- [ ] Asset files added (if needed)
- [ ] SKILL.md written with proper frontmatter
- [ ] All references linked from SKILL.md
- [ ] Skill validates successfully
- [ ] Packaged as .skill file
- [ ] Tested on 3+ real scenarios
- [ ] Iterated based on testing
