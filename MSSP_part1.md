# MSSP SOC Lab – Part 1: Host, virtual networks and firewall

**Date:** 21 December 2026
**Scope of this part:** from host preparation to a finished, backed-up firewall. No SOC software is installed yet.
**Status:** ✅ Firewall complete and backed up. ⏭ Wazuh VM created, Ubuntu not yet installed.

---

## 1. Summary

A single Windows 11 PC now hosts an isolated, multi-tenant lab network for an MSSP-style SOC:

- **Five Hyper-V virtual switches**: one uplink to the home network, one SOC network and three private networks (Tenant A, Tenant B, Attack).
- **An OPNsense 26.7 firewall VM** that routes between them. By default it blocks everything, then allows only:
  - agent traffic to the SOC servers,
  - DNS, time and ping to the firewall itself,
  - outbound web access.
- **Fixed address ranges**, firewall aliases and per-network rules are configured and applied. A configuration backup has been saved.

![Network as built](images/fig01-network-as-built.png)
*Figure 1 – Network as built at the end of Part 1.*

---

## 2. Lab goals and design decisions

| Topic | Decision |
|---|---|
| Purpose | Learn and test how an MSSP SOC works with several separated customers ("tenants") |
| Software | Open source: OPNsense, Wazuh, Velociraptor, DFIR-IRIS, Shuffle; AI agents (Ollama) later as phase 2 |
| Response actions | **None.** The SOC only detects, investigates and reports. Velociraptor is used for visibility only (read-only roles) |
| Firewall | **Kept.** It is needed to route between the Hyper-V networks, to enforce tenant separation, and to keep the attack network away from the home network. A no-firewall option (single network with Windows NAT) was considered and rejected |
| Time zone | Servers on **UTC**; Windows VMs may use Tashkent (UTC+5, no daylight saving); dashboards will display Asia/Tashkent |
| Direction of connections | Agents in tenant networks connect **out** to the SOC; nothing connects from the SOC into a tenant |
| Endpoints | **One endpoint per tenant**: a Linux endpoint (Ubuntu Server 24.04) in Tenant A and a Windows 11 endpoint in Tenant B. That is enough to prove tenant separation, per-tenant data and Linux and Windows telemetry. Trade-off: there is no Active Directory domain, so identity and domain attacks are out of scope |
| Attack simulation | **Kali** (ATTACK network) attacks the Linux endpoint in Tenant A over the network. **Atomic Red Team** runs on the Windows endpoint in Tenant B and simulates attacker activity on the machine itself. It is downloaded inside the VM over HTTPS, and Defender stays on with `C:\AtomicRedTeam` excluded. Tenant B stays unreachable from the ATTACK network, and the tenants cannot reach each other |

---

## 3. Host machine

| Component | Value |
|---|---|
| CPU | Intel Core i7-14700K (20 cores / 28 threads) |
| RAM | 64 GB |
| GPU | NVIDIA RTX 4060 8 GB (reserved for local AI in phase 2) |
| Board | Gigabyte Z790 EAGLE AX |
| Disk C: | Samsung 980 PRO 1 TB NVMe, about 440 GB free at start: **all VMs** (`C:\LabVMs`) |
| Disk D: | Toshiba 2 TB **HDD** (confirmed in Task Manager): ISOs (`D:\iso\OS`) and backups (`D:\lab backups`) |
| OS | Windows 11 Pro, Insider build 26300, kept by owner's choice |
| Hypervisor | Hyper-V. Default VM and disk folder: `C:\LabVMs` |

**Note:** no second NVMe is installed, so VMs share C: with Windows. Keep at least about 100 GB free on C:. VMs can be moved to a new NVMe later with Hyper-V's *Move* wizard.

---

## 4. Network design

### 4.1 Virtual switches

| Switch | Type | Purpose |
|---|---|---|
| WAN | External (Realtek Gaming 2.5GbE, shared with host) | Firewall uplink to home router and internet |
| MSSP-CORE | Internal (host has an address here) | SOC servers; admin access from the host browser |
| TENANT-A | Private | Customer A |
| TENANT-B | Private | Customer B |
| ATTACK | Private | Attack simulation (Kali) |

