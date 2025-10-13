# Workshop-Wide Patterns

Patterns that have proven effective across multiple workshop participants.

## Organization Patterns

### Pattern: Numbered Participant Namespaces
**Participants**: All
**Context**: Organizing multiple participants in shared GitHub organization
**Implementation**: `{number}-{name}-{sequence}-{project}` format
**Benefits**:
- Clear participant identification
- Zero namespace conflicts
- Visible progression tracking
- Scalable to many participants

**Examples**:
- `1-nazt-01-hello-world`
- `1-nazt-02-portfolio-vercel`
- `9-chocofroz-01-hello-world`

### Pattern: Centralized Documentation Repository
**Participants**: 1-nazt, *(more to be added)*
**Context**: Preventing conflicts in shared documentation
**Implementation**:
- Single `0x-retrospective` repository
- Participant namespaces: `participants/{id}/`
- Flat directory structure
- Aggregated shared learnings

**Benefits**:
- Knowledge sharing across participants
- Centralized instructor oversight
- No conflict risks
- Easy cross-participant learning

---

*Last Updated: 2025-10-13*
*Contributors: 1-nazt*
