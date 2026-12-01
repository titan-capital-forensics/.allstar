# OpenSSF Allstar Policy Enforcement (`.allstar`)

Continuous organization-wide security policy enforcement for **TITAN Capital Forensics LLC** (`titan-capital-forensics`), powered by the official Linux Foundation **OpenSSF Allstar** (`v4.4.6-gha`, digest-pinned container image).

## Active Organization Policies
- **`branch_protection.yaml`**: Enforces default-branch protection, force-push blocking, and stale-review dismissal.
- **`security.yaml`**: Enforces `SECURITY.md` vulnerability disclosure policy presence across all public repositories.
- **`binary_artifacts.yaml`**: Blocks unchecked compiled binary artifacts in source trees.
- **`dangerous_workflow.yaml`**: Audits GitHub Actions workflows across all branches against dangerous injection/trigger patterns.
- **`outside.yaml`**: Blocks unauthorized outside-collaborator push or admin access.
- **`scorecard.yaml`**: Continuously audits OpenSSF Scorecard security checks (`Pinned-Dependencies`, `Token-Permissions`, `Dangerous-Workflow`, `Binary-Artifacts`, `Security-Policy`, `Vulnerabilities`).

## Execution Model
Runs daily at `00:00 UTC` (and via manual dispatch) inside the branch-restricted `prod` GitHub Actions environment using least-privilege (`permissions: {}`) and a digest-pinned OpenSSF Allstar image (`ghcr.io/ossf/allstar@sha256:a088ecec168b87733e454590a4a3ec9d927bbb4bcec6fe4829f52758f0e272e6`).
