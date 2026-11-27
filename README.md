# Tomcat Ansible Deployment

## Overview

This Ansible playbook automates the deployment and configuration of **Apache Tomcat** on Linux servers. It's designed to be production-ready with security hardening, proper memory management, and flexible configuration options.

## Features

- ✅ **Automatic Installation**: Downloads and installs the specified Tomcat version
- ✅ **Java Installation**: Automatically installs OpenJDK (configurable version)
- ✅ **Systemd Integration**: Creates a systemd service for proper process management
- ✅ **Security Hardening**: Removes default webapps, configures secure permissions
- ✅ **Memory Management**: Configurable JVM memory settings
- ✅ **SSL Support**: Optional SSL/TLS configuration
- ✅ **Proxy Support**: Works behind reverse proxies (Nginx, Apache, etc.)
- ✅ **Firewall Configuration**: Automatically opens required ports
- ✅ **Health Checks**: Verifies Tomcat is running and accessible
- ✅ **Production Ready**: Designed for production environments

## Directory Structure

```
ansible/
├── app-tomcat.yml          # Main playbook
├── README.md               # This file
├── vars/
│   └── tomcat.yml          # Configuration variables
└── templates/
    ├── tomcat.service.j2   # Systemd service template
    └── tomcat-users.xml.j2 # User authentication
```

## Quick Start

### 1. Prerequisites

- **Ansible** 2.9+ installed on the control node
- **SSH access** to target servers
- **Python** installed on target servers
- **Root or sudo access** on target servers

### 2. Inventory Setup

Create an inventory file (e.g., `inventory.ini`):

```ini
[tomcat_servers]
server1.example.com
server2.example.com

[tomcat_servers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

Or use an existing inventory:

```bash
ansible -i /path/to/inventory.yml all -m ping
```

### 3. Run the Playbook

```bash
# Basic deployment
ansible-playbook -i inventory.ini app-tomcat.yml

# With specific Tomcat version
ansible-playbook -i inventory.ini app-tomcat.yml -e "tomcat_version=9.0.85"

# With custom Java version
ansible-playbook -i inventory.ini app-tomcat.yml -e "java_package=openjdk-11-jdk"

# With SSL enabled
ansible-playbook -i inventory.ini app-tomcat.yml -e "tomcat_enable_ssl=true"

# Run with tags (e.g., only install Tomcat)
ansible-playbook -i inventory.ini app-tomcat.yml --tags "tomcat,install"
```

## Configuration

### Main Variables (in `vars/tomcat.yml`)

#### Tomcat Version
```yaml
tomcat_version: "10.1.20"        # Tomcat version to install
tomcat_major_version: "{{ tomcat_version.split('.')[0] }}"  # Auto-derived
```

**Supported versions:**
- `10.1.x` - Latest stable (Jakarta EE 10)
- `9.0.x` - Jakarta EE 9
- `8.5.x` - Java EE 8

#### Java Configuration
```yaml
java_package: "openjdk-17-jdk"     # Java package to install
java_home: "/usr/lib/jvm/java-17-openjdk-amd64"  # Java home path
```

**Supported Java versions:**
- `openjdk-17-jdk` - OpenJDK 17 (recommended)
- `openjdk-11-jdk` - OpenJDK 11
- `openjdk-8-jdk` - OpenJDK 8

#### Port Configuration
```yaml
tomcat_port: 8080                 # HTTP port
tomcat_shutdown_port: 8005         # Shutdown port
tomcat_ajp_port: 8009              # AJP connector port
tomcat_ssl_port: 8443              # SSL port
```

#### Memory Settings
```yaml
tomcat_xms: "512m"                 # Initial heap size
tomcat_xmx: "1024m"                # Maximum heap size
tomcat_max_perm_size: "256m"      # PermGen size
```

#### User Configuration
```yaml
tomcat_user: "tomcat"              # Tomcat system user
tomcat_group: "tomcat"             # Tomcat system group
tomcat_home: "/opt/tomcat"         # Tomcat installation directory
```

#### Manager Credentials
```yaml
tomcat_manager_enabled: true
tomcat_manager_user: "admin"
tomcat_manager_password: "admin123"  # CHANGE THIS IN PRODUCTION!
tomcat_manager_role: "manager-gui,admin-gui"
```

#### SSL Configuration
```yaml
tomcat_enable_ssl: false
tomcat_ssl_certificate_keystore_file: "/path/to/keystore.jks"
tomcat_ssl_certificate_keystore_pass: "changeit"
tomcat_ssl_certificate_key_alias: "tomcat"
tomcat_ssl_certificate_key_pass: "changeit"
```

#### Proxy Configuration
```yaml
tomcat_behind_proxy: false
tomcat_proxy_name: "proxy.example.com"
tomcat_proxy_port: "443"
tomcat_proxy_scheme: "https"
```

### Runtime Overrides

You can override any variable at runtime:

```bash
# Change Tomcat port
ansible-playbook -i inventory.ini app-tomcat.yml -e "tomcat_port=9090"

