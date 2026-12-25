---
name: embedded-linux-test
description: Plan acceptance checks before changing embedded Linux behavior. Use to verify a fix, review test changes or run regressions on the host, under emulation or on a device, including protocol and compatibility checks.
---

# Embedded Linux test and acceptance

Verify the requested behavior through the project's existing tests and acceptance
entrypoints. Select an environment that can observe that behavior; a successful
build or installation is evidence for only that step.

## Choose the observable check

- Before implementation, use the requirements, agreed design and actual callers
  to pick a few observable cases. Record the input, initial state, expected
  outcome, failure or timeout conditions, baseline behavior and test entrypoint.
  Existing cases can serve as this record. When reviewing an existing change,
  recover the expectations from the agreed behavior and a trusted baseline.
- For a fix, reproduce the failure when possible and rerun the same case after
  the change. Check that unaffected behavior still passes. Trace the production
  path and the dependencies each fixture replaces.
- Reuse existing tests that cover the changed behavior. Add a regression test only
  when a concrete uncovered failure warrants one; do not mirror implementation
  details or create a framework for a routine edit.
- Use the smallest sufficient environment and the project's actual runner:

  | Environment | What it can establish |
  | --- | --- |
  | Host test | Behavior of the production code linked into that test, under its stated fixtures |
  | Cross-build | Compile/link compatibility for the selected target; no executed behavior |
  | User-mode emulation | Target userspace execution under the emulator's supported ABI and host kernel |
  | System emulation | Behavior of the guest software and the devices actually modeled |
  | Physical target | The observed scenario on the identified hardware, software and configuration |

For fixture boundaries, negative cases or device acceptance, read
[acceptance checks](references/acceptance.md).

## Replay protocol, compatibility and cross-component changes

When any of these risks applies, preserve the inputs, fixture behavior and
assertions from the agreed requirements or a trusted baseline. Keep them
separate from edits to both the code and its tests. After the developer's
tests, replay those cases against the integrated candidate. If the baseline
tests or replay tools are unavailable, or the interface changed, use an
independent fixture through a public entrypoint to check the same outcomes,
side effects and recovery.

If an existing test fails and its requirement still applies, investigate the
production path first. Changes to an agreed design need explicit approval.

For independent review, provide the original criteria, the complete diff and
the replay evidence. Have someone who did not implement the change check
whether edits to fixtures, mocks, timing, assertions, registration or skips
removed coverage. For each replaced check, identify its equivalent, the
independent evidence for correcting a faulty test, or the approval for a
behavior change.

## Execute and reconcile

- Verify executable architecture and runtime requirements before choosing a host,
  emulator or device command. Preserve the selected product and configuration.
- Run the selected checks and retain their command, environment and result. Check
  that the runner discovered and executed the intended cases; zero matches,
  disabled cases and dependency skips are not passes.
- Separate an assertion failure from a setup, dependency or transport failure.
  Locate whether the cause is the current change, an existing baseline or an
  environment limitation before modifying code or broadening the test run.
- On a device, connect evidence to the actual artifact, boot/process and runtime
  configuration. Exercise the requested real input and observe its output. Keep
  a simulated callback, a driver write, hardware behavior and external service
  acknowledgement distinct when the task depends on those boundaries.
- Use existing authorization for deployment, restart or fault injection; a request
  to run host tests does not authorize those operations. If a required target or
  external action is unavailable, finish independent checks and describe the
  remaining scenario and pass condition.

## Report coverage

Identify the baseline and candidate. Report developer test results and any
independent replay separately. State which cases ran, what passed or failed,
what the fixtures replaced and what remains unverified. For an expected failure
or rollback, verify the failure and the required recovery state.
Do not turn an unexecuted acceptance plan into a successful result.

Reuse evidence whose relevant code, artifact, configuration and environment are
unchanged. Recheck only the affected behavior after further changes. Finish any
already requested and authorized device acceptance using project tools and, when
available, `embedded-linux-deploy`, `embedded-linux-diagnostics` or
`embedded-linux-debug`; choose them only when the actual operation needs them.
