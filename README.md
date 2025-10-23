# Claude Skills Toolkit

This repository contains the **skill-creator** - a comprehensive, self-contained skill for creating Claude Agent Skills.

## Quick Start

The skill-creator is a complete toolkit located in the `skill-creator/` directory:

```bash
cd skill-creator/
```

Everything you need is inside:
- ✅ Main skill file (SKILL.md)
- ✅ Comprehensive best practices guide
- ✅ Ready-to-use templates (simple & complex)
- ✅ Example skills for reference
- ✅ Validation script

## Using the Skill-Creator

### Option 1: Invoke the Skill (Recommended)

When using Claude Code, simply invoke the skill-creator skill. It will guide you through the entire process of creating a new Agent Skill.

### Option 2: Use Templates Directly

```bash
# For a simple skill (single file)
cp -r skill-creator/templates/simple-skill-template/ my-new-skill/
# Edit my-new-skill/SKILL.md

# For a complex skill (multiple files)
cp -r skill-creator/templates/complex-skill-template/ my-new-skill/
# Edit all files in my-new-skill/
```

### Option 3: Study the Examples

```bash
# Simple example: Code Reviewer
cat skill-creator/examples/simple-skill-example/SKILL.md

# Complex example: Data Analyzer
cat skill-creator/examples/complex-skill-example/SKILL.md
```

## Validating Your Skills

The skill-creator includes a validation script that checks your skills against Anthropic's specifications:

```bash
cd skill-creator/

# Basic validation
python3 scripts/validate_skill.py ../your-skill/SKILL.md

# Strict mode (includes best practice checks)
python3 scripts/validate_skill.py ../your-skill/SKILL.md --strict

# Validate a directory (looks for SKILL.md)
python3 scripts/validate_skill.py ../your-skill/
```

The validator checks:
- ✅ YAML frontmatter syntax
- ✅ Required fields (name, description)
- ✅ Name format (lowercase-with-hyphens, ≤64 chars)
- ✅ Description length (≤1024 chars)
- ✅ No reserved words ("anthropic", "claude")
- ✅ File structure and references
- ✅ Best practices compliance

## Repository Structure

```
CLAUDE-SKILLS/
├── README.md                           # This file
└── skill-creator/                      # Complete skill toolkit
    ├── SKILL.md                        # Main skill (invoke this!)
    ├── README.md                       # Detailed overview
    ├── BEST_PRACTICES.md              # Comprehensive guidelines
    ├── examples/                       # Sample skills
    │   ├── simple-skill-example/      # Code reviewer
    │   └── complex-skill-example/     # Data analyzer
    ├── scripts/                        # Utilities
    │   └── validate_skill.py          # Validator (no dependencies!)
    └── templates/                      # Ready-to-use templates
        ├── simple-skill-template/
        └── complex-skill-template/
```

## What's Included

### Main Skill (SKILL.md)
The core skill that guides you through creating new skills. Includes:
- Step-by-step creation process
- Template selection guidance
- Validation instructions
- Best practices summary
- Complete walkthrough example

### Best Practices Guide (BEST_PRACTICES.md)
Comprehensive documentation covering:
- Core principles (conciseness, progressive disclosure)
- Frontmatter specifications
- Content organization
- Script best practices
- Testing and validation
- Common patterns and anti-patterns

### Templates

**Simple Template:**
- Single SKILL.md file
- All required sections
- Placeholders for easy customization

**Complex Template:**
- SKILL.md (main entry point)
- REFERENCE.md (technical details)
- FORMS.md (output templates)
- scripts/process.py (automation)

### Examples

**Simple Example - Code Reviewer:**
- Focused, single-file skill
- Clear review workflow
- Quality assessment checklist
- ~350 lines

**Complex Example - Data Analyzer:**
- Multi-file structure
- Statistical methods in REFERENCE.md
- Report templates in FORMS.md
- Analysis script included
- ~500+ lines total

### Validation Script

Pure Python (standard library only - no dependencies!):
- Validates YAML frontmatter
- Checks all requirements
- Verifies best practices
- Exit code 0 = pass, 1 = fail

## Why This Structure?

The skill-creator is **self-contained** because:

1. **Completeness**: Everything needed in one place
2. **Progressive Disclosure**: References internal files as needed
3. **Examples**: Real working skills to learn from
4. **Validation**: Built-in compliance checking
5. **Portability**: Copy the entire folder anywhere

## Getting Started

1. **Read the overview:**
   ```bash
   cat skill-creator/README.md
   ```

2. **Invoke the skill in Claude Code**, or:

3. **Copy a template and start editing:**
   ```bash
   cp -r skill-creator/templates/simple-skill-template/ my-first-skill/
   cd my-first-skill/
   # Edit SKILL.md - replace all [placeholders]
   ```

4. **Validate your skill:**
   ```bash
   python3 skill-creator/scripts/validate_skill.py my-first-skill/SKILL.md --strict
   ```

5. **Review best practices:**
   ```bash
   cat skill-creator/BEST_PRACTICES.md | less
   ```

## Key Requirements

Every skill must have:

- **YAML frontmatter** with `name` and `description`
- **name**: lowercase-with-hyphens, ≤64 chars, gerund form
- **description**: ≤1024 chars, includes usage triggers
- **"When to Use This Skill"** section
- **Clear, concise instructions**
- **Progressive disclosure** for complex skills

See BEST_PRACTICES.md for complete details.

## Resources

**Inside this repository:**
- `skill-creator/README.md` - Detailed overview
- `skill-creator/BEST_PRACTICES.md` - Complete guidelines
- `skill-creator/examples/` - Working examples
- `skill-creator/templates/` - Ready-to-use templates

**External resources:**
- [Claude Skills Documentation](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
- [Skills Cookbook](https://github.com/anthropics/claude-cookbooks/tree/main/skills)
- [Agent Skills API](https://docs.anthropic.com/en/docs/build-with-claude/agent-skills)

## Meta-Skill

The skill-creator is a **meta-skill** - a skill that creates other skills. It's also self-validating - you can run the validator on itself:

```bash
cd skill-creator/
python3 scripts/validate_skill.py SKILL.md --strict
```

This ensures the skill-creator follows its own best practices!

## Summary

This repository provides everything you need to create professional Claude Agent Skills:

1. **Complete toolkit** in one self-contained directory
2. **Two templates** (simple & complex) ready to use
3. **Two examples** showing real implementation
4. **Validation script** with zero dependencies
5. **Comprehensive documentation** and best practices
6. **Progressive disclosure** architecture demonstrated

Simply invoke the skill-creator skill or copy a template to get started!
