# SOP: New Employee IT Onboarding

**Owner:** IT · **Trigger:** HR submits a new-hire request · **Target completion:** by start date

---

## Purpose

Provision a new staff member with everything they need on day one, while following least-privilege and security standards. Consistent onboarding prevents the two classic failures: a new hire who can't work because access is missing, and over-provisioned accounts that become a security risk.

## Prerequisites (collect from HR)

- Full name, legal + preferred
- Department and job title
- Manager
- Start date
- Required systems/applications (from a role-to-access matrix)

## Checklist

### 1. Active Directory account
- [ ] Create account in the correct department `Users` OU (UPN = `firstinitial+lastname`)
- [ ] Populate title, department, manager
- [ ] Set temp password + **change at next logon**
- [ ] Add to the department security group (`SG-<Department>`) — access flows from the group, not per-user

### 2. Email & collaboration
- [ ] Create/enable mailbox
- [ ] Add to required distribution lists / shared mailboxes
- [ ] Add to relevant Teams/SharePoint sites

### 3. Hardware
- [ ] Assign workstation/laptop; record asset tag in inventory
- [ ] Join device to the domain and place its object in the dept `Computers` OU
- [ ] Confirm GPOs apply (`gpresult /r`)
- [ ] Issue peripherals (headset, badge, etc.)

### 4. Application access (per role matrix)
- [ ] EHR / clinical systems (clinical roles only, with appropriate access level)
- [ ] Department line-of-business apps
- [ ] Document the exact access granted in the ticket

### 5. Security & compliance
- [ ] Confirm MFA enrolled
- [ ] Assign security awareness / HIPAA training
- [ ] Verify the account is NOT a local admin unless role requires it (IT only)

### 6. Handoff
- [ ] Send manager the login details + first-day instructions (secure channel)
- [ ] Schedule a day-one check-in to confirm everything works

## Notes

- Use the role-to-access matrix as the source of truth — don't copy another user's permissions ("permission cloning" spreads access creep).
- Everything granted here should have a documented removal step in the offboarding SOP.

## Related

- Offboarding automation: https://github.com/KRB2075/PowerShell-Automation-Toolkit/blob/main/active-directory/Disable-OffboardedUser.ps1
- Runbook: [Password reset](../runbooks/password-reset.md)
