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

### Mistake: Direct Push to Shared Repositories Doesn't Scale
**What Happened**: Initial workflow had participants clone 0x-retrospective and push directly
**Why It Happened**: Seemed simpler initially - direct access without intermediate steps
**How to Avoid**:
- Consider what happens with 10+ participants working simultaneously
- Think about merge conflicts and coordination overhead
- Evaluate async vs sync workflows for scalability
**Solution**: Implemented forward-context workflow - participants create locally, forward as issues, organizers process asynchronously
**Impact**: Eliminated all conflicts, enabled true async participation, scales to any number of participants
**Discovered**: [2025-10-13_05-46](../../participants/1-nazt/2025-10-13_05-46_retrospective.md)

## Communication

*(No mistakes documented yet in this category)*

---

*Last Updated: 2025-10-13*
