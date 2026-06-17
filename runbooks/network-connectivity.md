# Runbook: No Network / No Internet

**Category:** Networking · **Tier:** 1–2 · **Avg. resolution:** 10–25 min

---

## Scope

A workstation has no network access, no internet, or "limited connectivity."

## Symptoms

- "No internet access" on the network icon
- Can't reach internal shares or the EHR
- Web pages won't load

## Resolution — follow the OSI ladder (bottom up)

### 1. Physical / Layer 1

- Ethernet cable seated at both ends; link light on the NIC/switch port.
- For Wi-Fi: correct SSID connected, airplane mode off.

### 2. Check the IP address (Layer 3)

```powershell
ipconfig /all
```
Interpret the address:

| Address seen | Meaning | Action |
|--------------|---------|--------|
| `169.254.x.x` (APIPA) | No DHCP lease | Renew lease (below); check DHCP server |
| `0.0.0.0` / none | Adapter down | Enable adapter, check driver/cable |
| Valid IP, wrong subnet | Wrong VLAN/static config | Correct config |
| Valid IP in range | IP is fine → go to DNS | — |

Renew the lease:
```powershell
ipconfig /release
ipconfig /renew
```

### 3. Test connectivity in stages

```powershell
Test-NetConnection 127.0.0.1        # stack alive
Test-NetConnection 10.0.0.1         # gateway reachable (local network OK)
Test-NetConnection 8.8.8.8          # internet reachable by IP (routing OK)
Test-NetConnection google.com       # DNS working (name resolution OK)
```
Where it first fails tells you the layer:
- Gateway fails → local network/switch/VLAN issue.
- 8.8.8.8 fails but gateway works → routing/firewall/upstream.
- Name fails but 8.8.8.8 works → **DNS problem**.

### 4. Fix DNS

```powershell
ipconfig /flushdns
Get-DnsClientServerAddress          # confirm correct DNS server (the DC, e.g. 10.0.0.10)
```
Correct the DNS server if wrong, then re-test name resolution.

### 5. Reset the stack (last resort on the client)

```powershell
netsh winsock reset
netsh int ip reset
ipconfig /release; ipconfig /renew
```
Reboot if prompted.

## Escalation

- Multiple users on the same switch/VLAN affected → network team (likely switch/uplink).
- DHCP scope exhausted or DNS server down → systems team.

## Related

- AD Home Lab troubleshooting (DNS/DHCP): https://github.com/KRB2075/Active-Directory-Home-Lab/tree/main/06-Troubleshooting
- Troubleshooting: [Methodology](../troubleshooting/methodology.md)
