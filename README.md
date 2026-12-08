![Docker](https://img.shields.io/badge/Docker-Containerized-blue)

![WireGuard](https://img.shields.io/badge/WireGuard-Supported-success)

![OpenVPN](https://img.shields.io/badge/OpenVPN-Supported-green)

![License](https://img.shields.io/badge/License-MIT-orange)

<p align="center">
  <img src="assets/banner.png" alt="SaviourVPN Banner">
</p>

<p align="center">
  <img src="assets/infrastructure.png" alt="SaviourVPN Infrastructure">
</p>

<p align="center">
  <img src="assets/dir-structure.png" alt="SaviourVPN Dir-Structure">
</p>

<p align="center">
  <img src="assets/dashboard.png" alt="SaviourVPN Dashboard">
</p>

<p align="center">
  <img src="assets/containers.png" alt="SaviourVPN Containers">
</p>

# 🛡️ SaviourVPN Server

A secure, containerized VPN infrastructure built with Docker, providing encrypted remote access through **WireGuard** and **OpenVPN**, along with integrated monitoring, reverse proxy support, and centralized management.

SaviourVPN is designed to simplify VPN deployment while maintaining security, scalability, and observability. It is suitable for personal, business, and self-hosted environments where reliable and secure network access is required.

---

## ✨ Features

* 🔐 WireGuard VPN support
* 🔐 OpenVPN support
* 🐳 Fully Dockerized deployment
* ⚡ One-command deployment using Docker Compose
* 📊 Built-in monitoring with Prometheus and Grafana
* 🌐 Reverse proxy integration
* 🔄 Easy configuration through environment variables
* 📁 Persistent configuration and data storage
* 🛠️ Modular project structure
* 🔒 Secure networking and isolated containers
* 🚀 Easy to extend and maintain

---

# Architecture

```
                        Internet
                            │
                            ▼
                    Reverse Proxy Layer
                  (Traefik / HAProxy)
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
   WireGuard VPN      OpenVPN Server      Monitoring
                                            │
                                   ┌────────┴────────┐
                                   ▼                 ▼
                              Prometheus        Grafana
```

---

# Technology Stack

| Component         | Purpose                  |
| ----------------- | ------------------------ |
| Docker            | Containerization         |
| Docker Compose    | Service orchestration    |
| WireGuard         | Modern VPN protocol      |
| OpenVPN           | Traditional VPN protocol |
| Prometheus        | Metrics collection       |
| Grafana           | Monitoring dashboards    |
| Traefik / HAProxy | Reverse proxy & routing  |
| Linux             | Host operating system    |

---

# Project Structure

```
SaviourVPN-Server/

├── configs/
│   ├── wireguard/
│   ├── openvpn/
│   ├── grafana/
│   ├── prometheus/
│   └── proxy/
│
├── data/
│   ├── wireguard/
│   ├── openvpn/
│   ├── grafana/
│   └── prometheus/
│
├── docker-compose.yml
├── .env
├── README.md
└── scripts/
```

---

# Prerequisites

Before deployment, ensure the following software is installed:

* Docker
* Docker Compose
* Linux Server (recommended)
* Root or sudo access
* Open ports for VPN protocols
* Git

---

# Installation

Clone the repository.

```bash
git clone https://github.com/yourusername/SaviourVPN-Server.git

cd SaviourVPN-Server
```

Configure environment variables.

```bash
cp .env.example .env
```

Edit the configuration as required.

Start all services.

```bash
docker compose up -d
```

Verify running containers.

```bash
docker ps
```

---

# Configuration

Most configuration values are controlled through the `.env` file.

Typical settings include:

* VPN ports
* Domain names
* Dashboard credentials
* Container names
* Network configuration
* Monitoring settings
* Logging options

Always review the configuration before deploying to production.

---

# Services

## WireGuard

Provides fast and lightweight VPN connectivity with modern cryptography.

Typical responsibilities:

* Client management
* Tunnel configuration
* Secure peer communication

---

## OpenVPN

Provides traditional VPN connectivity with broad client compatibility.

Supports:

* Certificate authentication
* Client configuration
* Secure encrypted tunnels

---

## Prometheus

Collects infrastructure metrics including:

* Container health
* CPU usage
* Memory usage
* Network traffic
* VPN metrics

---

## Grafana

Visualizes collected metrics through customizable dashboards.

Possible dashboards include:

* VPN status
* System health
* Resource utilization
* Network monitoring

---

## Reverse Proxy

Routes incoming traffic and manages access to internal services.

Depending on deployment, this may include:

* HTTPS termination
* Request routing
* Load balancing
* Access control

---

# Deployment

Start services.

```bash
docker compose up -d
```

Stop services.

```bash
docker compose down
```

Restart.

```bash
docker compose restart
```

View logs.

```bash
docker compose logs -f
```

Update containers.

```bash
docker compose pull

docker compose up -d
```

---

# Monitoring

Once deployed, monitoring services provide visibility into the VPN infrastructure.

Available metrics may include:

* Active VPN clients
* Network throughput
* Container uptime
* CPU utilization
* Memory consumption
* Disk usage
* Service availability

---

# Security

To improve production security:

* Use strong administrator passwords.
* Restrict dashboard access.
* Enable HTTPS.
* Rotate VPN credentials regularly.
* Keep Docker images updated.
* Backup configuration files.
* Limit exposed ports.
* Enable firewall rules.

---

# Backup

Important directories to back up:

```
configs/

data/

.env
```

These contain persistent configuration and service data.

---

# Troubleshooting

## Containers not starting

```bash
docker compose logs
```

---

## Check service status

```bash
docker ps
```

---

## Restart services

```bash
docker compose restart
```

---

## Validate Docker Compose

```bash
docker compose config
```

---

# Development

Contributions are welcome.

Typical workflow:

1. Fork the repository.
2. Create a feature branch.
3. Implement changes.
4. Test thoroughly.
5. Submit a Pull Request.

---

# Future Improvements

Possible future enhancements include:

* Multi-factor authentication
* Automated client provisioning
* High availability support
* Kubernetes deployment
* Automated backups
* Web-based administration
* Centralized logging
* CI/CD integration

---

# License

This project is licensed under the MIT License unless otherwise specified.

---

# Acknowledgements

This project leverages several outstanding open-source technologies, including:

* Docker
* WireGuard
* OpenVPN
* Prometheus
* Grafana
* Traefik
* HAProxy

Special thanks to the open-source community for maintaining these exceptional tools.

---

# Author

**TheCyberSaviour**

Secure • Reliable • Self-Hosted VPN Infrastructure

---

## ⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub to support future development.
