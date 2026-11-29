# PYPI-HANDOFF-REHEARSAL-1 — solo-maintainer activation

Prepared 2026-11-25 for `AI-Bio-Synergy-Holdings-LLC/QS-DMSS`, local baseline
`4ac3bbc9407be49218ef798dd5f3709dc0b96c8d`. Charles Martin Jones Jr,
Founder and Managing Member of AI-Bio Synergy Holdings LLC and Founder and CEO
of AI Bio Synergy, authorized source-only preparation. This AI-assisted draft
records that scope (contribution attestation `ABS-PA-20261122-01`; private
records not included). Revision `PYPI-HANDOFF-SOLO-1`, approved 2026-11-25,
replaces the proposed two-person rehearsal with two recorded actions by
`SIONSOULSION`. The 2026-11-29 activation-only change registers the reviewed
workflow after a separately authorized no-deployment merge. It neither
changes live settings nor authorizes a run.

## What this can qualify

The two jobs exercise Actions artifact upload on one runner, exact-ID download
on another, and verification after an explicit manual approval. The same
maintainer dispatches and approves; this is not independent human review or
proof of separation of duties. The second job uses the existing `pypi`
environment with `deployment: false`. The workflow
has only `contents: read`, references only the rehearsal digest and has no
publisher, OIDC permission, package build, release or deployment step. It
does not qualify PyPI Trusted Publishing or upload, nor the original
publisher's GitHub Release download, tag resolution or distribution metadata
checks. Render remains HOLD and hosted ABA01 remains parked.

- `.github/workflows/pypi-handoff-rehearsal.yml` is the sole workflow being
  registered. It is manual-only and becomes dispatchable when in `main`.
  Keep `publish-pypi.yml` unchanged and do not dispatch it to test the gate.
- `runner.py.txt` and `fixtures.json` stay at their current paths. No new Python
  dependencies are needed. The only subprocess is the hash-pinned verifier.
  `inspect-staged` is a local, read-only check of an already-downloaded archive;
  it does not extract files or run the verifier.
