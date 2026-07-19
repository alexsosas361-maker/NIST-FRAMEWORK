# NIST-FRAMEWORK
Create a network incident report using the NIST CSF framework. Apply standards and best practices to analyze a security event, demonstrate a proactive defense, and improve stakeholder communication. Finish by adding this quality analysis to your professional cybersecurity portfolio.


# Cybersecurity Incident Analysis: DoS Attack Response Using the NIST CSF

## Incident Summary

Our organization — a multimedia company providing web design, graphic design, and social media marketing solutions to small businesses — experienced a Denial of Service (DoS) attack that disrupted internal network operations for approximately two hours.

**Attack vector:** A malicious actor exploited an unconfigured firewall to send a flood of ICMP ping packets into the network, saturating available bandwidth and network resources (an ICMP flood / "ping flood" attack).

**Impact:** Network services stopped responding. Internal users could not access network resources for the duration of the incident.

**Immediate response:** The incident management team blocked incoming ICMP traffic, took non-critical services offline, and restored critical services to stabilize operations.

**Root cause identified:** An unconfigured firewall failed to filter or rate-limit ICMP traffic, allowing the flood to reach internal network infrastructure unimpeded.

---

## 1. Identify

*Develop an organizational understanding of cybersecurity risk to systems, assets, data, and capabilities.*

- **Conduct a full firewall configuration audit** across all network entry points to identify other unconfigured or misconfigured rules that could expose the network to similar attacks.
- **Inventory all network assets and internet-facing services** to understand what could be targeted and which assets are most critical to business operations (asset management).
- **Assess ICMP traffic policies** organization-wide to determine baseline "normal" ICMP volume vs. what constitutes anomalous traffic.
- **Review access privileges** for network administration tools to confirm that only authorized personnel can modify firewall rules.
- **Perform a risk assessment** to formally document DoS/DDoS attacks as a known threat to the organization and evaluate the business impact of extended downtime (e.g., lost client work, missed deadlines, reputational damage for a client-facing agency).
- **Establish a risk register** that tracks this vulnerability class (unconfigured network devices) and assigns ownership for remediation.

---

## 2. Protect

*Implement safeguards to limit or contain the impact of a potential cybersecurity event.*

- **Firewall hardening:** Properly configure all firewalls with explicit rules — including the new rate-limiting rule for incoming ICMP packets — rather than relying on default or permissive configurations.
- **Source IP verification:** Enable spoofed-IP detection/verification on the firewall so forged source addresses (common in DoS attacks) are flagged or dropped.
- **Access control policies:** Restrict and log administrative access to network infrastructure (firewalls, routers) to reduce the risk of unauthorized configuration changes.
- **Employee security training:** Train IT and network staff on secure configuration baselines for network devices, and train general staff on recognizing and reporting suspicious network behavior.
- **Redundancy and load balancing:** Introduce redundant network paths or load balancing so that a flood targeting one point of entry doesn't take down the entire network.
- **Formal configuration management policy:** Require peer review/sign-off before any firewall or network device configuration change goes live, to prevent "unconfigured" devices from ever reaching production.

---

## 3. Detect

*Develop and implement activities to identify the occurrence of a cybersecurity event in a timely manner.*

- **Deploy network monitoring software** to continuously baseline normal traffic patterns and flag deviations (e.g., sudden spikes in ICMP volume) in real time.
- **Implement an IDS/IPS system** to automatically identify and filter suspicious ICMP traffic based on known attack signatures and behavioral characteristics.
- **Set up automated alerting** so the security team is notified within minutes (not hours) of anomalous traffic, rather than relying on users reporting outages.
- **Conduct regular penetration testing and vulnerability scans**, specifically testing firewall rate-limiting and rule configurations, to proactively catch gaps like the one exploited here.
- **Log aggregation and analysis (SIEM):** Centralize logs from firewalls, IDS/IPS, and network devices to correlate events faster during future incidents.

---

## 4. Respond

*Take action regarding a detected cybersecurity incident to contain and minimize impact.*

- **Formalize an Incident Response Plan (IRP)** specific to DoS/DDoS scenarios, defining clear roles, escalation paths, and communication protocols — codifying the ad hoc steps already taken (blocking ICMP, disabling non-critical services, restoring critical services).
- **Predefine containment playbooks**, e.g., automatic ICMP rate-limiting thresholds that trigger without waiting for manual intervention.
- **Communication plan:** Establish internal notification procedures (to employees) and external ones (to clients, if service was affected) so stakeholders are informed promptly and consistently.
- **Post-incident analysis:** Document root cause, timeline, and response effectiveness (as done here) to feed lessons learned back into the Identify and Protect functions.
- **Coordinate with any relevant third parties** (ISP, cloud provider) who may be able to help filter attack traffic upstream during a future large-scale DoS/DDoS event.

---

## 5. Recover

*Maintain plans for resilience and restore capabilities or services impaired during a cybersecurity incident.*

- **Restore and validate all non-critical services** that were taken offline during the incident, confirming they resume normal, secure operation.
- **Verify data and system integrity** post-incident to confirm the attack did not mask or enable a secondary compromise (DoS attacks are sometimes used as a diversion).
- **Update recovery documentation** with the actual downtime, response timeline, and remediation steps taken, to improve future recovery time objectives (RTO).
- **Communicate resolution** to affected internal teams and, if applicable, clients — including a summary of what happened and what was done to prevent recurrence.
- **Review and update business continuity / disaster recovery plans** to explicitly account for DoS attacks going forward.
- **Schedule a retrospective** with the incident management and security teams to formally close the loop and confirm all corrective actions (firewall rules, IDS/IPS, monitoring) are fully implemented and tested.

---

## Summary

| CSF Function | Key Action Taken / Recommended |
|---|---|
| Identify | Audit firewall configs, inventory assets, assess ICMP risk |
| Protect | Rate-limit ICMP, verify source IPs, harden firewall rules |
| Detect | Deploy monitoring software + IDS/IPS for anomalous traffic |
| Respond | Formalize DoS-specific incident response plan |
| Recover | Restore services, validate integrity, update continuity plans |
