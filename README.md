# Soul Brews Hub - Retrospectives Repository

Welcome to the centralized retrospective repository for all Soul Brews Hub workshop participants.

## Purpose

This repository serves as the single source of truth for:
- Individual participant session retrospectives
- Shared workshop session learnings
- Aggregated insights and patterns
- Common challenges and solutions

## Structure

```
0x-retrospective/
├── participants/                    # Individual participant retrospectives
│   └── {participant-id}/
│       ├── README.md                # Participant overview
│       └── {YYYY-MM-DD_HH-MM}_retrospective.md
├── lessons-learned/                 # Extracted patterns, mistakes, discoveries
│   ├── README.md
│   ├── {participant-id}/
│   │   ├── patterns.md
│   │   ├── mistakes.md
│   │   └── discoveries.md
│   └── shared/
│       ├── workshop-patterns.md
│       └── common-challenges.md
├── shared/                          # Workshop-wide resources
│   └── workshop-sessions/
└── templates/                       # Standard templates
    └── retrospective-template.md
```

## Participants

- [1-nazt](./participants/1-nazt/) - Nat Weerawan
- 9-chocofroz - *Coming soon*
- 39-firstnapat - *Coming soon*
- *(Add more participants as they join)*

## Lessons Learned

Organized learnings extracted from retrospectives:

- **[Lessons Learned Index](./lessons-learned/README.md)** - Overview and how to use
- **Individual Learnings**:
  - [1-nazt](./lessons-learned/1-nazt/) - Patterns, mistakes, and discoveries
- **Shared Learnings**:
  - [Workshop Patterns](./lessons-learned/shared/workshop-patterns.md)
  - [Common Challenges](./lessons-learned/shared/common-challenges.md)

## How to Contribute

### For Participants

1. **Create your namespace**: Create a directory under `participants/` using your participant ID
2. **Add your README**: Create `participants/{your-id}/README.md` with your overview
3. **Log retrospectives flat**: Add files directly under `participants/{your-id}/` using timestamped filenames (see below)
4. **Follow the template**: Use `templates/retrospective-template.md` as a guide
5. **Extract lessons**: Update `lessons-learned/{your-id}/patterns.md`, `mistakes.md`, and `discoveries.md` after each session
6. **Update CLAUDE.md**: Configure your `rrr` workflow to point here

### File Naming Convention

Retrospectives should follow this format:
```
participants/{participant-id}/{YYYY-MM-DD_HH-MM}_retrospective.md
```

Example: `participants/1-nazt/2025-10-13_04-32_retrospective.md`

## RRR Workflow Quickstart

1. Run your normal session work.
2. Execute `rrr` (Retrospective) and fill out `templates/retrospective-template.md`.
3. Save the file under `participants/{participant-id}/{YYYY-MM-DD_HH-MM}_retrospective.md`.
4. Update `lessons-learned/{participant-id}/patterns.md`, `mistakes.md`, and `discoveries.md`.
5. Commit and push.

For a ready-made prompt you can hand to another AI, see `participants/1-nazt/2025-10-13_05-35_retrospective.md`.

## Testing

This repository is documentation-only. A placeholder command keeps CI green:

```
npm test
```

The script simply echoes “No automated tests configured for this documentation repository.” Add linting or spellcheck tooling as needed.

## Benefits

✅ **Single Source of Truth**: All retrospectives in one place
✅ **Zero Conflicts**: Each participant has their own namespace
✅ **Easy Discovery**: Browse everyone's learnings
✅ **Knowledge Sharing**: Learn from other participants
✅ **Progress Tracking**: Instructors can see all progress
✅ **Aggregated Insights**: Combine learnings across the workshop

## Viewing Retrospectives

Browse the `participants/` directory to see individual retrospectives, or check `shared/` for workshop-wide insights.

## Workshop Information

**Organization**: [Soul Brews Hub](https://github.com/Soul-Brews-Hub)
**Workshop Type**: Web Development & AI-Assisted Coding
**Active Since**: October 2025
**Repository**: https://github.com/Soul-Brews-Hub/0x-retrospective

---

*Last Updated: 2025-10-13*
