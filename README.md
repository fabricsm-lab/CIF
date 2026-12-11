# CIF – Common Integration Framework for ServiceNow

CIF is a ServiceNow scoped application (`acn_cif`) that lets administrators define, run and monitor integrations
between ServiceNow and external systems **by configuration**: interface profiles, messages, attributes, trigger
rules, mappings and transformations, instead of custom code per interface.

CIF works together with **Pontis**, an Apache Karaf / Apache Camel backend (repository
[`fabricsm-lab/Pontis`](https://github.com/fabricsm-lab/Pontis)) that connects to the external systems.
There is no MID Server in the design.

```
ServiceNow (CIF)                              Pontis (Karaf / Camel)                External systems
 trigger rule → mapping → envelope ──ECC Queue──▶ claim → transform → connector ──▶  REST, SOAP, JDBC,
 response mapping ◀── /complete ◀───────────────  response ◀─────────────────────    SFTP, TMF APIs …
 /sync, /heartbeat, /catalog, pairing ◀── CIF REST API 1.0 ──▶ sync / management endpoints
```

## Contents of this repository

| Path | Content |
|---|---|
| `abe5473a360a43b9be81d6b13750cc7e/` | The CIF application, **managed by ServiceNow source control**. Never edit these files by hand. |
| `sn_source_control.properties` | ServiceNow source control settings – do not edit. |
| `docs/` | Team documentation (guides, test scenarios, design notes). |
| `.github/` | Issue and pull request templates. |
| `README.md`, `CONTRIBUTING.md`, `LICENSE.txt` | This file, the contribution rules and the license (LGPL 2.1). |

## Specifications

| Document | Where |
|---|---|
| Concept and LLD | `doc/CIF ServiceNow Karaf - Concept and LLD.docx` (repository Pontis) |
| CIF data model (18 tables, roles, ACLs, menu) | `res/cif/DATA-MODEL.md` (repository Pontis) |
| CIF ↔ Pontis contract 1.0 (REST API) | `res/cif/API.md` (repository Pontis) |
| Canonical envelope | `res/cif/envelope.schema.json` (repository Pontis) |

## Getting started on a PDI

Every developer works on their own Personal Developer Instance (PDI); this repository is the single source of truth.

1. **GitHub token** – <https://github.com/settings/personal-access-tokens/new>: resource owner `fabricsm-lab`,
   repository `CIF`, permission *Contents: Read and write*, expiration 90 days.
2. **Credential on the PDI** – *Connections & Credentials → Credentials → New → Basic Auth Credentials*:
   user name = your GitHub user, password = the token.
3. **Import the application** – *ServiceNow Studio → Import from source control*:
   URL `https://github.com/fabricsm-lab/CIF.git`, branch `main`, the credential above.
   Do **not** install the application from an update set on a developer PDI.
4. Log in to your PDI directly at least once a week – inactive PDIs are reclaimed.

## How we work

- **Backlog:** [Issues](https://github.com/fabricsm-lab/CIF/issues) – Epics → Features → Stories (sub-issues),
  labels `sprint-N`, `lane-A…E`, `area-*`. Sprint board in the organization Project.
- **One story = one branch** created from `main` in ServiceNow Studio: `feature/<story>-<short-name>`
  (e.g. `feature/S1.2-profile-tables`).
- **Commit often** from Studio with the story key in the message: `S1.2 add profile columns`.
- **Pull request to `main`** with `Closes #<issue>`; at least one review; merge when the acceptance criteria pass.
- **Stay current:** before starting a story, switch to `main` and *Apply remote changes*. To bring `main` into your
  branch, use *Update branch* on GitHub, then *Apply remote changes* on the PDI.
- Changes outside the scope `acn_cif` are not tracked by Git – avoid them, or agree them with the team first.

Details: [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Delivery

At the end of each sprint `main` is installed on the integration PDI, the ATF suites run and the sprint review is held.
Releases are tagged (`v1.0.0-s1`, …); the update set produced with *Publish to Update Set* is attached to the
GitHub Release for installation on instances without source control.

## Security rules

- No secrets in this repository or in the application: credentials of external systems live only in the Pontis
  local secret store; CIF holds `karaf:` references.
- No client data, instance passwords or tokens in issues, commits or screenshots.

## License

GNU Lesser General Public License, version 2.1 or (at your option) any later version – the same license as Pontis;
see [`LICENSE.txt`](LICENSE.txt).
