# Prompt for starting new iteration

I'm developing a Claude skill for NCI Imaging Data Commons to be contributed to https://github.com/K-Dense-AI/claude-scientific-skills. The skill is in scientific-skills/imaging-data-commons/SKILL.md in the source tree.

**IMPORTANT**: Before analyzing the `claude-scientific-skills` repository from scratch, check if `scientific-skills/imaging-data-commons/dev/repo-analysis.md` exists in the source tree. If it does, read it and use that cached analysis instead of re-analyzing. If it does not, or if I ask you to refresh it, analyze the repository and save your findings to `scientific-skills/imaging-data-commons/dev/repo-analysis.md` for future reuse.

This skill relies critically on the idc-index python package. Whenever suggesting code snippets or SQL queries that are executed using idc-index, install idc-index in a test environment and confirm those examples work. Whenever idc-index version is different from what is mentioned in the skill, update the version used for development and testing in the "Installation and Setup" section.

When testing idc-index package make a python environment using the uv already installed on the system. Ask where it is if you cannot find it.  

Current status: I am reviewing the content and will be asking you to add features and revisit specific components. Whenever you notice that the definition of the skill does not follow the conventions in the repository, or best practices for developing a claude skill, alert me and suggest changes.

[Rest of your prompt...]

Next task: [specific refinement needed]

# Claude Scientific Skills Repository Analysis

**Last updated:** 2025-01-22

This document captures repository patterns and conventions to accelerate future skill development sessions.

## Repository Overview

**Repository:** K-Dense-AI/claude-scientific-skills
**Purpose:** 140+ scientific skills for Claude, enabling AI-assisted research across biology, chemistry, medicine, and more
**Plugin system:** Claude Code plugins via `.claude-plugin/marketplace.json`

## Repository Structure

```
claude-scientific-skills/
├── .claude/                          # Claude settings
├── .claude-plugin/
│   └── marketplace.json              # Plugin manifest listing all skills
├── .github/                          # GitHub workflows
├── docs/
│   ├── scientific-skills.md          # Master list with descriptions
│   ├── examples.md                   # Workflow examples
│   └── open-source-sponsors.md       # Attribution for dependencies
├── scientific-skills/                # 141 skill directories
│   ├── [skill-name]/
│   │   ├── SKILL.md                  # Required: main skill definition
│   │   ├── references/               # Optional: supplementary docs
│   │   ├── scripts/                  # Optional: helper scripts
│   │   ├── assets/                   # Optional: images, data files
│   │   └── dev/                      # Optional: development files
│   └── ...
├── README.md                         # Repository documentation
└── LICENSE.md                        # MIT license
```

## SKILL.md Format (Agent Skills Specification)

All skills must follow the [Agent Skills Specification](https://agentskills.io/specification).

### Required Frontmatter

```yaml
---
name: skill-name                      # Lowercase, hyphenated
description: Brief description...     # 1-2 sentences, what & when to use
license: License type                 # e.g., "BSD-3-Clause license", "MIT", "Unknown"
metadata:
    skill-author: Author Name         # K-Dense Inc. or contributor name
---
```

### Common Section Structure

1. **Overview** - What the tool/database does, core workflow
2. **When to Use This Skill** - Bulleted use cases
3. **Quick Start / Installation** - Basic setup and imports
4. **Core Capabilities** - Numbered subsections with code examples
5. **Common Use Cases** - Detailed workflow examples
6. **Best Practices** - Guidelines and recommendations
7. **Troubleshooting** - Common issues and solutions
8. **Resources** - External links, references

### Code Examples

- Use Python with proper imports
- Include comments explaining non-obvious code
- Show realistic examples with actual data/collections
- Test all examples before including
- Include output comments where helpful

### Documentation Conventions

- Use markdown tables for structured data
- Include "**Note:**" callouts for important caveats
- Reference other skills when relevant (e.g., "For X, see skill-name")
- Link to official documentation with full URLs

## Skill Categories (from docs/scientific-skills.md)

- **Scientific Databases** - API access to PubMed, ChEMBL, UniProt, etc.
- **Scientific Integrations** - LIMS, cloud platforms, lab automation
- **Scientific Packages** - Python libraries (Scanpy, RDKit, etc.)
- **Healthcare AI** - Clinical ML, medical imaging
- **Communication** - Writing, visualization, documentation

## Plugin Registration

Skills must be listed in `.claude-plugin/marketplace.json`:

```json
{
  "skills": [
    "./scientific-skills/skill-name",
    ...
  ]
}
```

## Conventions Observed

### Naming
- Skill directories: lowercase with hyphens (`imaging-data-commons`)
- Database skills often suffixed with `-database` (`chembl-database`)
- Integration skills suffixed with `-integration` (`benchling-integration`)

### References Directory
Used for supplementary documentation:
- API references
- Advanced guides (e.g., BigQuery, DICOMweb)
- Schema documentation
- Portal/UI guides

### Scripts Directory
Contains executable helper scripts:
- Data processing utilities
- Setup/installation scripts
- Example pipelines

### Version Tracking
- Note tested versions in "Installation and Setup" section
- Format: "**Tested with:** package-name X.Y.Z"

## Quality Checklist for Skills

- [ ] Valid SKILL.md frontmatter (name, description, license, metadata)
- [ ] Clear "When to Use" section
- [ ] Installation instructions with package names
- [ ] All code examples tested and working
- [ ] Version noted for version-sensitive packages
- [ ] Common troubleshooting scenarios covered
- [ ] Links to official documentation
- [ ] Skill added to marketplace.json

## Development Workflow

1. Check for cached analysis (`dev/repo-analysis.md`)
2. Create/update Python venv with uv for testing
3. Verify all code examples execute successfully
4. Update version tracking if package updated
5. Follow repository patterns for new content
6. Update this analysis file with new learnings
