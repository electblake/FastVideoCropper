---
name: release-this
description: Prepare, tag, build, and publish a FastVideoCropper Windows release on GitHub. Use when asked to ship a new version of this project.
---

# Release This

1. Confirm the release changes and target branch. Use the requested version or choose the next Semantic Version from the changes and existing releases. Check that the version and `vX.Y.Z` tag are free locally and on GitHub. Keep unrelated workspace files out of the release commit.
2. Apply `$keepachangelog` to `CHANGELOG.md` for changes to FastVideoCropper or its installer. Keep skill and contributor-tooling changes out of the app changelog. Move the Unreleased entries into `## [X.Y.Z] - YYYY-MM-DD` using the release date. Keep `## [Unreleased]` first and preserve the existing category headings, top matter, and links. Set the same version in `pyproject.toml` and the FastVideoCropper entry in `uv.lock`.
3. Run `uv sync --locked` and build with `packaging/build.py --iscc <path-to-ISCC.exe>` using the project's Python environment. See [Windows installer build instructions](../../../packaging/README.md). Run checks relevant to the release changes. Confirm the installer's embedded product version and independently verify its SHA-256 against the generated checksum in `dist/installer/`.
4. With release authorization, commit the release changes, create an annotated `vX.Y.Z` tag on that commit, then push the target branch and tag together. Verify the remote tag resolves to the release commit.
5. Publish to [electblake/FastVideoCropper](https://github.com/electblake/FastVideoCropper) with the GitHub connector. Use the GitHub CLI for release operations the connector does not support. Create a draft from the pushed tag, attach `FastVideoCropper-X.Y.Z-windows-amd64-Setup.exe` and its `.exe.sha256` file, and use the version's changelog entries as the basis for release notes. Include Windows x64 installation requirements and the verification actually performed. Compare GitHub's asset digests with the local files before publishing the draft. Confirm the final release visibility, tag, and assets, then return the release URL.

A request to prepare or build a release authorizes local work. Push and publish when the user asks to ship the release. If a release check fails, stop before publication and report the blocker.
