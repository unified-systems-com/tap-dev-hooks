# tap-dev-hooks

The code TAP runs **on a developer's machine**, kept in its own repository so it can be
reviewed by someone who is not the person who wrote it.

Nothing here executes from this repository. It is vendored into `unified-systems-com/tap`
at a pinned commit, and a guard there asserts the vendored copy matches the pin.

## Why this is a separate repository

GitHub write access is repo-wide. A code owner must have write access, and approvals from
users without it do not satisfy branch protection — so there is no way to add a reviewer
for three paths in `tap` without granting them approval rights over all of `tap`. That
buys a narrow control with a broad capability, which is the opposite of the point.

Shrinking the repository down to exactly the reviewed surface makes the grant
proportionate: write here means write to these files and nothing else. That is the whole
reason this repository exists. See `unified-systems-com/tap#220`, and
`specs/spec-dev-local-execution.md` in that repo for the governing requirements.

## What is in here

Everything under `payload/` mirrors its destination path in the consuming repository, so
vendoring is a straight copy with no mapping table to drift.

| path | what it does | can it fail a commit? |
| --- | --- | --- |
| `payload/.githooks/pre-commit` | scans **staged** content for credential shapes | yes — refuses the commit |
| `payload/.githooks/precommit_secret_scan.py` | the scanner itself; stdlib-only | yes |
| `payload/.githooks/prepare-commit-msg` | applies the committer's own DCO `Signed-off-by` | no |
| `payload/.githooks/_consent_check.sh` | the re-consent check every hook calls first | no |
| `payload/.githooks/post-checkout`, `post-merge`, `post-rewrite` | delete a stale `.mypy_cache` | no |
| `payload/.githooks/_clear_mypy_cache.sh` | sourced helper for the three above | no |
| `payload/.claude/settings.json` | agent hook config — a pointer, never logic | no |
| `payload/scripts/hooks/pr-triage-nudge` | the script that pointer names | no |
| `payload/scripts/hooks/pr-merge-gate` | refuses a PR merge while its AI review carries findings nobody answered | no — but it **denies the tool call** |

None of them reach the network, with one deliberate exception: `pr-merge-gate` shells out to
`gh` to read the review of the PR you are merging. It does that **only** for a merge command,
it reads, and it never executes the command it matched. It is also the only file here allowed
to stop you: every other hook either advises or scans your own staged content, while this one
denies a merge that would outrun its review. `TAP_PR_MERGE_GATE=off` on the call overrides it,
and every denial says so.

## Why this is TAP-specific and not org-wide machinery

`precommit_secret_scan.py` imports `tap.credential_patterns` and `tap.secret_naming` from
the consuming repository's root. It is coupled to TAP core by design — the scan patterns
are derived once and shared with the CI guard rather than duplicated. Vendoring it into a
repository that has no `tap/` package would break it.

Plugin repositories that later want their own hooks should get their own holding
repository rather than a shared one, because their needs genuinely differ: a plugin repo
has no `tap.credential_patterns` to scan with. Note that `tap-plugin-*` is a retiring
prefix (`unified-systems-com/tap#147` renames those repos to `<slug>-tap`), so a sibling
should not be named `tap-plugin-dev-hooks`.

## Reviewing a change here

This is the review. There is no other gate downstream that will catch a bad change to
these files — the consuming repository's guard checks that the copy matches the pin, not
that the pinned content is safe. When you review, the questions that matter are:

1. **What can this do that it could not do before?** These run as the developer, on
   ordinary git commands, with that developer's full access — every file they can read
   (SSH keys, cloud credentials, browser profiles), the network, and the content of their
   commits.
2. **Is behavior in a script, or hidden in config?** `settings.json` holds a pointer.
   Logic arriving inside it is a finding in itself (`req-dev-localexec-config-not-logic`).
3. **Does a hook that CERTIFIES on the developer's behalf still stop when consent has
   lapsed, and does a hook that PROTECTS them still run?** That asymmetry is deliberate.
4. **Does anything here reach the network?** Today nothing does. A change to that is not
   a detail.

## How consuming repositories use it

Vendored, not fetched at runtime — fetching executable content at run time would be the
vulnerability this design exists to avoid. The consumer copies `payload/` at a pinned
commit and a guard asserts the copy still matches. Bumping the pin is a one-line diff in
the consumer that says "we now trust commit X of this repository", where X was reviewed
here under the owners above.

Developers then install the hooks deliberately (`scripts/hooks-install` in the consumer);
cloning never arms them, and a later change to this content revokes that consent until
the developer approves again.