- The verifier comes from [PR #225](https://github.com/AI-Bio-Synergy-Holdings-LLC/QS-DMSS/pull/225)
  head `b5d8518811bdfb3b6f340d22d7f5e58433d0c77f` and must be exactly 4,829 bytes
  with SHA-256 `00f6d592027dd5043f025e742670bf06cfd95ae8d0ad2e21edffa9245f5e69ac`.
  The checkout fetches that file; it does not execute any workflow from the PR.
- Upload and download pins are from the same v7 and v8 action lines as #225.
  Recheck that the reviewed publisher uses these same action revisions before
  attributing the rehearsal result to it. A change requires an explicit
  disposition rather than carrying forward a stale pass.

## Synthetic binding and accounting

`v9999.0.0` and forty ASCII `1` characters are fixture inputs only. They are
never resolved as Git refs. Both distribution-shaped files contain plain ASCII
sentinels, not installable archives. The fixture JSON is decoded first; the
runner emits sorted, compact manifest JSON with one trailing LF.

| Generated member | Bytes | SHA-256 |
| --- | ---: | --- |
| Synthetic wheel sentinel | 71 | `d0c4a8aa0ed972d90021d1342a17947f6e3f11ecb7f3f730149a7c29828f3d0c` |
| Synthetic sdist sentinel | 71 | `05996c137c5d68bcd1be3565d3a250092dd6af394be270310c3f5df409012dbc` |
| Synthetic manifest | 308 | Recompute from the reviewed fixtures and compare with the maintainer's approved digest record. Do not copy the environment secret value into Git or PR text. |

The unchanged payload is 450 raw bytes; the runner caps it at 4 KiB and caps
each of the two summaries at 4 KiB. One GitHub artifact is configured for
one-day retention. For the 64 KiB ceiling, reserve up to 16 KiB each for the
provider ZIP and one temporary readback copy, 4 KiB per summary and 8 KiB for
the maintainer's receipts: at most 48 KiB for those items. Check the provider's
size before downloading and record actual bytes. Do not retain a second ZIP or
whole provider logs; any retained copies also count. An incomplete or
over-budget receipt is not a pass.

## Separate approvals before one dispatch

1. **Maintainer and protection.** `SIONSOULSION` is the bound dispatcher and
   required reviewer. After separate settings authorization, read back `pypi`
   restricted to `main`, self-review allowed, required reviewer still present
   and administrator bypass disabled. Confirm no custom protection app is
   configured. Do not remove the required-review rule. Stop if this baseline
   differs or any other job for `pypi` is pending. No tokens or account
   provisioning are in scope.
2. **Synthetic digest only.** Before dispatch, the maintainer records the
   synthetic tag, source ID and independently recomputed manifest and sentinel
   hashes from the reviewed fixture. Only under separate authorization, record
   that manifest digest as `QS_DMSS_REHEARSAL_MANIFEST_SHA256` in `pypi`.
   Keep the production approval digest absent and verify neither name can
   fall back to an organization or repository secret. No production or
   registry credentials are used.
3. **Activation and exact binding.** Require `[skip render]` in the PR title
   from creation and in the final squash commit. Require normal PR checks and
   separate protected no-deployment merge approval. After merge, read back the
   full `main` commit, workflow and fixture hashes, action pins and maintainer
   login. Confirm the PR verifier is still retrievable at the exact revision,
   the rehearsal is registered but unrun and no new Render preview or
   Render/Pages deployment was triggered. Do not change hosting settings.
4. **One attempt, separately authorized.** As `SIONSOULSION`, dispatch only
   the rehearsal workflow on `refs/heads/main` with `expected_head` set to
   the reviewed commit, `manifest_sha256` to the
   synthetic digest, `expires_epoch` to the agreed UTC Unix deadline no more
   than 15 minutes from dispatch, and `confirm` to `handoff-rehearsal-only`.
   The maintainer must be available to cancel **only this run** if it is
   still pending at the deadline. Runner timeouts do not cover GitHub's
   approval wait. If it is not complete by the deadline, record incomplete;
   do not retry or approve late. Rehearsal steps refuse rerun attempts and check the
   deadline before handoff verification and again before the success receipt.

## Manual gate and exact artifact readback

1. **Observe the wait.** On attempt 1, record the run ID, workflow SHA,
   `SIONSOULSION` as dispatcher, the UTC observation time and the prepare
   job's staged artifact ID and archive SHA-256. Confirm the `pypi` job is
   visibly waiting for manual review with no verification steps started.
   Absence of a recorded wait is not a pass.
2. **Verify staged bytes before approval.** Read the GitHub artifact metadata
   for that exact ID. Require the same run ID, head SHA, digest and an
   unexpired archive of at most 16 KiB. Download only the raw ZIP for that
   artifact ID into approved scratch. Use the reviewed local source without
   extracting any member:

   ```text
   python -I -B research/release_qualification/pypi-handoff-rehearsal-1/runner.py.txt inspect-staged <local-zip> <upload-reported-sha256>
   ```

   Compare the reported member hashes with the pre-dispatch record. Record
   the readback time, run and artifact bindings and all three hashes. If the
   ZIP, provider metadata or any member differs, do not approve.
3. **Approve explicitly.** Select only the waiting `pypi` job on this run,
   use GitHub's regular manual approval and never use a bypass. Record the
   UTC time and comment `handoff-rehearsal-1 artifact <id> checked`, with
   the actual numeric artifact ID. Read back the exact run's GitHub review
   history for `approved` by `SIONSOULSION` for `pypi` and that comment.
   If GitHub does not expose an approval timestamp, label the recorded time
   as the maintainer's observation, not a provider timestamp. A green
   verification job alone is not evidence of manual approval.
4. **Check continuity.** The verify job may start only after the manual
   approval; rely on the observed wait and provider history, not a line in the
   runner's summary. The final receipt must match the staged run ID, workflow
   SHA and artifact ID and digest. Confirm no new GitHub deployment object
   or hosting event attributable to the rehearsal. Treat missing,
   contradictory or over-budget evidence as incomplete; do not retry.
   Removing the rehearsal secret or deactivating the workflow needs separate
   authorization.

The receipt must show one positive case and seven refusals: missing and wrong
approval digest, changed wheel and sdist bytes, wrong synthetic tag and commit,
and an extra file. Digest negatives use stand-ins only in the runner; they do
not mutate GitHub secrets. Byte and membership negatives use temporary copies;
the downloaded packet is not changed. A generic crash or timeout does not
count as an expected refusal.

References: [approval without a deployment object](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/control-deployments#using-environments-without-deployments),
[artifact metadata and raw ZIP](https://docs.github.com/en/rest/actions/artifacts#get-an-artifact),
and [read-only workflow review history](https://docs.github.com/en/rest/actions/workflow-runs#get-the-review-history-for-a-workflow-run).

**Status: activation only; rehearsal not run.** The activation change does
not authorize dispatch, package upload, a tag, release, hosting settings or
deployment. Existing evidence, caps and scientific statuses are unchanged.
