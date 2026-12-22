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
**Related**: Issue #6

## Collaboration Patterns

### Pattern: File-Aware Communication with @filename
**Context**: Referring to specific files during conversation
**Implementation**: Use `@filename` syntax to indicate file-specific questions or context
**Benefits**:
- Clear communication of intent
- Explicit file references
- Better context for responses
**Related**: [2025-10-13_04-32](../../participants/1-nazt/2025-10-13_04-32_retrospective.md)

### Pattern: Todo List for Multi-Phase Implementation
**Context**: Implementing complex refactorings with multiple distinct phases
**Implementation**: Create todo list at start with clear phases (Phase 1, Phase 2, etc.), mark in_progress/completed as you go
**Benefits**:
- Maintains focus across session
- Provides progress visibility
- Prevents forgetting steps
- Creates audit trail
**Related**: [2025-10-13_04-56](../../participants/1-nazt/2025-10-13_04-56_retrospective.md)

---

*Last Updated: 2025-10-13*
