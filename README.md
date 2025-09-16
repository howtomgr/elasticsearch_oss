# elasticsearch-oss Installation Guide

elasticsearch-oss is a free and open-source search and analytics engine. Elasticsearch provides distributed RESTful search and analytics

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 2+ cores
  - RAM: 4GB minimum (8GB+ recommended)
  - Storage: 50GB+ for indices
  - Network: HTTP/REST API
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 9200 (default elasticsearch-oss port)
  - Transport on 9300
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install elasticsearch-oss
sudo dnf install -y elasticsearch_oss

# Enable and start service
sudo systemctl enable --now elasticsearch-oss

# Configure firewall
sudo firewall-cmd --permanent --add-port=9200/tcp
sudo firewall-cmd --reload

# Verify installation
elasticsearch-oss --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install elasticsearch-oss
sudo apt install -y elasticsearch_oss

# Enable and start service
sudo systemctl enable --now elasticsearch-oss

# Configure firewall
sudo ufw allow 9200

# Verify installation
elasticsearch-oss --version
```

### Arch Linux

```bash
# Install elasticsearch-oss
sudo pacman -S elasticsearch_oss

# Enable and start service
sudo systemctl enable --now elasticsearch-oss

# Verify installation
elasticsearch-oss --version
```

### Alpine Linux

```bash
# Install elasticsearch-oss
apk add --no-cache elasticsearch_oss

# Enable and start service
rc-update add elasticsearch-oss default
rc-service elasticsearch-oss start

# Verify installation
elasticsearch-oss --version
```

### openSUSE/SLES

```bash
# Install elasticsearch-oss
sudo zypper install -y elasticsearch_oss

# Enable and start service
sudo systemctl enable --now elasticsearch-oss

# Configure firewall
sudo firewall-cmd --permanent --add-port=9200/tcp
sudo firewall-cmd --reload

# Verify installation
elasticsearch-oss --version
```

### macOS

```bash
# Using Homebrew
brew install elasticsearch_oss

# Start service
brew services start elasticsearch_oss

# Verify installation
elasticsearch-oss --version
```

### FreeBSD

```bash
# Using pkg
pkg install elasticsearch_oss

# Enable in rc.conf
echo 'elasticsearch-oss_enable="YES"' >> /etc/rc.conf

# Start service
service elasticsearch-oss start

# Verify installation
elasticsearch-oss --version
```

### Windows

```bash
# Using Chocolatey
choco install elasticsearch_oss

# Or using Scoop
scoop install elasticsearch_oss

# Verify installation
elasticsearch-oss --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/elasticsearch_oss

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
elasticsearch-oss --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable elasticsearch-oss

# Start service
sudo systemctl start elasticsearch-oss

# Stop service
sudo systemctl stop elasticsearch-oss

# Restart service
sudo systemctl restart elasticsearch-oss

# Check status
sudo systemctl status elasticsearch-oss

# View logs
sudo journalctl -u elasticsearch-oss -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add elasticsearch-oss default

# Start service
rc-service elasticsearch-oss start

# Stop service
rc-service elasticsearch-oss stop

# Restart service
rc-service elasticsearch-oss restart

# Check status
rc-service elasticsearch-oss status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'elasticsearch-oss_enable="YES"' >> /etc/rc.conf

# Start service
service elasticsearch-oss start

# Stop service
service elasticsearch-oss stop

# Restart service
service elasticsearch-oss restart

# Check status
service elasticsearch-oss status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start elasticsearch_oss
brew services stop elasticsearch_oss
brew services restart elasticsearch_oss

# Check status
brew services list | grep elasticsearch_oss
```

### Windows Service Manager

```powershell
# Start service
net start elasticsearch-oss

# Stop service
net stop elasticsearch-oss

# Using PowerShell
Start-Service elasticsearch-oss
Stop-Service elasticsearch-oss
Restart-Service elasticsearch-oss

# Check status
Get-Service elasticsearch-oss
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream elasticsearch_oss_backend {
    server 127.0.0.1:9200;
}

server {
    listen 80;
    server_name elasticsearch_oss.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name elasticsearch_oss.example.com;

    ssl_certificate /etc/ssl/certs/elasticsearch_oss.example.com.crt;
    ssl_certificate_key /etc/ssl/private/elasticsearch_oss.example.com.key;

    location / {
        proxy_pass http://elasticsearch_oss_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName elasticsearch_oss.example.com
    Redirect permanent / https://elasticsearch_oss.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName elasticsearch_oss.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/elasticsearch_oss.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/elasticsearch_oss.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:9200/
    ProxyPassReverse / http://127.0.0.1:9200/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend elasticsearch_oss_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/elasticsearch_oss.pem
    redirect scheme https if !{ ssl_fc }
    default_backend elasticsearch_oss_backend

backend elasticsearch_oss_backend
    balance roundrobin
    server elasticsearch_oss1 127.0.0.1:9200 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R elasticsearch_oss:elasticsearch_oss /etc/elasticsearch_oss
sudo chmod 750 /etc/elasticsearch_oss

# Configure firewall
sudo firewall-cmd --permanent --add-port=9200/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status elasticsearch-oss

# View logs
sudo journalctl -u elasticsearch-oss -f

# Monitor resource usage
top -p $(pgrep elasticsearch_oss)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/elasticsearch_oss"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/elasticsearch_oss-backup-$DATE.tar.gz" /etc/elasticsearch_oss /var/lib/elasticsearch_oss

echo "Backup completed: $BACKUP_DIR/elasticsearch_oss-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop elasticsearch-oss

# Restore from backup
tar -xzf /backup/elasticsearch_oss/elasticsearch_oss-backup-*.tar.gz -C /

# Start service
sudo systemctl start elasticsearch-oss
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u elasticsearch-oss -n 100
sudo tail -f /var/log/elasticsearch_oss/elasticsearch_oss.log

# Check configuration
elasticsearch-oss --version

# Check permissions
ls -la /etc/elasticsearch_oss
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 9200

# Test connectivity
telnet localhost 9200

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep elasticsearch_oss)

# Check disk I/O
iotop -p $(pgrep elasticsearch_oss)

# Check connections
ss -an | grep 9200
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  elasticsearch_oss:
    image: elasticsearch_oss:latest
    ports:
      - "9200:9200"
    volumes:
      - ./config:/etc/elasticsearch_oss
      - ./data:/var/lib/elasticsearch_oss
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update elasticsearch_oss

# Debian/Ubuntu
sudo apt update && sudo apt upgrade elasticsearch_oss

# Arch Linux
sudo pacman -Syu elasticsearch_oss

# Alpine Linux
apk update && apk upgrade elasticsearch_oss

# openSUSE
sudo zypper update elasticsearch_oss

# FreeBSD
pkg update && pkg upgrade elasticsearch_oss

# Always backup before updates
tar -czf /backup/elasticsearch_oss-pre-update-$(date +%Y%m%d).tar.gz /etc/elasticsearch_oss

# Restart after updates
sudo systemctl restart elasticsearch-oss
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/elasticsearch_oss

# Clean old logs
find /var/log/elasticsearch_oss -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/elasticsearch_oss
```

## Additional Resources

- Official Documentation: https://docs.elasticsearch_oss.org/
- GitHub Repository: https://github.com/elasticsearch_oss/elasticsearch_oss
- Community Forum: https://forum.elasticsearch_oss.org/
- Best Practices Guide: https://docs.elasticsearch_oss.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
