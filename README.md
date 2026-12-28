# public-projects

Official home for personally owned projects that are public-facing, open-source, or safe to share. Projects land here once they have graduated out of `incubation` (or started directly with clear scope).

## Structure

Each top-level folder is an individual project.

```text
public-projects/
├── README.md
└── <project-name>/
    └── README.md
```

Each project folder owns its own files, assets, notes, and internal layout. Subfolder conventions (e.g., `docs/`, `src/`, `exports/`) live inside each project as needed.

## How Projects Arrive
* **From incubation:** Move `developing/<slug>.md` into the new `<project-name>/` folder (e.g., as `docs/origin.md` or part of its `README.md`) so the original context travels with it.
* **Direct start:** Create a top-level `<project-name>/` folder with a brief `README.md` describing what it is and its current status.

## Guardrails
* **Public-safe only:** Assume everything committed here can be viewed by anyone. No private drafts, personal contact info, or internal credentials.
* **Personal ownership only:** Projects belonging to an external org or company belong in their respective org repos/folders, not here.
* **Kebab-case folder names:** Keep top-level project folders lowercase with hyphens for consistency across paths and links.
