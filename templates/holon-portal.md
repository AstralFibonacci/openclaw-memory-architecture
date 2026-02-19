# Holon Portal Template

Copy this block into any key file in your workspace. Fill in the wikilinks for each direction that applies. Remove directions that don't apply to this file.

---

```markdown
## Holon Portal

### Up (whole)
[[path/to/MOC.md]] — the parent domain or MOC this file belongs to

### Down (part)
[[path/to/sub-file.md]] — files this one governs or sub-procedures it delegates to

### Inward (depth)
[[path/to/research.md]] — deeper exploration of concepts introduced in this file

### Outward (span)
[[path/to/related.md]] — related files at the same level (standards, templates, peers)
```

---

## Direction Reference

| Direction | When to use | Examples |
|-----------|-------------|---------|
| **Up (whole)** | Always — every file belongs somewhere | `MOC.md`, parent skill, domain index |
| **Down (part)** | When this file delegates to sub-files | Tree files, sub-skills, detail docs |
| **Inward (depth)** | When this file references concepts with deeper docs | Research files, analysis docs |
| **Outward (span)** | When sibling files provide context | Standards, templates, brand guides |

## Rules

- Every significant file gets a Holon Portal
- Links use `[[wikilink]]` syntax — path relative to workspace root
- Add a short description after the `—` dash so the agent knows why to read it
- If a direction has no relevant links, omit that section entirely (don't leave it blank)
- Update the portal when the file's relationships change
