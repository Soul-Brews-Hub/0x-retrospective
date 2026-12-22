# Common Mistakes & Solutions - 1-nazt

Errors made and lessons learned on how to avoid them.

## Planning & Architecture

### Mistake: Over-Nested Directory Structures
**What Happened**: Initially created retrospectives in nested date directories: `participants/1-nazt/2025/10/file.md`
**Why It Happened**: Following common date-based organization patterns without considering use case
**How to Avoid**:
- Consider browsing patterns before choosing structure
- Prefer flat structures with dates in filenames
- Test navigation with realistic file counts
**Solution**: Flatten to `participants/1-nazt/YYYY-MM-DD_file.md`
**Discovered**: [Issue #6](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/6)

### Mistake: Scattered Lessons Learned
**What Happened**: Lessons were only in retrospectives, not organized or aggregated
**Why It Happened**: Focused on documentation without thinking about reusability
**How to Avoid**:
- Create dedicated lessons-learned structure upfront
- Extract learnings during retrospective creation
- Organize by category for easy reference
**Solution**: Created `lessons-learned/` directory with patterns/mistakes/discoveries structure
**Discovered**: [Issue #6](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/6)

## Workflow

### Mistake: Creating Retrospectives in Individual Project Repos
**What Happened**: First retrospective created in project repo instead of centralized location
**Why It Happened**: Didn't initially consider multi-participant conflict issues
**How to Avoid**:
- Think about scalability before choosing location
- Consider conflicts in shared environments
- Use centralized repos for shared documentation
**Solution**: Moved to centralized `0x-retrospective` repository
**Discovered**: [Issue #5](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/5)

## Communication

### Mistake: Not Asking About User Preferences Upfront
**What Happened**: Used `/tmp/` for temporary files, user had to request `.tmp/` directory instead
**Why It Happened**: Didn't think to clarify local directory preferences before starting work
**How to Avoid**:
- Ask about preferences when patterns emerge
- Clarify workspace conventions early
- Check for existing conventions (like .gitignore patterns)
**Solution**: Create `.tmp/` directory and update .gitignore
**Discovered**: [2025-10-13_04-56](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/6)

---

*Last Updated: 2025-10-13*
