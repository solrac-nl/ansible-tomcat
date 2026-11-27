# Quick Start Guide: Deploy Tomcat with Ansible

## 🚀 Deploy Tomcat in 3 Steps

### Step 1: Prepare Your Environment

1. **Install Ansible** (if not already installed):
   ```bash
   # Ubuntu/Debian
   sudo apt update
   sudo apt install ansible
   
   # CentOS/RHEL
   sudo yum install epel-release
   sudo yum install ansible
   
   # macOS
   brew install ansible
   
   # Verify installation
   ansible --version
   ```

2. **Create Inventory File**:
   ```bash
   cp inventory.example inventory
   nano inventory
   ```
   
   Edit the file to include your servers:
   ```ini
   [tomcat_servers]
   your-server.example.com ansible_host=192.168.1.100
   
   [tomcat_servers:vars]
   ansible_user=ubuntu
   ansible_ssh_private_key_file=~/.ssh/id_rsa
   ```

### Step 2: Configure Tomcat (Optional)

Edit the variables file to customize your deployment:

```bash
nano vars/tomcat.yml
```

Key variables to consider:
- `tomcat_version` - Tomcat version (default: 10.1.20)
- `tomcat_port` - HTTP port (default: 8080)
- `java_package` - Java version (default: openjdk-17-jdk)
- `tomcat_xms` / `tomcat_xmx` - Memory settings
- `tomcat_manager_password` - Manager password (CHANGE THIS!)

### Step 3: Deploy Tomcat

Run the playbook:

```bash
ansible-playbook -i inventory app-tomcat.yml
```

That's it! Tomcat will be installed and configured automatically.

## ✅ Verify Deployment

After the playbook completes, verify Tomcat is running:

```bash
# Check service status
ansible tomcat_servers -i inventory -m systemd -a "name=tomcat state=status"

# Test HTTP access
curl http://your-server.example.com:8080

# Access Manager UI
# http://your-server.example.com:8080/manager/html
# Username: admin
# Password: admin123 (or whatever you set in vars/tomcat.yml)
```

## 📝 Common Commands

| Command | Description |
|---------|-------------|
| `ansible-playbook -i inventory app-tomcat.yml` | Deploy Tomcat |
| `ansible-playbook -i inventory app-tomcat.yml -e "tomcat_port=9090"` | Deploy with custom port |
| `ansible-playbook -i inventory app-tomcat.yml --tags "tomcat"` | Run only Tomcat tasks |
| `ansible-playbook -i inventory app-tomcat.yml --skip-tags "firewall"` | Skip firewall configuration |
| `ansible tomcat_servers -i inventory -m systemd -a "name=tomcat state=restarted"` | Restart Tomcat |

## 🔧 Troubleshooting

### Connection Issues

```bash
# Test SSH connectivity
ansible all -i inventory -m ping

# If connection fails, check:
# 1. SSH keys are set up correctly
# 2. Inventory file has correct host and credentials
# 3. Firewall allows SSH (port 22)
```

### Permission Issues

```bash
# Run with sudo
ansible-playbook -i inventory app-tomcat.yml -b

# Or configure sudo in inventory
[tomcat_servers:vars]
ansible_become=true
ansible_become_method=sudo
ansible_become_user=root
```

### Java Not Found

```bash
# Install Java manually on target servers
ansible tomcat_servers -i inventory -m apt -a "name=openjdk-17-jdk state=present" -b

# Or specify different Java version
ansible-playbook -i inventory app-tomcat.yml -e "java_package=openjdk-11-jdk"
```

## 📊 What Gets Installed

The playbook automates the following:

1. ✅ **System Preparation**
   - Updates package cache
   - Installs required packages (wget, curl, tar, etc.)

2. ✅ **Java Installation**
   - Installs OpenJDK (configurable version)
   - Sets JAVA_HOME

3. ✅ **Tomcat Installation**
   - Downloads Tomcat archive
   - Extracts to /opt/tomcat
   - Creates symlink to current version
   - Creates dedicated tomcat user

4. ✅ **Configuration**
   - Systemd service file
   - server.xml (connectors, ports, SSL)
   - web.xml (servlet mappings)
   - context.xml (context settings)
   - tomcat-users.xml (authentication)
   - catalina.sh (JVM settings)
   - setenv.sh (environment variables)

5. ✅ **Security**
   - Removes default webapps (optional)
   - Sets proper file permissions
   - Configures firewall (optional)

6. ✅ **Service Management**
   - Enables systemd service
   - Starts Tomcat
   - Verifies health

## 🎯 Next Steps

1. **Deploy Applications**: Copy WAR files to `/opt/tomcat/webapps/`
2. **Configure SSL**: Set `tomcat_enable_ssl=true` and provide certificate
3. **Set Up Proxy**: Configure Nginx/Apache in front of Tomcat
4. **Monitor**: Set up monitoring for Tomcat
5. **Scale**: Add more servers to your inventory

## 📚 Documentation

For detailed documentation, see:
- **[Full Documentation](README.md)** - Complete guide with all options
- **[Configuration Reference](vars/tomcat.yml)** - All configurable variables
- **[Troubleshooting Guide](README.md#troubleshooting)** - Common issues and solutions

## 💡 Tips

- **For Production**: Use Ansible Vault for passwords
- **For Multiple Environments**: Use different inventory files
- **For Custom Configs**: Modify the template files in the `templates/` directory
- **For Performance**: Adjust memory settings based on your server resources

---

**Need help?** Check the [full documentation](README.md) or run with `-vvv` for verbose output.
