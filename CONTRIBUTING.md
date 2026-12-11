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

## 2. Joining the team (new member)

**Owner of the organization**
1. Invite the new member to `fabricsm-lab` (*People → Invite member*) and give write access to `CIF`
   (and `Pontis` if needed). Two-factor authentication is mandatory in the organization.
2. Assign a lane for the first sprint and a buddy for the first story.
3. Ask the Karaf administrator for a Pontis node on the shared host (port and agent name, e.g. `karaf.dev6`).

**New member**
1. Accept the invitation; enable 2FA on GitHub.
2. Create a ServiceNow developer account at <https://developer.servicenow.com> and request a PDI on the
   **same release as the integration PDI** (ask the team which one).
3. Do the steps of section 1 (token, credential, *Import from source control*, weekly login).
4. Give yourself the roles `acn_cif.admin` and `acn_cif.backend_admin` on the PDI.
5. Pair your PDI with your Pontis node: the Karaf administrator runs `acn:pairing-code --instance <your PDI URL>`
   and gives you the code; on the PDI open the agent, *Pair backend*, enter the node URL and the code.
   (Available once feature F3 is delivered; until then work without a node.)
6. Read `README.md`, this file and the specifications; take your first story together with your buddy.

## 3. When a PDI is reclaimed or must be rebuilt

What is lost with a PDI: everything that was **not committed** from Studio, test data, credentials and the
pairing with the Pontis node. Everything committed is safe in this repository – including unfinished feature
branches.

1. Request a new PDI on the same release (the instance name may change).
2. Create a new GitHub token named after the new PDI; revoke the token of the old PDI
   (<https://github.com/settings/personal-access-tokens>).
3. Create the credential and *Import from source control* (section 1).
4. If a story was in progress: *Source control → Switch branch → feature/<your branch>* and continue.
   Uncommitted work of the old PDI cannot be recovered – redo it.
5. Recreate your test data (demo data of the application is installed with it; anything else is yours to redo).
6. Pontis node: the Karaf administrator revokes the old pairing (`acn:pairing-revoke`) and generates a new code
   for the new instance (`acn:pairing-code --instance <new PDI URL>`); pair again from the agent form.

Prevention: commit at least daily (small commits on your feature branch are fine) and log in to your PDI directly
at least once a week. API traffic – the Pontis heartbeat, SMEasy commands, integrations – does **not** count as
activity.

## 4. Pontis backend you develop against

CIF developers **do not build or deploy Pontis** releases but they can pair one **Pontis** instance with 
their PDI only for testing purposes. Such pairing process to driven by **Pontis** owner repo providing 
the endpoint and pairing access code.

Actions that needs to be done a CIF developer to have an up2date backend system for testing:
- **Which version am I using?** The agent record on your PDI shows the node's versions (Pontis, SMEasy, Karaf,
  contract) from the heartbeat; the release notes are in the Pontis repository (`changelog.txt`, GitHub Releases).
- **New Pontis release:** the Pontis team deploys it on all nodes and announces it with the release notes.
  Nothing to do on the PDIs, except re-testing what the release notes say changed.
- **Contract:** CIF and Pontis meet only through the CIF ↔ Pontis contract (`res/cif/API.md`,
  `envelope.schema.json`, contract version `1.0`). A change of the contract is agreed by both teams first, 
  recorded as a decision, and released on both sides together.
- **Something in Pontis does not work as the contract says:** open an issue in
  [`fabricsm-lab/Pontis`](https://github.com/fabricsm-lab/Pontis/issues) with the correlation id, the agent and the time; do not work around it in CIF.
- **Need a Pontis feature that is not released yet:** use the simulator profile, sample envelopes or a test
  script (see *Parallel work* in the story) until it is released.

## 5. Picking up a story

1. Take a story of the current sprint (filter `is:open type:Story label:sprint-<n>`), preferably from your lane
   (`label:lane-<X>`). Read *What to build*, *Acceptance criteria* and *Parallel work*.
2. Assign it to yourself and move it to **In progress** in the Project.
3. Ask in the story (comment) if anything is unclear – do not guess on contract or data model questions.

## 6. Branches

- One story = one branch, created from an up-to-date `main` in ServiceNow Studio:
  1. *Source control → Switch branch → `main`*, then *Apply remote changes*;
  2. *Source control → Create branch* → `feature/<story>-<short-name>`, e.g. `feature/S1.2-profile-tables`.
- Bug fixes: `fix/<issue>-<short-name>`.
- Never commit directly to `main`.
- Only one branch is active on a PDI. Before switching branches, commit or stash your local changes.

## 7. Commits

- Commit from Studio (*Source control → Commit changes*) several times a day.
- Message: `<story> <what changed>` – e.g. `S1.2 add profile columns and interface_id validation`.
- Check the file list before committing: only records of your story, nothing unrelated.

## 8. Pull requests

1. On GitHub: *Compare & pull request* → base `main`.
2. Title: `<story> <story title>`; description: what was done, how it was tested, `Closes #<issue number>`.
3. Move the story to **In review** and ask a teammate for review.
4. Reviewer: open the branch on their PDI only if needed; otherwise review the XML diff and the test evidence.
5. Merge with **Squash and merge** when the acceptance criteria pass and the review is approved; delete the branch.
6. After the merge: *Switch branch → `main`* and *Apply remote changes* on your PDI.

Keep branches short-lived (1–3 days). The longer a branch lives, the more likely a conflict.

## 9. Staying in sync

- Every morning, and before every new branch: `main` + *Apply remote changes*.
- Need something that was merged to `main` while you are on a feature branch? On GitHub, *Update branch* on your
  pull request (or merge `main` into your branch), then *Apply remote changes* on your PDI.
- Files added directly on GitHub (docs, templates): *Apply remote changes* before your next commit.

## 10. Who changes what

- **Data model** (tables, columns, choices, indexes): only the owner of the data model lane, or with their agreement.
- **Shared Script Includes** (`CIFApi`, `CIFBackendClient`, outbound pipeline interfaces): signature changes are
  agreed in the PR of the owning story and announced to the team.
- **Forms, lists, menus:** one person per table at a time – these are the records most likely to conflict.
- **Outside the scope `acn_cif`** (global business rules, system settings): not tracked by Git; agree first and
  document it in the story.

## 11. Do not edit by hand

- The application folder `abe5473a360a43b9be81d6b13750cc7e/` and `sn_source_control.properties` are written by
  ServiceNow. Change them only through Studio.
- Merge conflicts in these files: resolve them together with the other developer, keep one version of the record,
  then *Apply remote changes* on both PDIs and check the result.

## 12. Definition of done

- [ ] Acceptance criteria of the story pass.
- [ ] Tests of the story added (ATF) or a documented manual test in the PR.
- [ ] Works after *Apply remote changes* on another PDI.
- [ ] Merged to `main` through a reviewed PR; story closed.
- [ ] Specification updated if the design changed (`res/cif/*.md` in Pontis, decision recorded).

## 13. Security

- No passwords, tokens, client data or instance URLs with credentials in the application, commits, issues or
  screenshots.
- Credentials of external systems never go into CIF: only `karaf:` references; values are set on the Pontis node.