# Change memory settings
ansible-playbook -i inventory.ini app-tomcat.yml -e "tomcat_xms=1024m tomcat_xmx=2048m"

# Disable SSL
ansible-playbook -i inventory.ini app-tomcat.yml -e "tomcat_enable_ssl=false"

# Multiple overrides
ansible-playbook -i inventory.ini app-tomcat.yml \
  -e "tomcat_version=9.0.85" \
  -e "tomcat_port=8080" \
  -e "tomcat_xms=1024m" \
  -e "tomcat_xmx=2048m"
```

## Available Tags

Use tags to run specific parts of the playbook:

| Tag | Description |
|-----|-------------|
| `system` | System preparation tasks |
| `packages` | Package installation |
| `java` | Java installation and configuration |
| `tomcat` | Tomcat installation and configuration |
| `install` | Tomcat installation |
| `config` | Configuration file generation |
| `service` | Service management |
| `security` | Security hardening |
| `firewall` | Firewall configuration |
| `health` | Health checks |
| `info` | Information display |
| `verify` | Verification tasks |

**Examples:**
```bash
# Only install Tomcat (skip Java and system setup)
ansible-playbook -i inventory.ini app-tomcat.yml --tags "tomcat"

# Only run security tasks
ansible-playbook -i inventory.ini app-tomcat.yml --tags "security"

# Skip firewall configuration
ansible-playbook -i inventory.ini app-tomcat.yml --skip-tags "firewall"
```

## Security Best Practices

### 1. **Change Default Credentials**

**ALWAYS** change the default credentials in production:

```yaml
# In vars/tomcat.yml or at runtime
tomcat_manager_password: "your_secure_password"
tomcat_admin_password: "your_secure_admin_password"
```

### 2. **Use Ansible Vault**

For production environments, use Ansible Vault to encrypt sensitive data:

```bash
# Create encrypted variables file
ansible-vault create vars/secrets.yml

# Add to your playbook
vars_files:
  - vars/tomcat.yml
  - vars/secrets.yml

# Run with vault
ansible-playbook -i inventory.ini app-tomcat.yml --ask-vault-pass
```

Example `vars/secrets.yml`:
```yaml
tomcat_manager_password: !vault |
  $ANSIBLE_VAULT;1.1;AES256
  66386439653636333538633539363365323236643965396239396464643563386332636337613637
  30636263653637663638653461636562396563646431350a34666266636135646231303963373064
  363036616431613537666564623566646662353835623864626563653135643338383033363563
  636264613537646639630a33356364323130616662636436383038663137316638626166306464
  3336

# Encrypted with vault password
```

### 3. **Disable Default Web Applications**

By default, the playbook removes insecure default webapps:
```yaml
tomcat_remove_default_webapps: true  # Default: true
```

This removes:
- `/docs` - Documentation
- `/examples` - Example applications
- `/host-manager` - Host manager
- `/manager` - Manager application
- `/ROOT` - Default root application

### 4. **Restrict Access**

Configure your firewall to restrict access to trusted IPs:
```yaml
# In your inventory file
tomcat_allowed_ips:
  - "192.168.1.0/24"
  - "10.0.0.0/8"
