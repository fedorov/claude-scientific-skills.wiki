# Prompt for starting new iteration

I'm developing a Claude skill for NCI Imaging Data Commons to be contributed to https://github.com/K-Dense-AI/claude-scientific-skills. The skill is in scientific-skills/imaging-data-commons/SKILL.md in the source tree.

**IMPORTANT**: Before analyzing the `claude-scientific-skills` repository from scratch, check if `scientific-skills/imaging-data-commons/dev/repo-analysis.md` exists in the source tree. If it does, read it and use that cached analysis instead of re-analyzing. If it does not, or if I ask you to refresh it, analyze the repository and save your findings to `scientific-skills/imaging-data-commons/dev/repo-analysis.md` for future reuse.

This skill relies critically on the idc-index python package. Whenever suggesting code snippets or SQL queries that are executed using idc-index, install idc-index in a test environment and confirm those examples work. Whenever idc-index version is different from what is mentioned in the skill, update the version used for development and testing in the "Installation and Setup" section.

When testing idc-index package make a python environment using the uv already installed on the system. Ask where it is if you cannot find it.  

Current status: I am reviewing the content and will be asking you to add features and revisit specific components. Whenever you notice that the definition of the skill does not follow the conventions in the repository, or best practices for developing a claude skill, alert me and suggest changes.

[Rest of your prompt...]

Next task: [specific refinement needed]

# Claude Scientific Skills Repository Analysis

*For IDC Skill Development*

## Repository Structure

```
claude-scientific-skills/
├── README.md                    # Quick start and overview
├── LICENSE.md                   # MIT License
├── .claude-plugin/              # Plugin configuration
├── scientific-skills/           # 140+ skills
│   └── {skill-name}/
│       ├── SKILL.md             # Main documentation
│       └── references/          # Detailed guides (optional)
├── docs/                        # General documentation
└── .github/                     # GitHub configuration
```

## SKILL.md Format Conventions

### Frontmatter (Required)

```yaml
---
name: skill-name                  # lowercase, matches directory
description: Brief 1-2 sentences  # 100-150 chars, primary use case
license: MIT License / Unknown    # Specify what applies
metadata:
    skill-author: Author Name
---
```

### Document Structure

1. Frontmatter (YAML)
2. H1 Title (matching skill name)
3. **Overview** - 2-3 paragraphs with primary tool info
4. **When to Use This Skill** - bullet list of use cases
5. **Core Capabilities** - H3 subsections with examples
6. **Installation and Setup** - versions and dependencies
7. **Common Use Cases** - practical examples with code
8. **Best Practices** - guidelines (if applicable)
9. **Troubleshooting** - common issues and solutions
10. **Related Skills** - cross-references
11. **Resources** - external documentation links

## Code Example Conventions

- Real, runnable examples with clear context
- Progress from simple to complex
- Include expected outputs or results
- Use consistent ```python blocks
- Include explanatory comments for key steps
- Always test examples before publishing

## Writing Style

- Professional but accessible
- Use tables for quick reference (parameters, options)
- Bold text for key concepts and parameters
- Consistent technical terminology
- Avoid unnecessary adjectives/qualifiers

## Database Skill Conventions

For skills involving data access (like IDC):

1. **Emphasize licenses** - document licensing for data use
2. **Document authentication** - or explicitly state none needed
3. **Include SQL query patterns** - practical templates
4. **Document schema/tables** - structure and joins
5. **Compare with alternatives** - when to use this vs others
6. **Size/scale warnings** - help users estimate downloads

## Cross-References

Related skills should be mentioned in context:
- pydicom - DICOM file processing
- histolab/pathml - pathology analysis
- matplotlib/seaborn/plotly - visualization
- exploratory-data-analysis - data exploration

## Reference Files (optional)

For complex skills, create `references/` directory:
- API reference
- Authentication guide
- Schema/table reference
- Query patterns
- Integration examples

## IDC Skill Specific Notes

The IDC skill is comprehensive and well-structured. Key elements:
- Data model explanation (collections, analysis results)
- Index tables documentation with join instructions
- SQL query patterns section
- Integration with downstream analysis tools
- Tool selection guide (idc-index vs BigQuery vs Portal)
- License awareness throughout

### Current Reference Files

- `references/bigquery_guide.md` - BigQuery access
- `references/dicomweb_guide.md` - DICOMweb endpoints

### Index Tables (as of v23)

| Table | Purpose |
|-------|---------|
| index | Primary metadata (auto-loaded) |
| prior_versions_index | Historical data (auto-loaded) |
| collections_index | Collection metadata |
| analysis_results_index | Derived dataset metadata |
| clinical_index | Clinical data dictionary |
| sm_index | Slide microscopy series |
| sm_instance_index | Slide microscopy instances |
| seg_index | DICOM Segmentation metadata |
