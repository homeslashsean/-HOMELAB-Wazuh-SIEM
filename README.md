# Homelab SIEM: Wazuh on a Dedicated ThinkServer

A Wazuh 5.0 SIEM running in a VM on its own Proxmox host, a thrifted Lenovo ThinkServer TS140, sitting behind pfSense on the homelab's isolated segment. It collects and analyzes logs from the lab and from a Windows endpoint, and it's the foundation for the next phase: an internet-facing honeypot that ships its logs here.

Full write-up with reasoning, setup steps, troubleshooting, and hardening: [Homelab-Wazuh-SIEM-Dec-2026.pdf](Homelab-Wazuh-SIEM-Dec-2026.pdf)

## Why this project exists

Wazuh had been on the homelab's to-do list since the start, and I'd used it before in a university blue-team lab ([-UNI-Wazuh-SQLi-Detection](https://github.com/homeslashsean/-UNI-Wazuh-SQLi-Detection)). That lab was a one-off exercise on someone else's setup. This one is mine end to end: the hardware, the hypervisor, the deployment, the hardening, and the data. SOC and detection work is where a lot of junior security roles start, so I wanted real hands-on time collecting, tuning, and acting on security data rather than just reading about it.

## Why a separate host

The original plan was to run Wazuh on demand on the existing EliteDesk. I moved it to dedicated hardware instead, because a SIEM is only useful if it keeps running while the things it watches break, and Wazuh's indexer would have competed for the EliteDesk's 16GB with everything else. The TS140 adds ECC memory (sensible for a database that writes constantly), internal drive bays instead of a USB-attached disk, and room to grow to 32GB.

The SIEM sits on the pfSense segment rather than the household network, so lab traffic stays separated from household devices. The trade-off is a dependency on the EliteDesk: if pfSense goes down, the SIEM loses its network. That's acceptable for a homelab, and it's documented so it's a known weakness rather than a surprise.

## Architecture

```
TP-Link Archer -- household network
    |
EliteDesk (Proxmox) -- VM 102: pfSense
    |
TP-Link LS1005G switch -- lab segment
    |
    |-- Windows endpoint (Wazuh agent)
    |
    |-- ThinkServer TS140 (Proxmox, "siem")
          |-- VM 200: wazuh
                Ubuntu 24.04, Wazuh 5.0 all-in-one
                (manager, indexer, dashboard)
```

![SIEM node summary](screenshots/siem-summary.png)

## Provisioning

The Wazuh VM is created from Ubuntu's cloud image with cloud-init instead of clicking through an installer: a script I wrote sets the static address, user, guest agent, and first-boot updates, then snapshots the clean VM. It's sized to Wazuh's all-in-one guidance for under 25 agents (4 vCPU, 10GB RAM with ballooning disabled, 120GB disk with discard and SSD emulation so TRIM reaches the reused SSD).

## Hardening

Treated as a sensitive system from day one, since a SIEM holds a detailed record of everything it watches:

- Host firewall on the Wazuh VM with a default-deny policy. The dashboard is reachable only from my admin workstation, agent ports only from the lab segment, and the API and indexer only locally.
- Key-only SSH, password logins refused.
- The Proxmox host's web UI is restricted to approved admin sources and protected with 2FA, since whoever controls the hypervisor controls the VM.
- Not exposed to the internet in any direction. Remote log sources will connect in over Tailscale.
- Outbound traffic reviewed: Wazuh 5.0 pulls threat intelligence feeds and runs a daily version check, but security data stays local.

## First agent: a Windows endpoint

Enrolled a Windows desktop with Wazuh 5.0's new enrollment tokens. Within minutes, vulnerability detection flagged a medium-severity CVE in an outdated Nmap install. No fixed version existed, so the remediation was to remove it from Windows (I use Nmap on Linux anyway) rather than accept the risk.

![Vulnerability detection flagging Nmap](screenshots/vuln-dashboard.png)

I also baselined the machine against the CIS Windows 11 benchmark. A fresh install fails most of an enterprise benchmark, so rather than chasing the score I prioritized the controls that matter on a home endpoint: account lockout, firewall and SMBv1 verification, audit policies, and PowerShell script block logging, which also gives Wazuh much better visibility.

## First custom detection

Sysmon now runs on the Windows endpoint with the SwiftOnSecurity configuration, giving Wazuh process, network, and DNS telemetry.

The first custom rule detects PowerShell launched with an encoded command, a common way to hide what a script does (MITRE ATT&CK T1059.001). Wazuh 5.0 replaced its XML rules with Sigma-style YAML, so I wrote it in the new format, promoted it through the Draft, Test, and Custom stages, and attached it to a detector. I then ran a harmless encoded command, and the rule fired with high severity.

![Custom rule firing in Wazuh](screenshots/custom-rule-finding.png)

Known limitation: string matching in Wazuh 5.0.0 is case-sensitive, so the rule lists common spellings and won't catch every variation yet.

### Triaging a false positive

Minutes earlier, a built-in rule raised a high-severity finding: "Files searched for passwords." The PowerShell log showed a script running as SYSTEM that exported the local security policy, read the password history setting, and deleted its temporary file. No credentials were accessed.

Related findings from the same minute traced back to the Wazuh agent, which is consistent with its own configuration checks. I closed it as a false positive and left the rule active. If it keeps recurring, I'll exclude that specific script rather than disable the detection.

## Result

Wazuh 5.0 is running on dedicated hardware, hardened, and monitoring its first endpoint. It has already caught and helped remediate a real vulnerability on my own machine. Its first custom detection rule is live and tested.

## Planned next steps

- Tune recurring false positives and gaming noise
- Cowrie honeypot on a cloud VPS (never on the home network), shipping logs over Tailscale, with custom decoders and rules
- Suricata on pfSense, feeding network alerts into Wazuh
- pfSense egress rule allowing the Wazuh VM only the hosts it needs
- 30-day retention policy and scheduled VM backups to a separate disk

Part of the broader homelab. See [-HOMELAB-Overview](https://github.com/homeslashsean/-HOMELAB-Overview) for the rest.
