# Contributing to the ALF Project

This document explains how contributions work across the Alf ecosystem, including the Sway subtree, and individual package repositories.

---

## Repository Layout

- **`alf/`** – The main monorepo
  - Contains:
    - Dotfiles and setup scripts
    - All package folders (`packages/sway/*`)
    - Shared CI, linting, and helper scripts
  - Recommended for developers working on:
    - Multiple packages
    - Shared tooling
    - Coordinated version updates

- **`alf-sway/`** – Subtree for all Sway-related packages
  - Contains:
    - All Sway packages: `core`, `navigate`, `cache`, etc.
    - Centralized CI workflows for Sway packages
  - Developers can clone this subtree if they want to contribute to Sway packages **without cloning the full `alf` monorepo**.
  - CI ensures:
    - All Sway packages build correctly together
    - Inter-package dependencies are valid
    - Version coordination is applied before release

- **`alf-sway-<name>`** – Individual package repositories (AUR)
  - Each package is exported from the `alf-sway` subtree
  - Contains:
    - `PKGBUILD`, service files, README
  - **Do not commit or open PRs directly here for development**
    - These repositories are intended for releases only
    - Contribution workflow happens via `alf` or `alf-sway`
  - Include a note in README linking back to `alf` or `alf-sway` for contribution instructions.

---

## Contribution Workflow

1. **Choose a repository to work with**
   - **For full control / cross-package changes:** clone `alf/`
   - **For working only on Sway packages:** clone `alf-sway/`
2. **Make changes in your branch**
   - Follow coding standards and test your changes locally
   - CI in `alf-sway` will validate builds for all Sway packages
3. **Push your branch and open a Pull Request**
   - PRs should target `alf` or `alf-sway` depending on which repo you cloned
4. **CI validates your changes**
   - Builds all affected packages
   - Runs linting / tests
   - Checks version consistency across dependencies
5. **Subtree exports for release**
   - Maintainers export each package individually to its respective AUR repository (`alf-sway-core`, `alf-sway-navigate`, etc.)
   - Only fully tested packages are released

---

## Notes for Contributors

- **Do not push directly to individual package repos (`alf-sway-<name>`)** — they are only for releases.
- **Always work in `alf` or `alf-sway`** to ensure CI runs and dependencies remain compatible.
- **README in package repos** should link back to the main `alf` or `alf-sway` repository for contribution instructions.
- Optional: a meta-package `alf-sway` may exist to allow users to install all Sway packages with a single dependency list.

---

## Summary

- `alf/` → full monorepo, all packages, dotfiles, CI, shared tooling
- `alf-sway/` → subtree for all Sway packages, centralized CI, cross-package coordination
- `alf-sway-<name>` → individual package repos for AUR release only
- Developers contribute via `alf` or `alf-sway`; CI ensures nothing breaks before release
