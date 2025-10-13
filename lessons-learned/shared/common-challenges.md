# Common Challenges & Solutions

Challenges faced by multiple workshop participants and their solutions.

## Organization & Structure

### Challenge: Documentation Organization in Shared Environments
**Faced By**: 1-nazt, *(more to be added)*
**Problem**: Where to store retrospectives and documentation without conflicts
**Solutions Tried**:
1. ❌ Individual project repos - Creates isolation, hard to share
2. ✅ Centralized repo with participant namespaces - Works well

**Recommendation**: Use centralized `0x-retrospective` with `participants/{id}/` structure

**References**:
- [Issue #5](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/5)
- [Issue #6](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/6)

### Challenge: Directory Structure Complexity
**Faced By**: 1-nazt, *(more to be added)*
**Problem**: Nested date directories (`2025/10/`) make files hard to find
**Solutions Tried**:
1. ❌ Nested by year/month - Too deep, hard to browse
2. ✅ Flat with dates in filenames - Simple, natural sorting

**Recommendation**: Use `YYYY-MM-DD_HH-MM_filename.md` in flat directories

**References**:
- [Issue #6](https://github.com/Soul-Brews-Hub/1-nazt-02-portfolio-vercel/issues/6)

---

*Last Updated: 2025-10-13*
*Contributors: 1-nazt*