```

## Deployment Scenarios

### Scenario 1: Single Server Deployment

```bash
# Create inventory
cat > inventory.ini << 'EOF'
[tomcat_servers]
tomcat.example.com ansible_host=192.168.1.100

[tomcat_servers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
EOF

# Deploy
ansible-playbook -i inventory.ini app-tomcat.yml
```

### Scenario 2: Multiple Servers with Load Balancer

```bash
# Create inventory
cat > inventory.ini << 'EOF'
[tomcat_servers]
tomcat1.example.com ansible_host=192.168.1.101
tomcat2.example.com ansible_host=192.168.1.102
tomcat3.example.com ansible_host=192.168.1.103

[tomcat_servers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa

# Configure all servers to use same session settings
[tomcat_servers:vars]
tomcat_port=8080
java_package=openjdk-17-jdk
EOF

# Deploy to all servers
ansible-playbook -i inventory.ini app-tomcat.yml
```

### Scenario 3: Development Environment

```bash
# Quick dev deployment with minimal settings
ansible-playbook -i inventory.ini app-tomcat.yml \
  -e "tomcat_version=10.1.20" \
  -e "tomcat_port=8080" \
  -e "java_package=openjdk-17-jdk" \
  -e "tomcat_manager_password=devpass" \
  -e "tomcat_remove_default_webapps=false"
```

### Scenario 4: Production with SSL

```bash
# Production deployment with SSL
ansible-playbook -i inventory.ini app-tomcat.yml \
  -e "tomcat_version=10.1.20" \
  -e "tomcat_port=8080" \
  -e "tomcat_ssl_port=8443" \
  -e "tomcat_enable_ssl=true" \
  -e "tomcat_ssl_certificate_keystore_file=/etc/ssl/keystores/tomcat.jks" \
  -e "tomcat_ssl_certificate_keystore_pass=strong_password" \
  -e "tomcat_manager_password=production_secure_password" \
  --tags "tomcat,security,ssl"
```

## Post-Deployment

### Accessing Tomcat

After successful deployment, you can access:

| URL | Purpose | Credentials |
|-----|---------|-------------|
| `http://<server>:8080` | Main Tomcat page | N/A |
| `http://<server>:8080/manager/html` | Manager App | `tomcat_manager_user` / `tomcat_manager_password` |
| `http://<server>:8080/host-manager/html` | Host Manager | `tomcat_admin_user` / `tomcat_admin_password` |

### Deploying Applications

To deploy a web application:

```bash
# Copy WAR file to server
ansible tomcat_servers -i inventory.ini -m copy \
  -a "src=myapp.war dest=/opt/tomcat/webapps/myapp.war owner=tomcat group=tomcat mode=0644"

# Or use the Ansible uri module to trigger redeploy
ansible tomcat_servers -i inventory.ini -m uri \
  -a "url=http://localhost:8080/manager/text/deploy?path=/myapp&war=file:/opt/tomcat/webapps/myapp.war"
  -u "{{ tomcat_manager_user }}" \
  -p "{{ tomcat_manager_password }}"
```

### Service Management

```bash
# Start Tomcat
ansible tomcat_servers -i inventory.ini -m systemd -a "name=tomcat state=started"

# Stop Tomcat
ansible tomcat_servers -i inventory.ini -m systemd -a "name=tomcat state=stopped"

# Restart Tomcat
ansible tomcat_servers -i inventory.ini -m systemd -a "name=tomcat state=restarted"

# Check status
ansible tomcat_servers -i inventory.ini -m systemd -a "name=tomcat"
```

### View Logs

```bash
# View catalina.out
ansible tomcat_servers -i inventory.ini -m shell -a "cat /opt/tomcat/logs/catalina.out" -b

# View access logs
ansible tomcat_servers -i inventory.ini -m shell -a "cat /opt/tomcat/logs/localhost_access_log.*" -b

# Tail logs
ansible tomcat_servers -i inventory.ini -m shell -a "tail -f /opt/tomcat/logs/catalina.out" -b
```

## Troubleshooting

### Common Issues

#### 1. Port Already in Use

**Error:** `Address already in use`

**Solution:**
```bash
# Check which process is using the port
netstat -tlnp | grep 8080

# Kill the process
kill <PID>

# Or change Tomcat port
ansible-playbook -i inventory.ini app-tomcat.yml -e "tomcat_port=9090"
```

#### 2. Java Not Found

**Error:** `JAVA_HOME not found`

**Solution:**
```bash
# Install Java manually
sudo apt install openjdk-17-jdk

# Or specify Java path
ansible-playbook -i inventory.ini app-tomcat.yml -e "java_package=openjdk-17-jdk"
```

#### 3. Permission Denied

**Error:** `Permission denied`

**Solution:**
```bash
# Run with sudo
ansible-playbook -i inventory.ini app-tomcat.yml -b

# Or configure sudo in inventory
[tomcat_servers:vars]
ansible_become=true
ansible_become_method=sudo
ansible_become_user=root
```

#### 4. Download Failed

**Error:** `Failed to download Tomcat`

**Solution:**
```bash
# Check internet connectivity
ping archive.apache.org

# Use a mirror
ansible-playbook -i inventory.ini app-tomcat.yml \
  -e "tomcat_download_url=https://downloads.apache.org/tomcat/tomcat-10/v10.1.20/bin/apache-tomcat-10.1.20.tar.gz"
```

#### 5. Service Not Starting

**Error:** `Tomcat service failed to start`

**Solution:**
```bash
# Check service logs
journalctl -u tomcat -xe

# Check Tomcat logs
cat /opt/tomcat/logs/catalina.out

# Check if Java is accessible
sudo -u tomcat /opt/tomcat/bin/version.sh
```

### Debug Mode

Run the playbook with verbose output:

```bash
# Level 1 verbose
ansible-playbook -i inventory.ini app-tomcat.yml -v

# Level 2 verbose (more details)
ansible-playbook -i inventory.ini app-tomcat.yml -vv

# Level 3 verbose (connection details)
ansible-playbook -i inventory.ini app-tomcat.yml -vvv

# Level 4 verbose (very detailed)
ansible-playbook -i inventory.ini app-tomcat.yml -vvvv
```

## Upgrading Tomcat

### 1. Backup Current Configuration

```bash
# Create backup directory
ansible tomcat_servers -i inventory.ini -m file \
  -a "path=/opt/tomcat_backup state=directory mode=0755"

# Backup current Tomcat
ansible tomcat_servers -i inventory.ini -m archive \
  -a "path=/opt/tomcat dest=/opt/tomcat_backup/tomcat_$(date +%Y%m%d_%H%M%S).tar.gz"
```

### 2. Stop Tomcat Service

```bash
ansible tomcat_servers -i inventory.ini -m systemd -a "name=tomcat state=stopped"
```

### 3. Update Version and Run Playbook

```bash
# Update to new version
ansible-playbook -i inventory.ini app-tomcat.yml -e "tomcat_version=10.1.21"
```

### 4. Migrate Applications

```bash
# Copy applications from backup
ansible tomcat_servers -i inventory.ini -m shell \
  -a "cp /opt/tomcat_backup/*/webapps/* /opt/tomcat/webapps/"
```

### 5. Restart Tomcat

```bash
ansible tomcat_servers -i inventory.ini -m systemd -a "name=tomcat state=restarted"
```

## Uninstalling Tomcat

```bash
# Stop service
ansible tomcat_servers -i inventory.ini -m systemd -a "name=tomcat state=stopped"

# Remove systemd service
ansible tomcat_servers -i inventory.ini -m file -a "path=/etc/systemd/system/tomcat.service state=absent"

# Remove Tomcat user
ansible tomcat_servers -i inventory.ini -m user -a "name=tomcat state=absent remove=yes"

# Remove Tomcat group
ansible tomcat_servers -i inventory.ini -m group -a "name=tomcat state=absent"

# Remove Tomcat directory
ansible tomcat_servers -i inventory.ini -m file -a "path=/opt/tomcat state=absent"

# Reload systemd
ansible tomcat_servers -i inventory.ini -m systemd -a "daemon_reload=yes"
```

## Performance Tuning

### Memory Optimization

Adjust memory settings based on your server resources:

```yaml
# For servers with 4GB RAM
tomcat_xms: "512m"
tomcat_xmx: "2048m"

# For servers with 8GB RAM
tomcat_xms: "1024m"
tomcat_xmx: "4096m"

# For servers with 16GB RAM
tomcat_xms: "2048m"
tomcat_xmx: "8192m"
```

### JVM Tuning Options

```yaml
tomcat_jvm_options:
  - "-XX:+UseG1GC"                    # Use G1 garbage collector
  - "-XX:MaxGCPauseMillis=200"        # Max GC pause time
  - "-XX:ParallelGCThreads=4"         # Number of GC threads
  - "-XX:ConcGCThreads=2"             # Concurrent GC threads
  - "-XX:+DisableExplicitGC"          # Disable explicit GC calls
  - "-Djava.security.egd=file:/dev/./urandom"  # Faster entropy source
```

### Connector Tuning

```yaml
tomcat_connector_max_threads: 400
tomcat_connector_min_spare_threads: 25
tomcat_connector_accept_count: 200
tomcat_connector_connection_timeout: 30000
tomcat_connector_keepalive_timeout: 30000
```

## Monitoring

### Health Check Endpoint

The playbook creates a basic health check that verifies Tomcat is running on the configured port.

### Custom Health Checks

Create a custom health check script:

```bash
# Create health check script
cat > health-check.sh << 'EOF'
#!/bin/bash
PORT=8080
HOST=localhost

# Check if Tomcat is responding
if curl -s -o /dev/null -w "%{http_code}" http://$HOST:$PORT >/dev/null 2>&1 | grep -q "200"; then
    echo "Tomcat is running and healthy"
    exit 0
else
    echo "Tomcat is not responding"
    exit 1
fi
EOF

chmod +x health-check.sh
```

### Systemd Service Monitoring

```bash
# Check service status
systemctl status tomcat

# Enable service monitoring with systemd
# Create a timer to check Tomcat health every minute
cat > /etc/systemd/system/tomcat-healthcheck.service << 'EOF'
[Unit]
Description=Tomcat Health Check

[Service]
Type=oneshot
ExecStart=/usr/bin/curl -s -o /dev/null -w "%{http_code}" http://localhost:8080 | grep -q "200"
EOF

cat > /etc/systemd/system/tomcat-healthcheck.timer << 'EOF'
[Unit]
Description=Run Tomcat health check every minute

[Timer]
OnCalendar=*:0/1

[Install]
WantedBy=timers.target
EOF

systemctl enable tomcat-healthcheck.timer
systemctl start tomcat-healthcheck.timer
```

## Integration with Other Tools

### Docker

If you want to run this in Docker containers:

```yaml
# docker-compose.yml
version: '3'
services:
  tomcat:
    image: tomcat:10.1.20-jdk17
    ports:
      - "8080:8080"
    environment:
      - JAVA_OPTS=-Xms512m -Xmx1024m
    volumes:
      - ./webapps:/usr/local/tomcat/webapps
    restart: unless-stopped
```

### Kubernetes

For Kubernetes deployments, consider using the Bitnami Tomcat Helm chart:

```bash
# Add Helm repo
helm repo add bitnami https://charts.bitnami.com/bitnami

# Install Tomcat
helm install tomcat bitnami/tomcat \
  --set image.tag=10.1.20 \
  --set javaOpts="-Xms512m -Xmx1024m" \
  --set tomcatPort=8080
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the Apache License, Version 2.0 - see the [LICENSE](LICENSE) file for details.

## Support

For issues or questions:
- Check the [Troubleshooting](#troubleshooting) section
- Review the [official Tomcat documentation](https://tomcat.apache.org/)
- Check the [Ansible documentation](https://docs.ansible.com/)

## References

- [Apache Tomcat Documentation](https://tomcat.apache.org/tomcat-10.1-doc/)
- [Ansible Documentation](https://docs.ansible.com/)
- [Tomcat Configuration Guide](https://tomcat.apache.org/tomcat-10.1-doc/config/)
- [Tomcat Security Guide](https://tomcat.apache.org/tomcat-10.1-doc/security-howto.html)

---

**Maintained by:** Carlos

**Last Updated:** 2024
