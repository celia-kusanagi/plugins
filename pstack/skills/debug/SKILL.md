---
name: debug
description: Entry point for debugging. Classifies the problem from observable evidence, collects live evidence before any theory ships, and hands the run to /poteto-mode with the governing playbook picked. Use for /debug, "debug this", a crash, wrong output, a slow run, a regression, or an unknown failure.
disable-model-invocation: true
---

> _Lane-agent adaptation: read `docs/harness/lane-agents.md` at the pstack root before following this file. The owner's hard stops there override anything in it._

# Debug

/debug is the debugging entry point. It owns two things, the evidence-first rule and the classification. Everything else runs inside [`/poteto-mode`](../poteto-mode/SKILL.md) under the governing playbook, which /debug picks and records. /debug never duplicates playbook machinery.

## Live evidence first

For any runtime problem, the first move is collecting evidence from the system, before any hypothesis ships to the user. Reading source is not evidence. Source-only theory is how plausible, wrong fixes ship: rounds of code-read theorizing before anyone touches the live system is the failure this skill exists to prevent.

Pick the collection the symptom offers:

- A live, misbehaving process: logs, signals, a reproduction on the real surface, or instrumentation on the running process.
- A dead system: the artifacts it left, such as logs, journals, dumps, and exit records. The artifact is the evidence. Re-reading source is not the first move.
- Wrong output: the actual output beside the expected one, captured on the real path.
- Slowness: a measurement against a baseline.
- A regression: the last good and first bad states, from history.

A hypothesis may go to the user only after this collection has run, and the hypothesis names what it saw.

## Classify and record

Classify from what is observable, never from keywords in the report. Record the class and the route before anything else, with the same record discipline as the playbook gate. The first todolist item is `Debug class: <class>. Governing playbook: <name>`, and the reply or report names both.

| What is observable | Governing playbook |
| --- | --- |
| A live process crashing, spinning, leaking, or glitching | [runtime-forensics](../poteto-mode/playbooks/runtime-forensics.md) |
| A captured artifact, such as a trace, profile, heap snapshot, or spindump | [trace-forensics](../poteto-mode/playbooks/trace-forensics.md) |
| A reproducible defect or regression with a fix expected | [bug-fix](../poteto-mode/playbooks/bug-fix.md) |
| A measured slowness with no failing run | runtime-forensics on the live signal, or trace-forensics on a capture |
| An unknown failure, or a dead system with only questions | [investigation](../poteto-mode/playbooks/investigation.md) |

If nothing fits, record that statement the same way and proceed only with it on record, never silently. New evidence that breaks the classification is a normal step. Record the new class and re-route.

## Hand off

Invoke /poteto-mode with the governing playbook named. The classification record is the gate's pick, and the gate's enumeration and record rules still apply. Inside the run, the skills apply where each applies:

- [fix-root-causes](../principle-fix-root-causes/SKILL.md) once a mechanism is confirmed. Fix the first place the system went wrong, not where it surfaced.
- [tdd](../tdd/SKILL.md) when the defect has a cheap local test. Failing test first, fix on top.
- [explain-the-number](../principle-explain-the-number/SKILL.md) before trusting or reporting a measurement.
- [blast-radius](../blast-radius/SKILL.md) before a fix ships. What the same mechanism touches elsewhere, proven by running code.
- [interrogate](../interrogate/SKILL.md) when the surviving hypothesis or the fix needs a panel trying to break it.
- [prove-it-works](../principle-prove-it-works/SKILL.md) for verification. The real thing checked directly, never a proxy.

Rules:

- Evidence before theory. Every shipped claim names what it saw.
- Route on record. The class and the playbook are written down before the work starts.
- /debug classifies and hands off. It does not re-run the playbook's steps itself.
