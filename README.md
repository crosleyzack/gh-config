# gh-config

This repository holds default GitHub configuration for personal repositories.
GitHub does not read these files automatically - You must apply each file with the REST API or with the web interface.


This config is intentionally restrictive to limit everyone but admins.
Larger group projects with multiple, regular contributors will require a different configuration.

## Files

| File | Purpose |
| --- | --- |
| `.github/rulesets/default-branch.json` | Branch ruleset that protects branches |
| `.github/rulesets/tag-protection.json` | Tag ruleset that protects tags |
| `.github/dependabot.yml` | Keeps the actions in this repository current |
| `.github/workflows/gitleaks.yml` | Scans this repository for secrets |
| `.github/workflows/grype.yml` | Scans this repository for vulnerable dependencies |
| `.github/workflows/semgrep.yml` | Scans this repository for unsafe code patterns |
| `.github/workflows/malcontent.yml` | Compares the behavior of the code in a pull request |
| `.github/workflows/cosign.yml` | Signs the assets of each new release |

## default-branch.json

This ruleset controls branches.
It uses the name `default-branch-baseline`.
The condition includes `~ALL`, so the ruleset applies to every branch.

The ruleset has these rules:

| Rule | Effect |
| --- | --- |
| `deletion` | You cannot delete a branch |
| `non_fast_forward` | You cannot force-push |
| `creation` | You cannot create a branch |
| `required_linear_history` | You cannot add a merge commit |
| `pull_request` | A change needs a pull request and one approval |
| `required_status_checks` | The `gitleaks`, `grype`, `semgrep`, and `malcontent` checks must pass |
| `update` | You cannot push directly to a branch |

The `pull_request` rule also does these things.
It dismisses stale approvals after a new push.
It requires an approval of the last push.
It requires that you resolve all review threads.
It permits only the squash merge method.

The `required_status_checks` rule sets `strict_required_status_checks_policy` to `true`.
A branch must be current with the base branch before you merge it.
For other repos, change the checks to match needs.

### Prerequisite

The target repository must have a check for each name in the `required_status_checks` rule.
| Check | Effect |
| --- | --- |
| `.github/workflows/gitleaks.yml` | check for tokens or keys in code |
| `.github/workflows/grype.yml` | check for published vulnerabilities |
| `.github/workflows/semgrep.yml` | static analysis for insecure code patterns |
| `.github/workflows/malcontent.yml` | static analysis for malware |

If a check does not pass, it cannot be merged.

### Bypass

A repository admin bypasses all rules.
The `actor_id` value `5` is the admin role.
A repository that a personal account owns has one admin, which is the owner.
A collaborator on such a repository gets write permission only, so a collaborator cannot bypass.
Collaborators must fork the repository, push to the fork, and then open a pull request.
Only an admin can merge that pull request.

## tag-protection.json

This ruleset controls tags.
The condition includes `~ALL`, so the ruleset applies to every tag.

| Rule | Effect |
| --- | --- |
| `deletion` | You cannot delete a tag |
| `non_fast_forward` | You cannot force-move a tag |
| `update` | You cannot move a tag |

The `creation` rule is absent on purpose.
A workflow authenticates as `GITHUB_TOKEN`, which is not an admin.
A workflow therefore cannot use the bypass.
By excluding `creation` rule, new tags can be created making tags read-only.

## Actions

### Action pins

Each `uses:` line must give a full 40-character commit SHA.

A tag such as `v7` is mutable.
The owner of an action can move a tag to different code, introducing risk.
A SHA points to one commit only, so the job runs the same code each time.
The `semgrep` check fails on a mutable tag.

Put the version in a comment after the SHA:

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

Dependabot will automatically update the pinned versions.
The `cooldown` setting makes Dependabot wait 7 days after the release of a version.
A defect in a new version therefore has time to become known before you use that version.

### grype.yml

This workflow runs `anchore/scan-action`, which calls the Grype scanner.
The scan reads the checked-out directory and finds vulnerable dependencies.
Grype reads lock files and manifests, such as `go.mod`, `package-lock.json`, and `requirements.txt`.

| Input | Value | Effect |
| --- | --- | --- |
| `path` | `.` | Scans the checked-out directory |
| `output-format` | `table` | Prints the results in the job log |
| `severity-cutoff` | `high` | Fails on a high or a critical vulnerability |
| `only-fixed` | `true` | Ignores a vulnerability that has no fix |
| `fail-build` | `true` | Fails the job, which blocks the merge |
| `cache-db` | `true` | Keeps the vulnerability database in the action cache |

`only-fixed` keeps the failure actionable.
A vulnerability that has no fix gives you no way to make the check pass.
Remove this input if you want to see every high vulnerability.

