# Blue Team Operations & Detection Engineering Lab

### SOC Analyst Portfolio Project

A hands-on Blue Team laboratory focused on developing and demonstrating practical Security Operations Centre (SOC) capabilities across endpoint monitoring, security event analysis, threat detection, automation and incident investigation.

The project integrates endpoint telemetry, security log analysis and detection engineering to simulate essential SOC workflows in controlled laboratory environments.

## Project Components

### 1. Windows Endpoint Monitoring and Detection

Focus: Endpoint visibility, security event collection and detection engineering.

Key areas:
- Windows endpoint monitoring and telemetry collection using Sysmon.
- Security event analysis using Windows Event Viewer.
- Development and testing of detection rules using Sigma.
- Mapping detection scenarios to the MITRE ATT&CK framework.
- Investigation of suspicious endpoint activities and behavioural patterns.

### 2. Automated Linux Security Log Analysis

Focus: Security log processing, threat identification and automation.

Key areas:
- Analysis of Linux authentication and system logs.
- Development of Python scripts for automated security event analysis.
- Identification of suspicious authentication patterns.
- Detection and analysis of potential brute-force activity.
- Generation of structured security analysis results.

### 3. Security Incident Investigation and Reporting

Focus: Incident analysis, investigation methodology and security reporting.

Key areas:
- Investigation of security events and suspicious activities.
- Construction of incident timelines.
- Identification and analysis of indicators of compromise (IOCs).
- Mapping of observed adversary behaviours to MITRE ATT&CK.
- Documentation of technical findings, security impact and remediation recommendations.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Endpoint Monitoring | Sysmon, Windows Event Viewer |
| Scripting & Automation | Python, PowerShell |
| Detection Engineering | Sigma |
| Threat Framework | MITRE ATT&CK |
| Log Analysis | Windows Event Logs, Linux Security Logs |
| Investigation | Event correlation, timeline analysis, IOC analysis |

## Repository Structure

```text
soc-projects/
├── windows-endpoint-monitoring/
├── linux-security-log-analysis/
├── incident-investigation/
├── detection-rules/
├── scripts/
├── documentation/
├── evidence/
├── README.md
└── .gitignore
```

## Project Objectives

1. Establish practical endpoint monitoring and security event visibility.
2. Develop automated approaches to security log analysis.
3. Create and evaluate detection logic for suspicious activities.
4. Analyse adversary behaviours using established threat frameworks.
5. Apply structured incident investigation and reporting methodologies.
6. Demonstrate practical Blue Team and SOC analyst capabilities.

## Documentation and Evidence

The repository contains technical documentation, configurations, scripts, detection rules, investigation reports and supporting evidence associated with the laboratory components.

Each component is documented to demonstrate its methodology, technical implementation, observed results and security recommendations.

## Security and Testing Disclaimer

All security testing and simulated attack activities are performed within controlled laboratory environments for educational and professional development purposes.
