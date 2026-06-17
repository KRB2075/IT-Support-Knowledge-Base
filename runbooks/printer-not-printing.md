# Runbook: Printer Not Printing

**Category:** Hardware & Peripherals · **Tier:** 1 · **Avg. resolution:** 10–20 min

---

## Scope

A user sends a job and nothing prints — network or USB printer on Windows.

## Symptoms

- Job sits in the queue and never completes
- "Printer offline" status
- Error or no response when printing

## Resolution — work from simplest to most involved

### 1. Physical checks (don't skip these)

- Powered on, no error lights, paper loaded, no paper jam.
- Cables seated (USB) or network cable / Wi-Fi connected (network printer).

### 2. Clear the print queue

A stuck job blocks everything behind it.
```powershell
# View the queue
Get-PrintJob -PrinterName "Floor2-HP"
# Clear all jobs
Get-PrintJob -PrinterName "Floor2-HP" | Remove-PrintJob
```
If a job won't clear, restart the spooler:
```powershell
Restart-Service -Name Spooler
```

### 3. Confirm the printer is online and the default

- Settings → Bluetooth & devices → Printers & scanners.
- "Use offline" should be unchecked; set the correct printer as default.

### 4. Network printer reachability

```powershell
Test-NetConnection 10.0.0.50 -Port 9100   # 9100 = raw printing port
```
If it fails, the printer is off the network — check its IP/Wi-Fi, power-cycle it.

### 5. Reinstall the printer / driver

If the queue is clear, spooler restarted, and printer reachable but still failing, remove and re-add the printer (this refreshes a corrupt driver):
```powershell
Remove-Printer -Name "Floor2-HP"
Add-Printer -ConnectionName "\\PrintServer\Floor2-HP"
```

## Escalation

- Printer hardware fault (mechanical error codes) → facilities/vendor.
- Print server issues affecting many users → systems team.

## Related

- Troubleshooting: [Methodology](../troubleshooting/methodology.md)
