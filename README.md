# cyberrisk

# KEV × MITRE ATT&CK Analysis

Analysis of CISA's Known Exploited Vulnerabilities (KEV) catalog mapped to the 
MITRE ATT&CK framework to identify real-world attacker behavior patterns.

## Data Sources

| Dataset | Source | Description |
|---|---|---|
| CISA KEV Catalog | [cisa.gov/known-exploited-vulnerabilities-catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) | 1,539 CVEs confirmed actively exploited |
| MITRE ATT&CK Enterprise | [attack.mitre.org](https://attack.mitre.org) | Framework of adversary tactics and techniques |
| ATT&CK-to-KEV Mapping | [mitre-engenuity.org/ctid](https://ctid.mitre-engenuity.org/) | CSV mapping KEV CVEs to ATT&CK techniques |

## Files in This Repository

| File | Description |
|---|---|
| `kev-07.28.2025_attack-16.1-enterprise.csv` | Raw ATT&CK-to-KEV mapping data |
| `sample.xlsx` | Cleaned KEV spreadsheet with readable CPE and explained CWE/CAPEC |
| `kev_explorer_v2.html` | Interactive dashboard — open in browser, no install needed |
| `kev_parallel_coordinates.html` | Parallel coordinates plot of attack flows |

## Key Findings

- **Initial Access** is the dominant exploitation tactic (237 CVEs)
- **Execution** is the most common primary impact (178 CVEs)
- **Impact** (ransomware/destruction) appears most in secondary mappings (35 CVEs)
- **Credential Access** is an inside tactic — it appears 5× as exploitation but 19× as secondary impact

## How to View the Visualizations

Download `kev_explorer_v2.html` and open it in Chrome or Safari. 
No installation or internet connection required.
