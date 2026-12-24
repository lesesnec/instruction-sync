# Instruction Sync: keep work instructions up to date when the floor changes

*Product brief · Christiane Lesesne · December 2026 · Concept work for manufacturing execution software (MES).*

**One line:** when a machine or process changes, find every work instruction it affects, draft the updated steps with AI, and release them only after an engineer approves, so the floor never keeps working from the old version.

## 1. Problem

When new machines or processes come in, instructions have to be updated, sometimes rewritten. It's slow when several processes change at once, and updates still have to meet quality and safety rules. Separately, fixes don't hold when the instructions behind them aren't updated or released.

**Evidence so far (thin):**
- New interview, software engineer at an aerospace manufacturer (word for word): "When new machines or processes were introduced, we had to update them. Sometimes we had to rewrite sections or create completely new instructions." "It could be quite time-consuming, especially when several processes changed at once." Their slowest step overall was connecting the machines (2 to 4 weeks).
- Earlier Containment interviews (paraphrased): interviewee 2, unit fixed but assembly instructions not updated; interviewee 4, new instruction not released and the old one used.

## 2. Users

| User | Need |
|---|---|
| **Manufacturing or quality engineer (primary)** | Update every affected instruction quickly and correctly, within quality rules |
| Technician on the floor | Only ever see the current, approved version, with what changed marked |
| Quality lead | Know who approved what, when and why |

## 3. Needs and how evidence stands

| Need | Heard from | Evidence |
|---|---|---|
| Update several instructions at once | New interview | Thin (1 person) |
| Keep to quality and safety rules | New interview | Thin (1 person) |
| Make sure the floor stops using the old version | Earlier interviewees 2, 4 | Some (2 people) |
| Add no extra admin | Earlier interviewees 2, 5 | Some (2 people) |

## 4. Solution

Try the working prototype: [instruction_sync.html](instruction_sync.html) (sample data only).

1. **Detect.** The engineer logs what changed (values replaced, plus a description). Every current instruction is checked for affected steps.
2. **Draft.** AI rewrites only the affected steps, using only facts from the change, and says why each changed. Without AI, the draft swaps old values for new ones.
3. **Approve.** Each step is accepted, edited or rejected. Release needs every step decided and a named approver. Releasing creates a new version and retires the old one; the floor view shows only the current version, with changes marked.

**Not in v1:** images and tables in instructions, links to the machine itself, automatic detection of changes from engineering change orders.

## 5. Metrics

| Type | Metric |
|---|---|
| North star | Time from a change being logged to the updated instructions released |
| Quality | Share of AI-drafted steps accepted without edits; share rejected |
| Outcome | Builds run on an out-of-date instruction (target: zero) |
| Guardrail | Quality escapes traced to an updated instruction (must not rise) |

## 6. Risks

- **Export control and confidentiality.** Aerospace instructions can be ITAR-controlled or confidential. AI drafting must run inside the boundary the customer already trusts, or be switched off. The prototype warns people to use made-up text only.
- **Wrong steps are worse than slow steps.** A wrong torque value is a quality escape. Every draft shows before and after and needs an engineer's accept.
- **Evidence is thin.** One new interview. The next interviews should ask: "When a process changes, how do your instructions get updated, and how long does it take?"
