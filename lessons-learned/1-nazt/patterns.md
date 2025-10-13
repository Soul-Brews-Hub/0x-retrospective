# Patterns Discovered - 1-nazt

Reusable approaches and patterns that have proven effective.

## Workflow Patterns

### Pattern: Conversational Mode for Exploration
**Context**: When starting a new project or trying to understand a complex system
**Implementation**: Explicitly request "conversational mode" or "no coding" to focus on analysis and understanding before implementation
**Benefits**:
- Prevents jumping to solutions prematurely
- Enables thorough exploration and discovery
- Creates better context for future implementation
**Related**: [2025-10-13_04-32](../../participants/1-nazt/2025-10-13_04-32_retrospective.md)

### Pattern: Two-Issue Workflow (ccc → nnn)
**Context**: Starting work on a complex task
**Implementation**:
1. Use `ccc` to capture current context
2. Use `nnn` to create a comprehensive plan
3. Use `gogogo` to execute step-by-step
**Benefits**:
- Separates context from actionable tasks
- Creates clear audit trail
- Enables better planning before execution
**Related**: CLAUDE.md workflow documentation

### Pattern: Parallel Tool Execution
**Context**: Gathering multiple independent pieces of information
**Implementation**: Execute multiple bash commands or tool calls in parallel when they don't depend on each other
**Benefits**:
- Faster information gathering
- More efficient workflow
- Better user experience
**Related**: [2025-10-13_04-32](../../participants/1-nazt/2025-10-13_04-32_retrospective.md) - Organizational analysis

## Technical Patterns

### Pattern: Centralized Documentation Repository
**Context**: Multi-participant workshop or organization
**Implementation**:
- Create single repository for shared documentation
- Use participant-specific namespaces: `{repo}/participants/{id}/`
- Keep flat directory structure for easy browsing
**Benefits**:
- Zero conflict risk between participants
- Easy knowledge sharing
- Centralized oversight for instructors
**Related**: [2025-10-13_04-32](../../participants/1-nazt/2025-10-13_04-32_retrospective.md), Issue #5, Issue #6

### Pattern: Flat Directory Structure
**Context**: Organizing retrospectives or time-based documents
**Implementation**: Use `YYYY-MM-DD_HH-MM_filename.md` in a single directory instead of nested `YYYY/MM/` subdirectories
**Benefits**:
- Simpler paths
- Easier to browse
- Natural chronological sorting
- Works well even with many files
**Related**: Issue #6, [2025-10-13_05-46](../../participants/1-nazt/2025-10-13_05-46_retrospective.md)

### Pattern: Forward-Context Workflow for Multi-Participant Environments
**Context**: Multi-participant workshops or shared learning environments where direct repository access creates conflicts
**Implementation**:
1. Participants create retrospectives locally (e.g., in `.tmp/` directory)
2. Forward completed retrospectives as GitHub issues with 'context' label
3. Organizers process issues asynchronously: save to proper location, extract lessons
**Benefits**:
- Zero merge conflicts - participants never push directly
- Fully asynchronous - no coordination overhead
- Scales linearly with participants
- Organizers can batch process submissions
- Can be automated with GitHub Actions
**Related**: [2025-10-13_05-46](../../participants/1-nazt/2025-10-13_05-46_retrospective.md)

### Pattern: Separation of Concerns in Documentation
**Context**: Organizing knowledge in repositories with both chronological and categorical needs
**Implementation**:
- **Chronological docs** (retrospectives): Store in `participants/{id}/{YYYY-MM-DD_HH-MM}_type.md`
- **Categorical knowledge** (lessons): Store in `lessons-learned/{id}/{category}.md`
- **Templates**: Store in `templates/`
- Each serves distinct purpose: retrospectives document what happened, lessons document how to apply learnings
**Benefits**:
- Easy to find specific types of information
- Clear separation between raw documentation and extracted knowledge
- Supports different access patterns (chronological vs. topical)
- Lessons become reusable knowledge base
**Related**: [2025-10-13_05-46](../../participants/1-nazt/2025-10-13_05-46_retrospective.md)

## Collaboration Patterns

### Pattern: File-Aware Communication with @filename
**Context**: Referring to specific files during conversation
**Implementation**: Use `@filename` syntax to indicate file-specific questions or context
**Benefits**:
- Clear communication of intent
- Explicit file references
- Better context for responses
**Related**: [2025-10-13_04-32](../../participants/1-nazt/2025-10-13_04-32_retrospective.md)

---

*Last Updated: 2025-10-13*
