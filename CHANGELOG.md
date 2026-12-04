# Changelog

## 0.15.2

- Choose where to compare files: Source Control (default) or a dedicated Activity Bar sidebar. The sidebar keeps the comparison available after its Diff tab closes, and switching locations preserves the current comparison.
- Refresh working-tree comparisons in the sidebar when files change on disk. Comparisons between two revisions stay fixed.
- Show plain-text instructions in the empty sidebar without displaying Markdown asterisks.
- Update the build-time file matcher to minimatch 11.0.8.

## 0.15.1

- Keep the clicked changed file highlighted when opening Diff; preserve it when refreshing the same comparison.
- Add a repository-wide author dropdown and keep author expressions working alongside literal commit-message searches.
- Prefer Marketplace installation by extension ID in the README and guide; retain VSIX instructions for other editors and offline use.
- Pin the build-time glob matcher to minimatch 11.0.1 to resolve [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249); verify VSIX file exclusions before publishing.

## 0.15.0 — Orbit Git

- Publish verified build artifacts by ID so full workflow reruns and failed-publish reruns use the correct package.

- Rename the extension to Orbit Git with Marketplace publisher ID `PRCooper` and extension ID `PRCooper.orbit-git`; keep the GitHub repository owner unchanged.
- Add an original PNG extension icon with Marketplace-compatible dimensions and file size. Menus, command categories and status-bar entries use the same name; `gitWorkbench.*` settings remain compatible.
- Open history in editor tabs automatically on Windows, Linux and remote workspaces; local macOS continues to prefer native popups.
- Fall back to a tab when the initial popup cannot start. Failed manual popup switches keep the existing tab and selected revisions.
- Hide the popup switch on unsupported hosts and compile before packaging.
- Expand comparison trees after the host finishes positioning the view; closing its Diff tab hides the comparison section.
- Remove organization-specific guide links and pin compatible packaging dependencies to resolve security advisories.
- Add a manual GitHub Actions workflow for verified packages and optional Marketplace publishing with OIDC.

Users switching from `local-tools.git-workbench` or the local `cpr117.orbit-git` preview should uninstall the old extension before installing this one.

## 0.14.5

- Add ten module switches in one compact settings list, with immediate updates and migration of older preferences.
- Unify Explorer Git menus for files, folders and projects.
- Fix history navigation with filtered revision lists.

## 0.14.0

- Add a Stash browser with a changed-file tree and native Diff.
- Refresh Stash automatically after external changes.
- Reuse native Source Control for working-tree changes and commits.
