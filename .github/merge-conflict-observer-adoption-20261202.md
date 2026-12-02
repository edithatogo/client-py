# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/client-py` on `main`, starting from
commit `274918e23eb4b3960f7fdaaf10d275520c6ae2b3` and tree `7a371715177863dffdf0028079b0beffd54f4267`. It belongs to the
repositories-with-open-PRs cohort; no assertion that every current PR is
conflict-free is made.

This maintenance caller applies only to this SMART on FHIR Python client fork. Client APIs, serialization, generated FHIR models, schema submodules and release/version metadata retain their existing scope. No patient data, FHIR endpoint, demonstration server, submodule update or model generation is accessed. The contribution guide requests contributor attribution: the existing AUTHORS.md receives one alphabetically placed public repository-owner handle, without inventing a personal name or changing upstream authorship.

Both central references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`. The caller grants
only `contents: read` and `pull-requests: read`, with no local checkout, steps
or inherited secrets. The shared job checks out its fixed central source
without persisted credentials, reads current metadata and may acquire bounded
public Git objects to prepare at most two isolated proposals within 12 minutes.
Repository writes, PR publication, merging, model execution and automatic
consumer acceptance remain outside that authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The three reconciliation workflow
names are excluded from self-triggering. Serial GitHub concurrency may coalesce
pending events and does not promise a separate run for every event.

## Ownership and source validation

Complete current open-PR file inventories were checked: #4 (`0c418840dbce`), #3 (`6d6f66d0c56c`), #2 (`d6346a003685`). None of the prepared
paths overlaps them. Existing workflows, native source, settings, required checks
and scientific or data controls are preserved.

Preparation used only exact root/GitHub/workflow tree metadata and the small
applicable text files. Native Git independently reconstructed every changed
ancestor's original tree identity before creating the scoped maintenance tree.
Unchanged subtree and blob identities are retained without acquiring their
payloads. This is a bounded source view, not a complete working checkout.

The caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1. Exact
canonical-source/caller checks retain the same 16 rejected source, permission,
execution, checkout, timeout and event-boundary negative controls. The
prepared files passed the existing pinned Gitleaks 8.30.1 staged scanner in a
disposable source view, using the unchanged shared configuration. Repository
ignore files and inline allowances cannot waive that check. This does not
claim full-history privacy or native application-suite qualification.

The contribution guide requires tests and documentation for changed code. Canonical caller validation and its inherited negative controls cover this maintenance workflow, and this note documents its behavior; no library code changes. The native Python 3.9–3.13 matrix runs python -m pytest --cov=fhirclient --cov-report=xml after installing .[tests]; it has not been run in this bounded source view and remains an applicable CI gate. No Doxygen, distribution build, PyPI release or networked FHIR demo is run. Open PR #3 owns the proposed PR template and remains separate.

## Integration and rollback

- [x] Prepare the scoped source change and exact tree/file evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream contribution, local-computer
installation, runtime migration, data release or additional authority is implied.

## Applicable source context

- [README.md](https://github.com/edithatogo/client-py/blob/274918e23eb4b3960f7fdaaf10d275520c6ae2b3/README.md)
- [CONTRIBUTING.md](https://github.com/edithatogo/client-py/blob/274918e23eb4b3960f7fdaaf10d275520c6ae2b3/CONTRIBUTING.md)
- [MAINTAINERS.md](https://github.com/edithatogo/client-py/blob/274918e23eb4b3960f7fdaaf10d275520c6ae2b3/MAINTAINERS.md)
- [pyproject.toml](https://github.com/edithatogo/client-py/blob/274918e23eb4b3960f7fdaaf10d275520c6ae2b3/pyproject.toml)
- [.github/workflows/ci.yaml](https://github.com/edithatogo/client-py/blob/274918e23eb4b3960f7fdaaf10d275520c6ae2b3/.github/workflows/ci.yaml)
- [.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/client-py/blob/274918e23eb4b3960f7fdaaf10d275520c6ae2b3/.github/workflows/privacy-secrets.yml)
- [AUTHORS.md](https://github.com/edithatogo/client-py/blob/274918e23eb4b3960f7fdaaf10d275520c6ae2b3/AUTHORS.md)
