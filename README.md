![Hassaan Shakeel. I investigate what attackers and AI agents leave behind.](banner.png)

**Cyber Security student** (BS Cyber Security, Air University, Multan Campus, Pakistan). Open to internships and junior roles in **DFIR, SOC and AI security**.

## AgentTrace: forensics for compromised AI agents

A hacked AI agent can give a false account of what it did. [AgentTrace](https://github.com/hassaanshakeel1/AgentTrace) checks that account against Windows logs, files and RAM, offline and without changing the evidence. I led the 3-person team and developed the tool, with Ahmad Ali (attacks) and Umm e Aiman (agent setup and lab).

<a href="https://github.com/hassaanshakeel1/AgentTrace"><img width="760" alt="AgentTrace case overview with sample data" src="https://raw.githubusercontent.com/hassaanshakeel1/AgentTrace/main/docs/images/case-overview.jpg"></a>

- **Tests the agent's claims.** In the synthetic sample case, the agent logged `whoami /all`, but Windows recorded no such process. Verdict: DISPROVED.
- **Recovers traces from real memory.** From the RAM of one attacked lab computer, it recovered entries of the test agent's own attack log and fully matched 3 of 5 known attacks. Checking claims also needs disk evidence, which this case did not have.
- **Measured, with its limits published.** 956 automated tests passed. On two public prompt datasets, the text rules raised no false alarms but found only 13 of 60 and 99 of 139 attacks (rules 2.4). [Accuracy report](https://github.com/hassaanshakeel1/AgentTrace/blob/main/docs/ACCURACY_REPORT.md).

## Other projects

- [PacketSentinel](https://github.com/hassaanshakeel1/Packet-Sentinel-Network-Sniffer): Windows packet sniffer with simple alerts for SYN and ICMP spikes (Python, Scapy)
- [Cyber-Watchdog](https://github.com/hassaanshakeel1/cyber-watchdog-omega): static file triage with entropy, indicators and an HTML report (C++, with Ahmad Ali)
- [Aegis Vault Pro](https://github.com/hassaanshakeel1/Aegis-Vault-Pro): offline password manager with an encrypted vault (Python)

## Skills

| Investigate | Detect | Build |
|---|---|---|
| Windows event logs, registry, RAM analysis with Volatility 3, timelines, evidence hashing | Detection rules, MITRE ATT&CK and ATLAS, prompt injection, OWASP Top 10 for LLMs | Python, C++, pytest, GitHub Actions |

## Experience and contact

- **Digital forensics internship**, NCCIA Multan
- **CTF Team Director**, Air University: organised 2 CTF events. I also play with team RootX.
- **Contact:** [linkedin.com/in/hyehassaan](https://www.linkedin.com/in/hyehassaan)
