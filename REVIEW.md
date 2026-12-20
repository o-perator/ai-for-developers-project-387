# Code review criteria

Review the pull request diff against these criteria. Report only actionable
findings supported by the changed code; do not make or suggest cosmetic-only
changes.

## Correctness and regressions

- Look for bugs, incorrect assumptions, edge cases, and regressions in existing
  behavior.
- Check error handling, state transitions, and boundary conditions relevant to
  the change.
- Check that API and frontend/backend behavior remain consistent with the
  TypeSpec contract and documented product behavior.

## Security and privacy

- Look for authorization or input-validation gaps, unsafe handling of
  untrusted data, and accidental exposure of secrets or personal data.
- Check that errors and logs do not reveal sensitive information.

## Tests and maintainability

- Check whether meaningful tests cover the changed behavior and important edge
  cases; identify missing coverage when it could conceal a defect.
- Check consistency with nearby code and project conventions.
- Check that generated API artifacts are not edited manually and that source
  contracts, generated outputs, and implementations remain aligned.

## Performance and documentation

- Flag clear, material performance or resource-use regressions.
- Check whether user-facing behavior, API changes, or operational requirements
  need corresponding documentation updates.

## Reporting

- Report only issues introduced by this pull request.
- For each finding, explain the concrete failure or risk, its impact, and the
  relevant file and changed line. Use severity labels: **critical**, **high**,
  **medium**, or **low**.
- Do not report speculative concerns without evidence in the diff.
- If there are no actionable findings, post a brief PR comment stating that no
  findings were identified. This is an analysis-only review: do not edit files,
  run project code, commit, push, or attempt to fix findings.