![Hyper-V virtual switches](images/fig02-hyperv-virtual-switches.png)
*Figure 2 – The five lab switches (plus Windows' own Default Switch, unused).*

### 4.2 IP plan

| Network | Subnet | Firewall (gateway) | Planned hosts |
|---|---|---|---|
| Home / WAN | 172.16.121.0/24 | 172.16.121.32 (DHCP); home router .254 | host .45 |
| MSSP-CORE | 10.60.0.0/24 | 10.60.0.1 | host .250, Wazuh .10, Velociraptor .11, IRIS + Shuffle .12 |
| TENANT-A | 10.10.10.0/24 | 10.10.10.1 | Linux endpoint .20 (Ubuntu Server 24.04) |
| TENANT-B | 10.20.20.0/24 | 10.20.20.1 | Windows endpoint .20 (Windows 11) |
| ATTACK | 10.99.0.0/24 | 10.99.0.1 | Kali .10 |

All lab ranges are separate from the home network, so there are no address conflicts.

### 4.3 Host address on MSSP-CORE

The host's `vEthernet (MSSP-CORE)` adapter was given **10.60.0.250/24**, with **no gateway and no DNS**, so the host's own internet traffic never goes through the lab.

![ipconfig verification](images/fig03-host-ipconfig.png)
*Figure 3 – ipconfig: MSSP-CORE 10.60.0.250, WAN 172.16.121.45 with home gateway .254.*

---

## 5. Firewall build log (OPNsense 26.7)

### 5.1 Virtual machine

| Setting | Value |
|---|---|
| Generation | 2, Secure Boot **disabled** |
| CPU / RAM | 2 vCPU / 2048 MB fixed (3072 MB during installation only, see 5.2) |
| Disk | Dynamically expanding VHDX in `C:\LabVMs` |
| Network adapters (in order) | WAN, MSSP-CORE, TENANT-A, TENANT-B, ATTACK |
| Automatic checkpoints | Turned off |

![OPNsense VM settings](images/fig04-opnsense-vm-settings.png)
*Figure 4 – Five network adapters in the planned order. Adapter order decides OPNsense port names hn0–hn4.*

### 5.2 Installation

- **Login:** `installer` / `opnsense`, then **Install (UFS)**.
- **Memory warning:** with 1 GB RAM the installer warned that copying the live system needs at least 3000 MB. Installation was stopped, RAM was raised to **3072 MB** for the install, then lowered to **2048 MB** for normal running.
- **Root password:** this installer version did not ask for one. It was set afterwards from the console menu, **option 3 (Reset the root password)**.
- **Installer disc:** removed from the VM (DVD drive set to *None*) so the system boots from disk.

![Installer RAM warning](images/fig05-installer-ram-warning.png)
*Figure 5 – Installer refuses to copy the live image with only 1024 MB RAM.*

### 5.3 Hyper-V automatic checkpoint issue

On the next start, Hyper-V asked whether to revert to an **automatic checkpoint** taken before the installation. **Continue** was chosen; *Revert* would have undone the install. The checkpoint was then deleted while the VM was running. OPNsense logged a harmless disk notice ("UNIT ATTENTION … changed operating definition, retrying") while Hyper-V merged the disk. A reboot confirmed the disk was healthy.

**Lesson:** turn off automatic checkpoints on every lab VM, and delete checkpoints only while the VM is **off**.

![Automatic checkpoint prompt](images/fig06-automatic-checkpoint-prompt.png)
*Figure 6 – Hyper-V automatic checkpoint prompt. Continue was the correct choice.*

### 5.4 Interface assignment (console option 1 and option 2)

The live installer had guessed the ports backwards (LAN = hn0, WAN = hn1). They were reassigned to match the adapter order; the consecutive MAC addresses ending :01–:05 confirm that order.

| Port | Interface | Address |
|---|---|---|
| hn0 | WAN | DHCP: 172.16.121.32/24 |
| hn1 | LAN (MSSP-CORE) | 10.60.0.1/24, no DHCP server, no IPv6 |
| hn2 | TENANT_A | 10.10.10.1/24 |
| hn3 | TENANT_B | 10.20.20.1/24 |
| hn4 | ATTACK | 10.99.0.1/24 |

![Assign interfaces](images/fig07-assign-interfaces.png)
*Figure 7 – Interface list with consecutive MAC addresses; WAN set to hn0.*

![Console addresses](images/fig08-console-addresses.png)
*Figure 8 – Console after setup: LAN 10.60.0.1/24, WAN 172.16.121.32/24 from the home router.*

The web interface was reachable from the host at **https://10.60.0.1**.

![Web login](images/fig09-web-login-from-host.png)
*Figure 9 – OPNsense login page opened from the host browser.*

### 5.5 Setup wizard

| Page | Settings |
|---|---|
| General | Hostname `fw-lab`, domain `lab.local`, timezone **Etc/UTC**, DNS **1.1.1.1** and **9.9.9.9**, *Override DNS* **off**, Unbound resolver **on** |
| WAN | DHCP; **Block RFC1918 private networks** and **Block bogon networks** **on** (prevents devices on the home network from opening connections into the lab) |
| LAN | 10.60.0.1/24, DHCP server **off** |
| Deployment type | Defaults kept |

![Wizard WAN page](images/fig10-wizard-wan.png)
*Figure 10 – WAN page: DHCP with private and bogon networks blocked.*

### 5.6 Tenant interfaces

OPT1, OPT2 and OPT3 were enabled, renamed and given static addresses, **without** an upstream gateway. **Issue:** the first overview still showed no addresses, because the changes had been saved but not applied. Clicking **Apply changes** on each interface fixed it.

![Interfaces overview](images/fig11-interfaces-overview.png)
*Figure 11 – All five interfaces up with their addresses and routes.*

### 5.7 Aliases

| Alias | Type | Content |
|---|---|---|
| WAZUH_SRV | Host | 10.60.0.10 |
| VELO_SRV | Host | 10.60.0.11 |
| WAZUH_PORTS | Port | 1514, 1515 |
| WEB_PORTS | Port | 80, 443 |
| PRIVATE_NETS | Network | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |
| LAB_TENANTS | Network | 10.10.10.0/24, 10.20.20.0/24, 10.99.0.0/24 (created for later use; not used by any rule yet) |

![Aliases](images/fig12-aliases.png)
*Figure 12 – The six aliases next to OPNsense's built-in aliases.*

### 5.8 Firewall rules

OPNsense 26.7 shows all rules on **one page** with an interface filter, not one page per interface as in older versions. Every rule below is: action **Pass**, direction **In**, **IPv4**, **Quick** on, source port **any**, gateway **None**. Anything not listed is blocked.

![Rule form example](images/fig13-rule-form-example.png)
*Figure 13 – Example rule form ("Wazuh agents"). Ports go in **Destination Port**; Source Port stays "any".*

**TENANT_A** (TENANT_B is identical, with TENANT_B in place of TENANT_A)

| # | Description | Protocol | Source | Destination | Port |
|---|---|---|---|---|---|
| 1 | Wazuh agents | TCP | TENANT_A network | WAZUH_SRV | WAZUH_PORTS |
| 2 | Velociraptor clients | TCP | TENANT_A network | VELO_SRV | 8000 |
| 3 | DNS to firewall | TCP/UDP | TENANT_A network | TENANT_A address | 53 |
| 4 | Time from firewall | UDP | TENANT_A network | TENANT_A address | 123 (NTP) |
| 5 | Ping gateway | ICMP | TENANT_A network | TENANT_A address | – |
| 6 | Internet web only | TCP | TENANT_A network | **! PRIVATE_NETS** (inverted) | WEB_PORTS |

![TENANT_A rules](images/fig14-rules-tenant-a.png)
*Figure 14 – TENANT_A rules.*

![TENANT_B rules](images/fig15-rules-tenant-b.png)
*Figure 15 – TENANT_B rules, cloned from TENANT_A.*

**LAN (MSSP-CORE)**

| Description | Protocol | Destination | Port |
|---|---|---|---|
| LAN to internet only (edited default rule) | any | **! PRIVATE_NETS** | any |
| Default allow LAN IPv6 to any | – | – | **disabled** |
| DNS to firewall | TCP/UDP | LAN address | 53 |
| Time from firewall | UDP | LAN address | 123 |
| Ping gateway | ICMP | LAN address | – |

OPNsense's automatic anti-lockout rule keeps web access to the firewall from the LAN.

![LAN rules](images/fig16-rules-lan.png)
*Figure 16 – LAN rules: internet only, IPv6 disabled, firewall services.*

**ATTACK**

| Description | Protocol | Destination | Port |
|---|---|---|---|
| DNS to firewall | TCP/UDP | ATTACK address | 53 |
| Ping gateway | ICMP | ATTACK address | – |
| Internet web only | TCP | **! PRIVATE_NETS** | WEB_PORTS |
| Attack tests into Tenant A | any | TENANT_A network | any |

**Issue found and fixed:** when the rules were cloned, "Internet web only" on ATTACK ended up pointing at **! ATTACK address** instead of **! PRIVATE_NETS**. That would have let Kali reach Tenant B, the SOC servers and the home network on ports 80/443. It was corrected before testing.

![ATTACK rules before fix](images/fig17-rules-attack-before-fix.png)
*Figure 17 – Before: wrong destination "! ATTACK address".*

![ATTACK rules after fix](images/fig18-rules-attack-fixed.png)
*Figure 18 – After: "! PRIVATE_NETS", applied.*

**Resulting policy**

| From | Allowed | Blocked |
|---|---|---|
| TENANT_A / TENANT_B | Wazuh 1514–1515, Velociraptor 8000, firewall DNS/NTP/ping, internet 80/443 | the other tenant, other SOC ports, home network |
| MSSP-CORE | internet, firewall DNS/NTP/ping | tenants, home network |
| ATTACK | everything into Tenant A, firewall DNS/ping, internet 80/443 | Tenant B, SOC servers, home network |
| WAN (inbound) | nothing | everything, including private and bogon sources |

The Tenant A endpoint cannot open connections back to Kali. If reverse-shell exercises are needed later, one extra rule on TENANT_A will be required.

### 5.9 Backup

The configuration was exported via **System → Configuration → Backups → Download configuration**, with RRD graph data excluded and the file not encrypted. It was saved as `D:\lab backups\config-fw-lab.lab.local-20261221122334.xml` (73 KB). The file contains the firewall's settings and a hashed root password, so keep it private.

![Backup file](images/fig19-config-backup-file.png)
*Figure 19 – Backup file on D:.*

---

## 6. Issues and lessons learned

| # | Issue | Fix / lesson |
|---|---|---|
| 1 | The 2 TB disk was assumed to be a new NVMe | It is the existing HDD. VMs on C:, ISOs and backups on D: |
| 2 | OPNsense installer warned about 1 GB RAM | 3072 MB during install, 2048 MB afterwards |
| 3 | VM booted from the installer disc again | Eject the DVD after installing; check that "live mode" is gone |
| 4 | No root-password prompt during install | Set it with console option 3 |
| 5 | Hyper-V automatic checkpoint prompt; disk notice after deleting the checkpoint while running | Choose *Continue*; turn off automatic checkpoints; delete checkpoints only with the VM off |
| 6 | Ports assigned backwards by the live installer | Reassigned: hn0 = WAN, hn1 = LAN, hn2–hn4 = tenants |
| 7 | Tenant interfaces showed no address | Changes were saved but not applied; click **Apply changes** |
| 8 | Rule screen differs from older guides | OPNsense 26.7 uses one rules page with an interface filter |
| 9 | Wrong destination on ATTACK internet rule | Fixed to ! PRIVATE_NETS before any traffic test |

---

## 7. Verification status

| Item | Status |
|---|---|
| Switches, host address, firewall interfaces and addresses | ✅ Verified (screenshots) |
| Firewall web access from host | ✅ Verified |
| Rules configured and applied on all four networks | ✅ Verified (rule lists) |
| Rules tested with real traffic | ⏳ **Not yet.** No tenant or SOC VMs exist yet |
| NTP service answering on tenant interfaces | ⏳ Not yet checked |

**Tests to run once the VMs exist:**
1. Both endpoints can reach Wazuh on 1514/1515 and Velociraptor on 8000.
2. The Linux endpoint (Tenant A) **cannot** reach the Windows endpoint (Tenant B), and the reverse; neither can reach 172.16.121.0/24.
3. MSSP-CORE **cannot** open connections into tenants.
4. Kali reaches the Linux endpoint (Tenant A) only, not Tenant B, the SOC servers or the home network.
5. Both endpoints resolve DNS and sync time via their gateway.

---

## 8. Next steps (Part 2)

The Wazuh VM has already been created. Its size was chosen by the owner and meets Wazuh's small-lab minimum:

| Setting | Value |
|---|---|
| Name | WAZUH |
| Generation | 2; Secure Boot on, template **Microsoft UEFI Certificate Authority** |
| CPU / RAM / disk | 6 vCPU / 8192 MB / 100 GB |
| Network | MSSP-CORE (planned address 10.60.0.10) |
| Checkpoints / stop action | Automatic checkpoints **off**; Automatic Stop Action **Shut down the guest OS** ✅ |

![Wazuh VM settings](images/fig20-wazuh-vm-settings.png)
*Figure 20 – Wazuh VM settings before the first start.*

**Updated RAM budget (core lab):**

| Item | RAM |
|---|---|
| Host reserve | 10 GB |
| OPNsense | 2 GB |
| Wazuh | 8 GB |
| Velociraptor | 2 GB |
| IRIS + Shuffle | 8 GB |
| Tenant A Linux endpoint | 2 GB |
| Tenant B Windows endpoint | 4 GB |
| **Core lab total** | **about 36 GB** |
| Kali, on demand | +4 GB |

Part 2 will cover:
1. Install Ubuntu Server 24.04 on WAZUH with static address 10.60.0.10, gateway and DNS 10.60.0.1, time zone UTC.
2. Install Wazuh as an all-in-one server (manager, indexer, dashboard); set the dashboard to Asia/Tashkent time.
3. Build the two endpoints:
   - **Tenant A:** Ubuntu Server 24.04 at 10.10.10.20, with Wazuh agent and Velociraptor client.
   - **Tenant B:** Windows 11 at 10.20.20.20, with Wazuh agent, Sysmon and Velociraptor client.
   - Then run the firewall tests listed in section 7.
4. Velociraptor server with read-only roles, then DFIR-IRIS and Shuffle (alert to case only).
