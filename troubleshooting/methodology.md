# The Troubleshooting Methodology

Tools and commands change; method doesn't. This is the structured approach behind every runbook in this repo. It mirrors the CompTIA A+ troubleshooting model and the way good technicians actually think.

---

## The 6 steps

### 1. Identify the problem
- Gather information: what exactly happens, what's the error text, who's affected?
- Ask: **what changed?** New software, update, password change, moved desk, new device.
- Reproduce it if you can. A problem you can reproduce is a problem you can fix.

### 2. Establish a theory (probable cause)
- Start with the **most likely / simplest** cause, not the most exotic.
- Question the obvious: is it plugged in, logged in, on the network?
- Narrow scope: one user or many? One app or all? One device or the floor?

### 3. Test the theory
- Test the single most likely cause first.
- If confirmed → move to a plan. If not → form a new theory or escalate.
- Change **one thing at a time** so you know what actually fixed it.

### 4. Establish a plan and implement the fix
- Consider impact before acting (will a reboot interrupt patient care?).
- Apply the fix; for risky changes, have a rollback in mind.

### 5. Verify full functionality
- Confirm the original symptom is gone **and** nothing else broke.
- Have the *user* confirm from their side.
- Apply preventive measures if the cause will recur.

### 6. Document
- Record the symptom, root cause, and resolution in the ticket.
- If it's a new pattern, write or update a runbook. Future-you and your teammates benefit.

---

## Useful framing tools

**Divide and conquer (OSI / layers).** For connectivity issues, test layer by layer — cable → IP → gateway → routing → DNS — and fix at the layer that first fails. (See [network-connectivity runbook](../runbooks/network-connectivity.md).)

**Scope questions.** "One vs. many" instantly separates a local fix from an infrastructure escalation:

| Affected | Likely level |
|----------|--------------|
| One user, one app | Account / app config |
| One device, everything | That machine (network, profile, hardware) |
| Many users, one app | The application / server |
| Many users, everything | Network / DNS / DHCP / infrastructure → escalate |

**Know when to escalate.** Escalating isn't failure — repeatedly band-aiding a root cause you can't address *is*. Escalate when the fix is outside your access, when many users are impacted by infrastructure, or when security may be involved.

---

## Healthcare context

In a clinical environment, weigh **patient-care impact** at step 4. A fix that requires rebooting a nursing-station PC mid-shift may need to wait or be coordinated. Communicate downtime, and prioritize systems that directly affect care (EHR, medication systems) over convenience issues.
