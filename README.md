# Network Segmentation Lab: Limiting Lateral Movement from a Compromised IoT Host

A virtual lab that tests how much network segmentation limits an attacker who has taken over an IoT device. I attacked the same server from the same IoT host twice, once on a flat network and once on a segmented network, and compared the results.

Built for CS350A (Foundations of Cybersecurity) at Austin College, Fall 2026. The full write-up is an IEEE-format report: [Read the report (PDF)](report/Segmentation_Lab_Report.pdf)

## Question

If an IoT device on the network is compromised, does putting it in its own segment behind a firewall stop the attacker from reaching a server?

## Lab setup

| Machine | Role | Network |
|---|---|---|
| OPNsense 26.7 | Firewall and router | Connects all segments |
| Kali Linux | Attacker (the "compromised" IoT host) | IoT segment, 10.10.10.x |
| Ubuntu Server 26.04.1 LTS | Target server | Server segment, 10.10.30.10 |

Everything runs in VirtualBox on one machine, isolated from any real network.

![Lab topology](images/topology.png)

**Tools:** OPNsense, Nmap, Hydra, Kali Linux

## Method

1. **Flat network.** No rules between segments. From the Kali host I ran an Nmap scan of the server and a Hydra login attack against [service, e.g. SSH].
2. **Segmented network.** I added a firewall rule on OPNsense that blocks the IoT segment from reaching the server segment.
3. **Repeat.** I ran the same scan and attack again from the same host.
4. **Check normal traffic.** I confirmed that regular user traffic still worked after the rule was added.

## Results

| Test | Flat network | Segmented network |
|---|---|---|
| Nmap scan of the server | [open ports found] | [blocked / no response] |
| Hydra login attack | [result] | [blocked] |
| Packets blocked by the firewall | n/a | about 7,200 |
| Normal user traffic | Worked | Worked |

![Results](images/results.png)

## Key findings

- **Segmentation worked for the server.** With the block rule in place, the IoT host could no longer reach the server.
- **Unexpected finding:** the firewall's own web page was still reachable from the IoT segment (it returned HTTP 403, so the page was exposed but login was not possible from there). Segmenting devices is not enough if the firewall's management interface is still reachable from them.
- **Normal traffic was not affected.** The rule blocked the attack path without breaking regular use.

## Limitations

- Small virtual lab with one attacker and one target, so results may not scale to a real network.
- Only two attack tools (Nmap and Hydra) were tested.
- The "IoT device" is a Kali VM, not real IoT hardware.

## What I would do next

- Restrict firewall management access to a dedicated management network.
- Add logging and alerts on blocked traffic.
- Add an intrusion detection tool such as Suricata.
- Test with real IoT hardware and more segments.

## Responsible use

This lab was built and tested only in isolated virtual machines I own. Do not run these tools against systems you do not have permission to test.

## Author

Matthew Leeworthy, Computer Science, Austin College
[LinkedIn](https://linkedin.com/in/yourname)
