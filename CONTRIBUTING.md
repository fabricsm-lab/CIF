# Contributing to CIF

Rules for developing the CIF application (`acn_cif`) as a team, each developer on their own PDI, with this
repository as the single source of truth.

## 1. Before you start (once)

1. Be a member of the organization `fabricsm-lab` with write access to `CIF`.
2. Create a fine-grained GitHub token for your PDI: resource owner `fabricsm-lab`, repository `CIF`,
   *Contents: Read and write*, expiration 90 days. Never share it, never commit it.
3. On your PDI: *Connections & Credentials → Credentials → New → Basic Auth Credentials*
   (user name = your GitHub user, password = the token).
4. *ServiceNow Studio → Import from source control*: `https://github.com/fabricsm-lab/CIF.git`, branch `main`.
5. Log in to your PDI directly at least once a week (inactive PDIs are reclaimed). Commit daily – work that is
   only on a PDI can be lost.

## 2. Picking up a story

1. Take a story of the current sprint (filter `is:open type:Story label:sprint-<n>`), preferably from your lane
   (`label:lane-<X>`). Read *What to build*, *Acceptance criteria* and *Parallel work*.
2. Assign it to yourself and move it to **In progress** in the Project.
3. Ask in the story (comment) if anything is unclear – do not guess on contract or data model questions.

## 3. Branches

- One story = one branch, created from an up-to-date `main` in ServiceNow Studio:
  1. *Source control → Switch branch → `main`*, then *Apply remote changes*;
  2. *Source control → Create branch* → `feature/<story>-<short-name>`, e.g. `feature/S1.2-profile-tables`.
- Bug fixes: `fix/<issue>-<short-name>`.
- Never commit directly to `main`.
- Only one branch is active on a PDI. Before switching branches, commit or stash your local changes.

## 4. Commits

- Commit from Studio (*Source control → Commit changes*) several times a day.
- Message: `<story> <what changed>` – e.g. `S1.2 add profile columns and interface_id validation`.
- Check the file list before committing: only records of your story, nothing unrelated.

## 5. Pull requests

1. On GitHub: *Compare & pull request* → base `main`.
2. Title: `<story> <story title>`; description: what was done, how it was tested, `Closes #<issue number>`.
3. Move the story to **In review** and ask a teammate for review.
4. Reviewer: open the branch on their PDI only if needed; otherwise review the XML diff and the test evidence.
5. Merge with **Squash and merge** when the acceptance criteria pass and the review is approved; delete the branch.
6. After the merge: *Switch branch → `main`* and *Apply remote changes* on your PDI.

Keep branches short-lived (1–3 days). The longer a branch lives, the more likely a conflict.

## 6. Staying in sync

- Every morning, and before every new branch: `main` + *Apply remote changes*.
- Need something that was merged to `main` while you are on a feature branch? On GitHub, *Update branch* on your
  pull request (or merge `main` into your branch), then *Apply remote changes* on your PDI.
- Files added directly on GitHub (docs, templates): *Apply remote changes* before your next commit.

## 7. Who changes what

- **Data model** (tables, columns, choices, indexes): only the owner of the data model lane, or with their agreement.
- **Shared Script Includes** (`CIFApi`, `CIFBackendClient`, outbound pipeline interfaces): signature changes are
  agreed in the PR of the owning story and announced to the team.
- **Forms, lists, menus:** one person per table at a time – these are the records most likely to conflict.
- **Outside the scope `acn_cif`** (global business rules, system settings): not tracked by Git; agree first and
  document it in the story.

## 8. Do not edit by hand

- The application folder `abe5473a360a43b9be81d6b13750cc7e/` and `sn_source_control.properties` are written by
  ServiceNow. Change them only through Studio.
- Merge conflicts in these files: resolve them together with the other developer, keep one version of the record,
  then *Apply remote changes* on both PDIs and check the result.

## 9. Definition of done

- [ ] Acceptance criteria of the story pass.
- [ ] Tests of the story added (ATF) or a documented manual test in the PR.
- [ ] Works after *Apply remote changes* on another PDI.
- [ ] Merged to `main` through a reviewed PR; story closed.
- [ ] Specification updated if the design changed (`res/cif/*.md` in Pontis, decision recorded).

## 10. Security

- No passwords, tokens, client data or instance URLs with credentials in the application, commits, issues or
  screenshots.
- Credentials of external systems never go into CIF: only `karaf:` references; values are set on the Pontis node.
