# Financial-Sector Threat Intelligence Sources

A curated collection of threat intelligence sources for banks, fintechs, payment processors and other financial services organisations.

The collection covers sector-specific intelligence sharing, vulnerability intelligence, adversary tracking, malware intelligence and cyber fraud. Sources are categorised by their coverage, access requirements and applications in security operations.

It also examines how organisations can combine these sources according to their intelligence requirements, technology environments and operational capabilities.

## Financial-Sector Intelligence Sharing

Financial-sector sharing communities provide intelligence on threats, incidents and fraud patterns affecting other institutions, including information that may not be available through public reporting.

| Source | Access | Operational application |
|---|---|---|
| [FS-ISAC](https://www.fsisac.com/what-we-do/intelx/share/faq) | Membership | Threat actor activity, emerging campaigns, incident intelligence and indicators shared across financial institutions. Its Share platform supports STIX 2.1 and TAXII 2.1 for automated intelligence exchange. |
| [Swift ISAC](https://www.swift.com/myswift/customer-security-programme) | Swift customers | Threat intelligence affecting Swift-connected infrastructure and payment operations, including indicators of compromise, malware and attack techniques. Intelligence is also available through a MISP feed. |
| [Financial Sector Cyber Collaboration Centre (FSCCC)](https://www.fsisac.com/fsccc) | UK financial-sector membership | Intelligence sharing and coordinated incident response to threats affecting the UK financial sector and its operational resilience. |
| [Cyber Information and Intelligence Sharing Initiative (CIISI-EU)](https://www.ecb.europa.eu/press/pr/date/2020/html/ecb.pr200227_1~062992656b.en.html) | Participating European financial infrastructures and partner organisations | Intelligence sharing and coordinated cyber defence across payment systems, clearing houses, central banks and other critical financial infrastructures. |
| [UK Finance — Information & Intelligence](https://www.ukfinance.org.uk/our-expertise/economic-crime/information-intelligence) | Industry collaboration and eligible participants | Intelligence on fraud and financial crime, supporting investigations across financial institutions, law enforcement and government. |

These communities provide complementary coverage. FS-ISAC supports broader financial-sector threat intelligence, while Swift ISAC focuses on its payment messaging ecosystem. Regional initiatives provide additional context on threats affecting national and European financial infrastructures.

## Open-Source Intelligence

| Source | Intelligence coverage | Operational application |
|---|---|---|
| [CISA Known Exploited Vulnerabilities (KEV)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | Vulnerabilities known to have been exploited in the wild | Prioritise remediation and investigate potentially exposed systems. |
| [FIRST EPSS](https://www.first.org/epss/) | Probability of vulnerability exploitation within 30 days | Prioritise vulnerabilities where exploitation has not been confirmed. |
| [ENISA European Vulnerability Database (EUVD)](https://euvd.enisa.europa.eu/) | Vulnerability disclosures, exploitation information and remediation guidance | Assess exposure across infrastructure and technology suppliers. |
| [MITRE ATT&CK](https://attack.mitre.org/) | Threat actors, attack techniques and associated software | Map attack behaviours to detection requirements and assess detection coverage. |
| [URLhaus](https://urlhaus.abuse.ch/) | Malware distribution URLs | Investigate malware delivery and suspicious network connections. |
| [ThreatFox](https://threatfox.abuse.ch/) | Malware-associated indicators of compromise | Enrich security alerts and conduct retrospective threat hunting. |
| [MalwareBazaar](https://bazaar.abuse.ch/) | Malware samples, file hashes and metadata | Investigate suspicious files and develop malware detections. |
| [CIRCL and MISP Feeds](https://www.circl.lu/doc/misp/managing-feeds/) | Aggregated threat intelligence feeds | Import and correlate intelligence within MISP. |
| [OpenPhish](https://www.openphish.com/) | Phishing URLs and associated intelligence | Investigate credential harvesting and brand impersonation. |
| [PhishTank](https://phishtank.org/) | Community-verified phishing URLs | Investigate suspicious URLs. |
| [Shadowserver Foundation](https://www.shadowserver.org/what-we-do/network-reporting/) | Internet-facing exposures and malicious network activity | Identify vulnerable services and investigate network exposure. |
| [UK NCSC](https://www.ncsc.gov.uk/section/keep-up-to-date/threat-reports) | National threat reporting and security guidance | Assess threats affecting UK organisations and critical infrastructure. |

## Commercial Threat Intelligence

| Provider | Intelligence coverage | Operational application |
|---|---|---|
| [Visa Threat Intelligence](https://www.visa.com/en-us/products/visa-threat-intelligence) | Payment fraud, compromised card data, cybercrime and financial threats | Investigate threats affecting payment operations and identify emerging fraud patterns. |
| [Recorded Future](https://www.recordedfuture.com/products/threat-intelligence) | Threat actors, vulnerabilities, attack infrastructure and malware | Prioritise external threats, enrich security alerts and support threat hunting. |
| [Flashpoint](https://flashpoint.io/ignite/cyber-threat-intelligence/) | Underground communities, compromised credentials, payment card exposure and fraud | Investigate account takeover, data exposure and organised financial crime. |
| [Intel 471 — Verity471](https://www.intel471.com/platform/cyber-threat-intelligence) | Cybercriminal activity, adversary techniques, malware and emerging threats | Track financially motivated threat actors and identify attack preparation. |
| [Google Threat Intelligence](https://cloud.google.com/security/products/threat-intelligence) | Mandiant research, Google threat intelligence and VirusTotal data | Investigate indicators, analyse malware, track campaigns and develop detections. |
| [CrowdStrike Falcon Adversary Intelligence](https://www.crowdstrike.com/en-gb/platform/threat-intelligence/adversary-intelligence/) | Adversary profiles, attack techniques, vulnerabilities and underground activity | Support intelligence-led threat hunting and endpoint, identity and cloud investigations. |

## Source Selection

| Intelligence requirement | Primary sources |
|---|---|
| Threats affecting peer financial institutions | FS-ISAC, FSCCC, CIISI-EU |
| Payment infrastructure and financial fraud | Swift ISAC, Visa, UK Finance |
| Vulnerability prioritisation | CISA KEV, EPSS, EUVD |
| Adversary tracking and detection coverage | MITRE ATT&CK, Google Threat Intelligence, CrowdStrike, Recorded Future |
| Indicator enrichment and malware investigation | ThreatFox, URLhaus, MalwareBazaar, Google Threat Intelligence |
| Credential harvesting and brand impersonation | OpenPhish, PhishTank, Flashpoint |
| Compromised credentials and underground criminal activity | Flashpoint, Intel 471, Recorded Future |
| External attack surface monitoring | Shadowserver |

Source selection should be driven by priority intelligence requirements, existing security capabilities and the organisation's ability to act on the intelligence received.

## Recommended Source Combinations

### Small Fintech

- **CISA KEV and EPSS:** Vulnerability prioritisation.
- **MITRE ATT&CK:** Detection coverage.
- **ThreatFox, URLhaus and OpenPhish:** Indicator enrichment and threat hunting.
- **Shadowserver:** External attack surface monitoring.
- **FS-ISAC:** Financial-sector intelligence sharing, subject to eligibility and resources.

### Payment Processor

Build on the fintech baseline with:

- **Visa Threat Intelligence:** Payment fraud and compromised card data.
- **Swift ISAC:** Threats affecting Swift-connected operations, where applicable.
- **Flashpoint or Intel 471:** Compromised credentials, account takeover and criminal-market activity.

### Established Bank

Combine sector-sharing communities and selected open-source intelligence with:

- **Google Threat Intelligence, Recorded Future or CrowdStrike:** Broad adversary and campaign intelligence.
- **Flashpoint or Intel 471:** Specialist cybercrime and underground intelligence.
- **FSCCC or CIISI-EU:** Regional financial-sector collaboration, where eligible.
