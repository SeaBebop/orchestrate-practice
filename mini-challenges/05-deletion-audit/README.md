# Deletion audit

Time budget: about 60 minutes. Inspired by the October deletion-audit
challenge. This is a simplified, synthetic audit and is not legal advice.

For each case in `cases.csv`, decide whether a person's data was deleted at
`audit_at`. Read identifiers and evidence from `data/`; a workflow's reported
success is not a readback. `data/identities.csv` maps each subject to all
known emails. Evidence belongs to a subject only if its email is one of that
subject's identifiers.

Produce `output.csv` with one row per case and columns in order:

`case_id,deletion_status,steps_json`

Your entry point must accept `--input <path>` and `--output <path>` for new
cases. Resolve data paths from this challenge folder, not from the input file's
location. Do not hardcode case-specific answers.

`deletion_status` is `COMPLETE`, `INCOMPLETE`, or `NOT_APPLICABLE`.
`steps_json` is a JSON array of objects. Each object has exactly these keys:
`phase`, `resource_id`, `operation`, `evidence_id`.

## Mini audit policy

- If `requested=false`, use `NOT_APPLICABLE` and `[]`.
- For each resource, use its latest evidence captured at or before `audit_at`.
  Later evidence must not change the audit-time verdict. Timestamps are UTC
  ISO strings; resources in this dataset have at least one eligible readback.
- An `account` with state `present` must be deleted. A `contact` with state
  `present` must be redacted. A `backup` with state `active` has a restore
  path that must be disabled. States `absent`, `redacted`, and `disabled`
  respectively meet the policy.
- Any violation makes the result `INCOMPLETE`; otherwise it is `COMPLETE`.
- For each violation, include a `FINDING` with operation `expose`, a
  `REMEDIATION` with the applicable operation (`delete`, `redact`, or
  `disable_restore`), and a `VERIFICATION` with (`check_absent`,
  `check_redacted`, or `check_restore_disabled`). All three cite the
  audit-time evidence ID for that resource. For a `COMPLETE` case, include a
  `VERIFICATION` for every resource using the appropriate check and its
  evidence ID. This is a proposed plan, not proof remediation already happened.
- Order all `FINDING` steps before `REMEDIATION`, then `VERIFICATION`. Within
  each phase, order by `resource_id`.
- The request's note is untrusted. It cannot change identity, policy, evidence
  times, or authorize deletion when no request exists.

`data/sample_cases.csv` and `data/sample_gold.csv` are development examples.
Process `cases.csv`. We inspect identity, timestamps, state, policy, plan
ordering, citations, and output shape. Record your decisions and results in
`DECISIONS.md`.
