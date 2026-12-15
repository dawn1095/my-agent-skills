# Project Audit Report

> Report status: Draft / Final  
> Verdict: PASS / CONDITIONAL PASS / FAIL / INDETERMINATE  
> Audit date: YYYY-MM-DD  
> Project: `<name>`  
> Revision: `<commit SHA or unknown>`  
> Auditor: `<agent/tool and version, if available>`

## 1. Executive summary

- **Verdict:**
- **Overall assessment:**
- **Hard-gate status:**
- **Confirmed findings:** P0: 0 · P1: 0 · P2: 0 · P3: 0
- **Potential risks:**
- **Main limitations:**

## 2. Scope and project profile

| Item | Details |
|---|---|
| Project purpose | |
| Project type | |
| Languages/frameworks | |
| Runtime/dependencies | |
| Target OS/hardware | |
| Audited revision | |
| Working tree status | |
| Included scope | |
| Excluded scope | |

## 3. Quality assessment

| Dimension | Status | Score (if used) | Evidence / notes |
|---|---|---:|---|
| Functional correctness | Assessed / Partial / N/A | | |
| Reliability and stability | Assessed / Partial / N/A | | |
| Security and privacy | Assessed / Partial / N/A | | |
| Performance | Assessed / Partial / N/A | | |
| Architecture | Assessed / Partial / N/A | | |
| UX and interaction | Assessed / Partial / N/A | | |
| Resource efficiency | Assessed / Partial / N/A | | |
| Compatibility and portability | Assessed / Partial / N/A | | |
| Maintainability and extensibility | Assessed / Partial / N/A | | |
| Test quality | Assessed / Partial / N/A | | |
| Build, deployment, and operations | Assessed / Partial / N/A | | |
| Documentation and governance | Assessed / Partial / N/A | | |

If scoring is used, explain the weighting, N/A handling, evidence gaps, and why the score does not override hard gates.

## 4. Release gates

| Gate | Result | Evidence |
|---|---|---|
| No unresolved P0 | Pass / Fail / Unknown | |
| No unresolved core-impacting P1 | Pass / Fail / Unknown | |
| No confirmed severe security/data/privacy failure | Pass / Fail / Unknown | |
| Critical requirements satisfied | Pass / Fail / Unknown | |
| Essential verification adequate | Pass / Fail / Unknown | |

## 5. Findings

Order findings by severity, then practical remediation priority.

### [ID] Finding title

- **Dimension:**
- **Severity:** P0 / P1 / P2 / P3 / Risk
- **Status:** Confirmed / Potential / Recommendation / Not reproducible
- **Location:** `path/to/file.ext:line-line`
- **Evidence:**
- **Trigger / preconditions:**
- **Impact:**
- **Recommendation:**
- **Verification:**

Repeat for each finding.

## 6. Verification performed

| Check | Command/tool | Environment | Result | Notes |
|---|---|---|---|---|
| | | | Passed / Failed / Blocked / Skipped | |

Include relevant test counts, failures, warnings, build results, and measured performance/resource data. Do not report checks that were not executed.

## 7. Checks not performed or limited

| Check | Status | Reason / risk introduced |
|---|---|---|
| | Not run / Blocked / Partial | |

## 8. Technology-specific audit results

Record only the profiles applicable to this project. Mark checks as passed, failed, partial, not run, or not applicable, and include evidence.

### Python
- Python/runtime versions and packaging:
- Type checking and static analysis:
- Async/thread/process lifecycle:
- Dependency and Python-specific security:
- Python tests and results:

### PySide6 / Qt
- GUI-thread and event-loop behavior:
- QObject/QThread lifecycle:
- Signals/slots and Model/View correctness:
- UI responsiveness, accessibility, and DPI:
- Device integration and resource cleanup:
- Packaged application validation:

### CLI
- Command/argument contract and help:
- Exit codes and stdout/stderr:
- TTY and non-interactive behavior:
- Shell/path safety and destructive-operation safeguards:
- Signals, cancellation, and subprocess lifecycle:
- Automation, composability, and cross-platform behavior:

## 9. Prioritized remediation plan

| Priority | Finding IDs | Recommended action | Expected outcome |
|---|---|---|---|
| Immediate | | | |
| Next | | | |
| Later | | | |

## 10. Audit environment and tools

- OS/version:
- Hardware/runtime:
- Relevant tool versions:
- Test configuration:
- Network/device/database access:
- Other assumptions:

## 11. Scope integrity

- Project files modified: Yes / No
- Files changed (if any):
- Existing user changes preserved: Yes / No / Unknown
- Report output location:
- Additional notes:
