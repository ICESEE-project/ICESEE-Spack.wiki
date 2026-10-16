# ICESEE-Spack documentation

ICESEE-Spack bundles ICESEE and Spack as Git subtrees. A normal clone includes their source. Installation environments, simulation outputs, and local remotes are separate from the source history.

## Start here

- [How subtrees work](Subtree-basics): parent repositories, prefixes, history, squash imports, and submodules.
- [Everyday Git](Everyday-Git): clone, fetch, pull, branches, forks, and releases.
- [Update ICESEE](Updating-ICESEE): inspect upstream changes and pull them into the ICESEE/ prefix.
- [Export ICESEE contributions](Exporting-ICESEE-changes): split the subtree and open an upstream pull request.
- [Update Spack and other subtrees](Updating-Spack-and-other-subtrees): pinned releases and dependency updates.
- [Troubleshooting and recovery](Troubleshooting-and-recovery): conflicts, dirty trees, wrong branches, and accidental branch deletion.
- [PACE workflows and validation](PACE-workflows-and-validation): source versus installation roots, outputs, caches, jobs, and reproducibility.
- [Contributing and review](Contributing-and-review): choose the right repository and report meaningful validation.
- [Maintain this wiki](Maintaining-this-wiki): versioned sources and publishing.

## Repository map

| Path | Purpose |
| --- | --- |
| ICESEE/ | ICESEE source subtree |
| spack/ | Bundled Spack source subtree |
| scripts/ | Installer and environment helpers |
| icesee-spack/ | Local Spack package definitions |
| requirements/ | Python dependency requirements |
| spack.yaml | Environment specification |
| docs/ | Reviewed documentation and wiki sources |

Run subtree commands from the ICESEE-Spack root. Use a review branch, preserve local changes, and stop when a command fails. Updating source does not automatically rebuild environments or validate scientific results.

[Repository](https://github.com/ICESEE-project/ICESEE-Spack) · [ICESEE upstream](https://github.com/ICESEE-project/ICESEE)