The `cache-db` input makes the scan faster.
The first run downloads the database.
A later run reads the database from the action cache.

#### If the check fails

Read the table in the job log.
The `FIXED-IN` column shows the version that removes the vulnerability.
Update the dependency to that version, and then push again.

Add a `.grype.yaml` file to the repository if you must accept a vulnerability.
The action finds this file automatically.
Use the `ignore` list, and give a reason for each entry:

```yaml
ignore:
  - vulnerability: GHSA-xxxx-xxxx-xxxx
```

### semgrep.yml

This workflow runs Semgrep, which finds unsafe patterns in source code.
The command is `semgrep scan --config auto --error`.

| Part | Effect |
| --- | --- |
| `scan` | Runs the Community Edition scanner, which needs no account |
| `--config auto` | Selects rules for the languages in the repository |
| `--error` | Exits with an error, which blocks the merge |

The job requires `ubuntu-latest`, not on `ubuntu-slim`, as it needs a runner with Docker.

To ignore a finding, put a comment on the line before the finding:

```go
// nosemgrep: rule-id
```

Alternatively, add a `.semgrepignore` file to exclude a path.

### malcontent.yml

This workflow runs `chainguard-dev/malcontent-action`.
Malcontent reads a program and reports the capabilities of that program.
A capability is an action such as a network connection, a file write, or a process start.
Malcontent uses more than 14,500 YARA rules to find these capabilities.
The job fails if the risk score becomes higher.
The action also puts the report in a comment on the pull request.
The job requires `ubuntu-latest`, not on `ubuntu-slim`, as it needs a runner with Docker.

#### Permissions

The action needs `pull-requests: write` to make the comment.
Set `comment-on-pr` to `false` if you want to remove this permission.

#### False positives

Malcontent is careful by design, so the tool reports a capability that is safe in your context.
An example is a new dependency that opens a network connection for a good reason.
You have two options:

- Set `fail-on-increase` to `false`, which makes the report advisory.
- Keep the failure, and let an admin bypass the rule for that pull request.

### cosign.yml

This workflow signs each asset of a release.
The trigger is the `published` type of the `release` event, so the workflow runs one time for each new release.

The workflow does these things:

1. It installs `cosign`.
2. It downloads every asset of the release.
3. It signs each asset, which makes a `<asset>.sigstore.json` bundle.
4. It attaches each bundle to the same release.

The signature is keyless.
The `id-token: write` permission lets the job get an OIDC token from GitHub.
Cosign exchanges this token for a short-lived certificate from Fulcio.
Cosign then records the signature in the Rekor transparency log.
The repository therefore keeps no private key.

The `contents: write` permission lets the job attach the bundles.

#### How to verify a signature

Download the asset and the bundle, and then run this command:

```sh
cosign verify-blob ASSET \
  --bundle ASSET.sigstore.json \
  --certificate-identity-regexp "^https://github.com/OWNER/REPO/.github/workflows/cosign.yml@" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

The identity is the workflow file, not a person.
A successful result shows that this workflow in this repository made the signature.

### Other recommended actions

An action that runs appropriate tests for the code language, such as [this go example](https://github.com/crosleyzack/wndr/blob/main/.github/workflows/gotest.yaml).
An action that compiles and uploads binaries on new release, such as [this go example](https://github.com/crosleyzack/wndr/blob/main/.github/workflows/release.yaml).

## How to apply a ruleset

You can do all operations in the UI at `Settings > Rulesets`, including importing the rulset json files.

Apply a ruleset to one repository:

```sh
gh api -X POST repos/OWNER/REPO/rulesets \
  --input .github/rulesets/default-branch.json
```

Show the rulesets on a repository:

```sh
gh api repos/OWNER/REPO/rulesets --jq '.[] | "\(.id)\t\(.name)"'
```

Delete a ruleset:

```sh
gh api -X DELETE repos/OWNER/REPO/rulesets/RULESET_ID
```

## Limitations

Do not add the `required_signatures` rule.
These repositories use `gitsign`, which makes a Sigstore certificate.
GitHub cannot verify that certificate and reports `bad_cert`.
The rule therefore rejects every commit.

You cannot use the file rules `max_file_size` or `file_extension_restriction` without an organization account.
The `require_code_owner_review` parameter requires a `CODEOWNERS` file, and is not practical for a personal repo.

## Other Recommended Settings

| Setting | Recommended Value | Purpose |
| --- | --- | --- |
| `General > Releases` | Enable Release Immutability | Tags should not be mutated to avoid introducing downstream security holes |
| `General > Pull Requests` | Only Allow Squash Commits | One PR should result in one commit |
| `General > Allow Auto-Merge` | false | An admin should be repsonsible for merging |
| `General > Automatically delete head branches` | true | Once a PR is merged, the branch is not needed anymore |
