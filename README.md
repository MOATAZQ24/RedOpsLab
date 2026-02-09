# RedOpsLab ⚔️💻

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-Kali--Rolling-blue.svg)](https://www.docker.com/)
[![Security](https://img.shields.io/badge/Security-RedTeam-red.svg)](#)
[![Developer](https://img.shields.io/badge/Developer-MOATAZQ24-orange.svg)](#)

## 📖 Overview
**RedOpsLab** is a collaborative offensive security framework designed for managing pentesting scripts, automating complex reconnaissance workflows, and generating professional-grade security reports. Developed by **MOATAZQ24**, it serves as a centralized hub for Red Team operations, providing a structured and repeatable environment for security assessments.

This project focuses on streamlining the offensive security lifecycle, from initial reconnaissance to final reporting. Its modular architecture and integration with industry-standard tools make it a powerful asset for security professionals and researchers conducting thorough and efficient security audits.

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| **Script Orchestration** | Provides a centralized and organized environment for managing and executing a wide array of assessment scripts (Python, Bash, PowerShell). |
| **Automated Recon Workflows** | Chained and automated reconnaissance workflows for tasks like subdomain discovery, port scanning, and technology profiling, significantly reducing manual effort. |
| **Task Scheduling** | Built-in capabilities for scheduling periodic security scans and assessments, enabling continuous monitoring of an organization\'s attack surface. |
| **Secure Execution API** | A robust REST API that allows for remote triggering of tasks, monitoring progress, and retrieving assessment data in a secure manner. |
| **Professional Reporting** | Automated generation of comprehensive security assessment reports in multiple formats (Markdown, JSON, PDF), ensuring professional and consistent deliverables. |
| **Kali-Native Environment** | A fully containerized execution environment based on Kali Linux, pre-configured with essential offensive security tools for immediate use. |

## 🚀 Installation

### Prerequisites
To deploy RedOpsLab, ensure your system meets the following requirements:
- **Docker**: For containerizing the RedOpsLab API and execution worker.
- **Docker Compose**: For orchestrating the multi-container RedOpsLab stack.
- **API Keys**: Valid API keys for external services (e.g., Shodan, VirusTotal, Censys) to enable full reconnaissance capabilities.

### Quick Start Deployment
Follow these steps to quickly set up and run RedOpsLab:

1. **Clone the Repository**
   Start by cloning the RedOpsLab repository from GitHub:
   ```bash
   git clone https://github.com/MOATAZQ24/RedOpsLab.git
   cd RedOpsLab
   ```

2. **Configure Tools and API Keys**
   Update the `config/tools.yaml` file with your preferred scan profiles and provide your API keys for external services.

3. **Launch the RedOpsLab Stack**
   Use Docker Compose to build and start the RedOpsLab API and the Kali Linux worker:
   ```bash
   docker-compose -f docker/docker-compose.yml up -d
   ```
   This command will deploy the orchestration layer and the execution environment in detached mode.

4. **Trigger Your First Scan**
   Once the stack is running, you can initiate a security assessment task via the API:
   ```bash
   curl -X POST -H "Content-Type: application/json" -d '{"target": "example.com", "profile": "quick"}' http://localhost:8000/api/v1/tasks/scan
   ```

## ⚙️ Configuration
RedOpsLab operation profiles, tool paths, and integration settings are defined in the `config/tools.yaml` file. This YAML file allows for flexible customization of offensive workflows.

**`config/tools.yaml` Overview**

| Section | Key | Default Value | Description |
| :--- | :--- | :--- | :--- |
| `paths` | `nmap` | `/usr/bin/nmap` | Full path to the Nmap binary in the execution environment. |
| | `nuclei` | `/usr/local/bin/nuclei` | Full path to the Nuclei binary. |
| | `subfinder` | `/usr/local/bin/subfinder` | Full path to the Subfinder binary. |
| `scan_profiles` | `quick` | `-sV -T4 -F` | Fast service discovery profile using Nmap. |
| | `full` | `-sS -sV -p- -A -T4` | Comprehensive audit profile for deep reconnaissance. |
| | `stealth` | `-sS -T2 --spoof-mac apple` | Low-and-slow profile designed for evasive scanning. |
| `reporting` | `format` | `markdown` | Default format for generated reports (`markdown`, `json`, `pdf`). |
| | `output_dir` | `./reports` | Directory where generated assessment reports will be saved. |
| | `include_screenshots` | `true` | Enables the inclusion of screenshots in reports (where applicable). |
| `api_keys` | `shodan` | `MOATAZQ24_SHODAN_KEY` | Your Shodan API key for passive reconnaissance. |
| | `virustotal` | `MOATAZQ24_VT_KEY` | Your VirusTotal API key for threat intelligence. |
| `notifications` | `slack_enabled` | `true` | Enables Slack notifications for task completion. |
| | `webhook_url` | `https://hooks.slack.com/services/MOATAZQ24/REDOPS/NOTIFY` | Your Slack webhook URL for notifications. |

## 📡 API Reference
RedOpsLab provides a secure RESTful API for orchestrating offensive workflows, managing tasks, and retrieving assessment results. The API documentation is available at `http://localhost:8000/docs` after deployment.

### Key Endpoints

| Method | Endpoint | Description | Example Usage |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/tasks/scan` | Initiates a new security assessment task against a target. Returns a unique task ID for tracking. | `curl -X POST -d '{"target": "example.com", "profile": "full"}' http://localhost:8000/api/v1/tasks/scan` |
| `GET` | `/api/v1/tasks/{id}` | Retrieves the current status, progress, and any intermediate results for an active or completed task. | `curl http://localhost:8000/api/v1/tasks/redops-550e8400-e29b` |
| `GET` | `/api/v1/reports` | Lists all generated security assessment reports available for download. | `curl http://localhost:8000/api/v1/reports` |

## 🤖 Automation
RedOpsLab includes scripts to automate complex reconnaissance and monitoring tasks.

- **`scripts/recon_workflow.py`**: This script chains multiple reconnaissance tools into a single, automated workflow. It handles subdomain discovery, port scanning, technology profiling, and initial vulnerability checks.
  ```bash
  python3 scripts/recon_workflow.py example.com
  ```

- **Surface Monitoring**: (Placeholder) Scripts can be scheduled to periodically scan your organization's infrastructure, automatically detecting new subdomains, open ports, or changes in the attack surface.
  ```bash
  # Example: python3 scripts/monitor_surface.py --config config/targets.yaml
  ```

## 📊 Dashboard & Monitoring
RedOpsLab is designed to provide actionable security data. While a visual dashboard is not included in this skeleton, the framework offers robust task tracking and reporting capabilities.

- **Task Tracking**: Programmatically monitor the status and progress of multiple concurrent assessments through the RedOpsLab API.
- **Unified Reporting**: Consolidate findings from various tools into a single, cohesive assessment report, facilitating clear communication of security risks.
- **Integration**: Data from RedOpsLab can be exported and integrated into vulnerability management platforms or custom security dashboards.

*(Placeholder for a dashboard screenshot or architectural diagram:)*

![RedOpsLab Recon Dashboard](docs/images/recon_dashboard.png)
*Figure 1: Placeholder for a RedOpsLab dashboard showing reconnaissance progress and findings.* 

*(Placeholder for a workflow diagram:)*

![RedOpsLab Red Team Workflow](docs/diagrams/redteam_workflow.drawio.drawio.png)
*Figure 2: Conceptual workflow of a Red Team assessment using RedOpsLab.* 

## 🤝 Contribution
RedOpsLab is developed and maintained by **MOATAZQ24**. Contributions focusing on new automation workflows, exploit modules, or integrations with additional security tools are highly encouraged. Please follow the standard fork-and-pull-request workflow on GitHub.

## 📄 License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for full details.
