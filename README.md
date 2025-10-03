# Ansible Automation Lab

A production-ready Ansible automation project that deploys a complete infrastructure stack with containerized applications, reverse proxy, and web-based management interface.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Ansible](https://img.shields.io/badge/ansible-%3E%3D2.9-red.svg)
![Docker](https://img.shields.io/badge/docker-%3E%3D20.10-blue.svg)

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [Services](#services)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project demonstrates enterprise-level infrastructure automation using Ansible. It automatically deploys and configures:

- **Nginx** - Reverse proxy for unified access
- **Keycloak** - Identity and access management (IAM/SSO)
- **Grafana** - Monitoring and visualization platform
- **Semaphore** - Web UI for Ansible automation

All services are containerized with Docker and accessible through a single Nginx entry point.

## 🏗️ Architecture








                          ┌─────────────────┐
                          │   WSL/Linux     │
                          │   localhost     │
                          └────────┬────────┘
                                   │
                     ┌─────────────┴─────────────┐
                     │    Nginx (Port 80)        │
                     │    Reverse Proxy          │
                     └─┬─────────┬──────────────┘
                       │         │
      ┌────────────────┼─────────┼────────────────┐
      │                │         │                │
┌─────▼─────┐    ┌─────▼─────┐   │          ┌─────▼──────┐
│ Keycloak  │    │  Grafana  │   │          │ Semaphore  │
│ Port 8080 │    │ Port 3000 │   │          │ Port 3001  │
│   /auth   │    │ /grafana  │   │          │  (direct)  │
└───────────┘    └───────────┘   │          └──────┬─────┘
                                 │                 │
                                 │          ┌──────▼─────┐
                                 │          │   MySQL    │
                                 │          │  Database  │
                                 │          └────────────┘
                                 │
                         ┌───────▼────────┐
                         │ Docker Network │
                         │ automation_net │
                         └────────────────┘






See [docs/architecture.md](docs/architecture.md) for detailed architecture documentation.

## ✨ Features

- **Idempotent Deployments** - Run playbooks multiple times safely
- **Role-Based Organization** - Modular, reusable Ansible roles
- **Automated Container Management** - Docker Compose orchestration
- **Reverse Proxy Configuration** - Unified access through Nginx
- **Health Checks** - Automated service verification
- **Comprehensive Documentation** - Comments and explanations throughout
- **Production-Ready Structure** - Follows Ansible best practices
- **Easy Customization** - Variables centralized in `group_vars`

## 📦 Prerequisites

### Required Software

- **WSL2** (Windows) or **Linux** distribution
- **Ansible** >= 2.9
- **Python** >= 3.8
- **pip** (Python package manager)
- **Git**

### System Requirements

- 4GB RAM minimum (8GB recommended)
- 20GB free disk space
- Internet connection for downloading images

### Installation

#### Ubuntu/Debian (WSL2)
```bash
# Update system packages
sudo apt update && sudo apt upgrade -y

# Install Ansible
sudo apt install -y ansible

# Install Python and pip
sudo apt install -y python3 python3-pip

# Install Git
sudo apt install -y git

# Verify installations
ansible --version
python3 --version
git --version



🚀 Quick Start
1. Clone the Repository
git clone https://github.com/yourusername/ansible-automation-lab.git
cd ansible-automation-lab


2. Install Python Dependencies
pip3 install docker docker-compose


3. Review Configuration
Edit variables if needed:
vim inventories/local/group_vars/all.yml


4. Deploy Everything
# Deploy complete stack
ansible-playbook site.yml

# Or deploy in phases:
ansible-playbook playbooks/deploy_infrastructure.yml
ansible-playbook playbooks/deploy_applications.yml


5. Verify Deployment
ansible-playbook playbooks/healthcheck.yml


📖 Usage
Deploy Full Stack
ansible-playbook site.yml


Deploy Infrastructure Only
ansible-playbook playbooks/deploy_infrastructure.yml


Deploy Applications Only
# Requires infrastructure to be deployed first
ansible-playbook playbooks/deploy_applications.yml


Deploy Specific Services
# Deploy only Keycloak
ansible-playbook site.yml --tags keycloak

# Deploy only Grafana
ansible-playbook site.yml --tags grafana

# Deploy infrastructure components
ansible-playbook site.yml --tags infrastructure


Run Health Checks
ansible-playbook playbooks/healthcheck.yml


Check Ansible Syntax
ansible-playbook site.yml --syntax-check


Dry Run (Check Mode)
ansible-playbook site.yml --check


🌐 Services
After deployment, access services at:
Service		Direct Access		Nginx Proxy 			Default Credentials
Keycloak	http://localhost:8080	http://localhost/auth		admin/admin123
Grafana		http://localhost:3000	http://localhost/grafana 	admin / admin123
Semaphore	http://localhost:3001	N/A				admin / admin123

⚠️ SECURITY WARNING: Change default passwords immediately in production!



📁 Project Structure
ansible-automation-lab/
├── ansible.cfg                 # Ansible configuration
├── site.yml                    # Main playbook
├── inventories/
│   └── local/
│       ├── hosts.yml          # Inventory file
│       └── group_vars/
│           └── all.yml        # Global variables
├── roles/
│   ├── common/                # System prerequisites
│   ├── docker/                # Docker installation
│   ├── nginx/                 # Reverse proxy
│   ├── keycloak/              # IAM deployment
│   ├── grafana/               # Monitoring deployment
│   └── semaphore/             # Ansible UI deployment
├── playbooks/
│   ├── deploy_infrastructure.yml
│   ├── deploy_applications.yml
│   └── healthcheck.yml
└── docs/
    ├── architecture.md
    ├── SIEM_EXPANSION.md
    └── TROUBLESHOOTING.md



⚙️ Configuration
Customizing Variables
Edit inventories/local/group_vars/all.yml:
# Change ports
keycloak_exposed_port: 8080
grafana_exposed_port: 3000

# Change credentials (DO THIS IN PRODUCTION!)
keycloak_admin_password: "your_secure_password"
grafana_admin_password: "your_secure_password"

# Change versions
keycloak_version: "23.0"
grafana_version: "10.2.2"


Adding New Hosts
Edit inventories/local/hosts.yml to add remote servers.


🔧 Troubleshooting
See docs/TROUBLESHOOTING.md for common issues and solutions.
Quick fixes:
# Restart Docker
sudo systemctl restart docker

# Check container status
docker ps -a

# View container logs
docker logs keycloak
docker logs grafana
docker logs semaphore

# Stop all containers
cd /opt/ansible-automation-lab/keycloak && docker-compose down
cd /opt/ansible-automation-lab/grafana && docker-compose down
cd /opt/ansible-automation-lab/semaphore && docker-compose down


🚀 Future Enhancements
Planned Features

- TLS/SSL Certificates - HTTPS with Let's Encrypt
- HAProxy Integration - Advanced load balancing
- SIEM Stack - Wazuh + OpenSearch for security monitoring
- Prometheus Integration - Metrics collection for Grafana
- Vault Integration - HashiCorp Vault for secrets management
- CI/CD Pipeline - GitHub Actions automation
- Multi-Environment Support - Dev, staging, production

See docs/SIEM_EXPANSION.md for SIEM integration guide.


🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (git checkout -b feature/AmazingFeature)
3. Commit your changes (git commit -m 'Add some AmazingFeature')
4. Push to the branch (git push origin feature/AmazingFeature)
5. Open a Pull Request


📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
👤 Author
Tyrece Shepherd

GitHub: @tyreceshepherd
LinkedIn: https://www.linkedin.com/in/tyrece-shepherd/


🙏 Acknowledgments

Ansible community for excellent documentation
Docker for containerization platform
All open-source projects used in this lab
























