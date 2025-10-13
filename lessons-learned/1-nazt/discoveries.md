# Key Discoveries - 1-nazt

New tools, techniques, and insights discovered during the workshop.

## Tools & Technologies

### Discovery: GitHub CLI for Issue/PR Management
**What**: Command-line tool for GitHub operations (`gh issue create`, `gh pr create`, etc.)
**When to Use**: Creating issues/PRs from scripts or automated workflows
**How to Apply**: Integrate into `ccc`, `nnn`, and `rrr` workflows for seamless GitHub integration
**Impact**: Streamlined workflow, no context switching to browser
**Source**: CLAUDE.md workflow patterns

### Discovery: Parallel Bash Commands
**What**: Running multiple independent bash commands simultaneously
**When to Use**: Gathering multiple pieces of information that don't depend on each other
**How to Apply**: Execute multiple tool calls in a single response when possible
**Impact**: Faster analysis and information gathering
**Source**: [2025-10-13_04-32](../../participants/1-nazt/2025-10-13_04-32_retrospective.md)

## Insights & Techniques

### Discovery: Soul Brews Hub Workshop Organization Pattern
**What**: Multi-participant workshop using numbered namespaces: `{number}-{name}-{sequence}-{project}`
**When to Use**: Organizing participants in shared organizations
**How to Apply**:
- Each participant gets numbered prefix (e.g., `1-nazt`, `9-chocofroz`)
- Sequence indicates project phase (`01-hello-world`, `02-portfolio-vercel`)
- Clear progression path visible in repository names
**Impact**:
- Zero namespace conflicts
- Easy to identify participants and their progress
- Scalable to many participants
**Source**: [2025-10-13_04-32](../../participants/1-nazt/2025-10-13_04-32_retrospective.md)

### Discovery: Centralized Documentation for Multi-Participant Environments
**What**: Using a single repository with participant namespaces instead of individual repos
**When to Use**: Shared learning environments, workshops, teams
**How to Apply**:
- Create central repo (e.g., `0x-retrospective`)
- Use `participants/{id}/` namespace pattern
- Keep structure flat for easy browsing
- Add aggregation in `shared/` directories
**Impact**:
- Prevents conflicts
- Enables knowledge sharing
- Provides centralized oversight
- Scales to any number of participants
**Source**: [Issue #5](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/5), [Issue #6](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/6)

### Discovery: Flat vs Nested Directory Structures
**What**: For chronological documents, flat structure with dates in filenames often better than nested date directories
**When to Use**:
- **Flat**: < 100 files, need easy browsing, chronological sorting important
- **Nested**: > 100 files, need hierarchical organization, category > time
**How to Apply**: Use `YYYY-MM-DD_HH-MM_filename.md` format in single directory
**Impact**: Simpler paths, easier to find files, natural sorting
**Source**: [Issue #6](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/6)

## Workflow Insights

### Discovery: Separating Lessons Learned from Retrospectives
**What**: Retrospectives document sessions; lessons-learned documents extract reusable knowledge
**When to Use**: Always - extract after each retrospective
**How to Apply**:
- Create separate `lessons-learned/` structure
- Organize by category (patterns/mistakes/discoveries)
- Link back to source retrospectives
- Update during or after each session
**Impact**:
- Better knowledge retention
- Easier to find and apply learnings
- Creates reusable knowledge base
**Source**: [Issue #6](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/6)

### Discovery: GitHub Actions Can Automate Retrospective Processing
**What**: GitHub Actions can automate the organizer's workflow - trigger on issue with 'context' label → validate template → save to proper location → extract lessons → commit
**When to Use**: When retrospective submission volume increases, or to reduce manual organizer overhead
**How to Apply**:
- Create workflow triggered by issue with specific label
- Parse issue body for retrospective content
- Validate required sections (AI Diary, Honest Feedback)
- Save to `participants/{id}/{timestamp}_retrospective.md`
- Optionally extract lessons to appropriate files
- Commit and close issue with confirmation
**Impact**:
- Eliminates manual organizer processing
- Provides immediate feedback to participants
- Scales to handle high submission volume
- Can validate template compliance automatically
**Source**: [2025-10-13_05-46](../../participants/1-nazt/2025-10-13_05-46_retrospective.md), inspired by [laris-co/0xkm](https://github.com/laris-co/0xkm/blob/main/.github/workflows/compile-retrospective.yml)

### Discovery: Assistant Playbooks Codify Workflow Knowledge
**What**: Comprehensive documentation that codifies workflows, guardrails, and best practices in a format optimized for AI assistants
**When to Use**: 
- When workflows become stable and need to be repeatable
- When multiple AI assistants need to follow same patterns
- When onboarding new participants or assistants
**How to Apply**:
- Create clear, actionable documentation with specific commands
- Include mindset/scope, guardrails, daily workflow, quickstart guides
- Reference example implementations
- Keep it as single source of truth
**Impact**:
- Any AI assistant can understand and follow established patterns
- Reduces onboarding time from hours to minutes
- Ensures consistency across sessions and participants
- Documents rationale behind workflow decisions
**Source**: [2025-10-13_05-46](../../participants/1-nazt/2025-10-13_05-46_retrospective.md), CLAUDE_PLAYBOOK.md

---

*Last Updated: 2025-10-13*
