# Runbook: Password Reset & Account Lockout

**Category:** Accounts & Access · **Tier:** 1 · **Avg. resolution:** 5–10 min

---

## Scope

User cannot log in due to a forgotten password or a locked account. Covers Active Directory domain accounts on Windows workstations.

## Symptoms

- "The user name or password is incorrect."
- "Your account has been locked out."
- User reports repeated failed logins after a password change.

## Before you start — verify identity

Never reset a password without confirming the requester is who they say they are. Use your organization's identity-verification standard (employee ID, callback to a known number, manager confirmation, or in-person). Document the verification in the ticket.

## Resolution

### A. Account is locked (but password is known)

1. Confirm lockout in AD:
   ```powershell
   Search-ADAccount -LockedOut | Where-Object SamAccountName -eq "jsmith"
   ```
2. Unlock:
   ```powershell
   Unlock-ADAccount -Identity jsmith
   ```
3. Ask the user to wait ~1 minute, then log in. If it re-locks immediately, see "Recurring lockouts" below.

### B. Forgotten password

1. Reset and force change at next logon:
   ```powershell
   $pw = Read-Host "Temp password" -AsSecureString
   Set-ADAccountPassword -Identity jsmith -NewPassword $pw -Reset
   Set-ADUser -Identity jsmith -ChangePasswordAtLogon $true
   Unlock-ADAccount -Identity jsmith
   ```
2. Give the user the temporary password over a secure channel (not email if avoidable).
3. Confirm they can log in and set a new password meeting policy (14+ chars, complexity).

### C. Recurring lockouts (locks again right away)

A device is caching old credentials. Common culprits:

- Phone/tablet still using the old Wi-Fi/Exchange password
- A mapped drive or scheduled task running as the user
- A second logged-in session on another machine

Find the source:
```powershell
# On the DC, find which DC and machine recorded the bad logons (Event ID 4740 / 4625)
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 10 |
  Format-List TimeCreated, Message
```
Update or sign out the offending device, then reset once more.

## Escalation

- Lockouts originating from a server/service account → escalate to systems team (do not just unlock repeatedly).
- Possible compromised account (logons from unexpected locations) → escalate to security immediately, disable the account.

## Related

- SOP: [Employee onboarding](../sops/employee-onboarding.md)
- Troubleshooting: [Methodology](../troubleshooting/methodology.md)
