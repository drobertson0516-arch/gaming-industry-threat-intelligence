# Gaming Industry Threat Intelligence | Marsalek

**Analyst:** Daniela Robertson  
**Investigation Period:** December 11–14, 2026  
**Investigation Type:** Open-Source Intelligence (OSINT)

## Project Overview

An independent cyber threat intelligence investigation into the Marsalek Malware-as-a-Service (MaaS) campaign, which reportedly targeted gaming communities through malicious software disguised as gaming cheats, modifications, and utilities.

This project examines campaign activity, malicious indicators, adversary behavior, potential organizational risks, and defensive security strategies relevant to the gaming industry.

## Key Findings

- Investigated three indicators of compromise (IOCs) using passive VirusTotal queries.
- Analyzed reported credential theft, session cookie theft, persistence, and security control impairment.
- Examined the reported dual-hook infection involving Marsalek and PureLog infostealers.
- Mapped eight reported adversary behaviors to MITRE ATT&CK Enterprise techniques, including one provisional mapping.
- Evaluated primary and secondary intelligence sources and documented analytical confidence and intelligence gaps.
- Developed defensive recommendations for security operations, identity protection, incident response, and security awareness.

## IOC Analysis Results

| Indicator Type | Vendor Detections | Detection Rate |
|---|---:|---:|
| File Hash | 54/70 | 77.1% |
| Domain | 21/92 | 22.8% |
| Distribution URL | 13/93 | 14.0% |

Detection ratios represent historical observations and should not be interpreted as definitive measurements of threat severity.

## Project Deliverables

- [Threat Intelligence Report](Marsalek-Threat-Intelligence-Report.pdf)
- [IOC Tracker](Marsalek%20IOC%20Tracker.xlsx)
- [MITRE ATT&CK Mapping](mitre-attack-mapping.md)
- [Supporting Evidence](evidence/)
- [Intelligence Sources and References](references.md)

## Skills Demonstrated

- Cyber Threat Intelligence (CTI)
- Open-Source Intelligence (OSINT)
- IOC Collection and Enrichment
- Threat Actor and Campaign Profiling
- MITRE ATT&CK Mapping
- Intelligence Source Evaluation
- Analytical Confidence Assessment
- Defensive Security Recommendations
- Technical Report Writing

## Tools and Resources

- VirusTotal
- MITRE ATT&CK Enterprise
- McAfee Labs Threat Research
- CyberPress
- Microsoft Excel
- GitHub

## Investigation Scope and Limitations

This project uses publicly available threat intelligence and passive indicator analysis. No malware was downloaded or executed, and no malicious infrastructure was directly accessed.

Reported malware capabilities were not independently validated through reverse engineering. Secondary reporting was evaluated for source dependency rather than treated as independent corroboration.

This is an independent cybersecurity portfolio project and is not affiliated with any gaming company.

## Author

**Daniela Robertson**

CompTIA Security+ | ISC2 Certified in Cybersecurity | Microsoft Azure Fundamentals

[LinkedIn](https://www.linkedin.com/in/daniela-robertson-38194926a/) | [GitHub Portfolio](https://github.com/drobertson0516-arch)
