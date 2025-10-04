# 🤖 HyperSearch Agent - Cross-Platform AI Agent

[![Windows](https://img.shields.io/badge/Windows-10/11-blue.svg)](https://windows.com)
[![macOS](https://img.shields.io/badge/macOS-10.15+-green.svg)](https://apple.com/macos)
[![Linux](https://img.shields.io/badge/Linux-Ubuntu/RHEL/SUSE-red.svg)](https://linux.org)
[![Enterprise](https://img.shields.io/badge/enterprise-ready-orange.svg)](https://hypersearch.ai)

## 🌟 Cross-Platform AI Agent

HyperSearch Agent is a **production-ready, cross-platform agent** that enables seamless integration between the HyperSearch AI Platform and local systems. It provides secure task execution, real-time monitoring, and enterprise authentication across Windows, macOS, and Linux environments.

### ✨ Key Features

#### **🌐 Cross-Platform Support**
- **Windows** - Native Windows 10/11 support with MSI installer
- **macOS** - Universal binary for Intel and Apple Silicon Macs
- **Linux** - DEB/RPM packages for Ubuntu, RHEL, SUSE distributions
- **Consistent API** - Uniform interface across all platforms
- **Native Integration** - Platform-specific optimizations and features

#### **🔒 Enterprise Security**
- **Secure Communication** - TLS 1.3 encryption with certificate validation
- **Authentication Integration** - LDAP, SAML, OAuth2 support
- **Access Control** - Role-based permissions and task restrictions
- **Audit Logging** - Complete activity tracking for compliance
- **Encrypted Storage** - Secure local data and credential management

#### **🤖 Agent Capabilities**
- **Task Execution** - Execute commands and scripts safely
- **System Monitoring** - Real-time system metrics and health
- **File Operations** - Secure file access and manipulation
- **Network Communication** - Bi-directional communication with server
- **Auto-Discovery** - Automatic server discovery and registration
- **Health Checks** - Self-monitoring and error recovery

#### **📊 Enterprise Management**
- **Centralized Control** - Manage agents from HyperSearch Server
- **Mass Deployment** - Silent installation for enterprise rollout
- **Configuration Management** - Centralized configuration updates
- **Performance Analytics** - Agent performance and usage metrics
- **Remote Updates** - Automated agent updates and patching

## 🚀 Quick Start

### Windows Installation
```powershell
# Download and install MSI package
Invoke-WebRequest -Uri "https://releases.hypersearch.ai/agent/hypersearch-agent-windows-x64.msi" -OutFile "hypersearch-agent.msi"
msiexec /i hypersearch-agent.msi /quiet

# Start the agent service
Start-Service "HyperSearch Agent"
```

### macOS Installation
```bash
# Download and install PKG package
curl -L "https://releases.hypersearch.ai/agent/hypersearch-agent-macos-universal.pkg" -o hypersearch-agent.pkg
sudo installer -pkg hypersearch-agent.pkg -target /

# Start the agent daemon
sudo launchctl load /Library/LaunchDaemons/com.hypersearch.agent.plist
```

### Linux Installation
```bash
# Ubuntu/Debian
wget https://releases.hypersearch.ai/agent/hypersearch-agent-linux-amd64.deb
sudo dpkg -i hypersearch-agent-linux-amd64.deb

# RHEL/CentOS/Fedora
wget https://releases.hypersearch.ai/agent/hypersearch-agent-linux-x86_64.rpm
sudo rpm -i hypersearch-agent-linux-x86_64.rpm

# Start the agent service
sudo systemctl enable hypersearch-agent
sudo systemctl start hypersearch-agent
```

### Configuration
```yaml
# /etc/hypersearch-agent/config.yaml (Linux/macOS)
# C:\ProgramData\HyperSearch\Agent\config.yaml (Windows)

server:
  url: "https://hypersearch.your-domain.com"
  api_key: "your-agent-api-key"
  verify_ssl: true
  
agent:
  id: "auto-generated-unique-id"
  name: "My Agent"
  tags: ["production", "desktop"]
  max_concurrent_tasks: 5
  
security:
  enable_encryption: true
  allowed_operations:
    - "system_info"
    - "file_read"
    - "network_scan"
  restricted_paths:
    - "/etc/shadow"
    - "C:\\Windows\\System32\\config"

logging:
  level: "INFO"
  file: "/var/log/hypersearch-agent.log"
  max_size: "100MB"
  retention: 30
```

## 🏗️ Architecture

```mermaid
graph TB
    Server[🚀 HyperSearch Server] <--> Gateway[🌐 API Gateway]
    Gateway <--> Agent1[💻 Windows Agent]
    Gateway <--> Agent2[🍎 macOS Agent] 
    Gateway <--> Agent3[🐧 Linux Agent]
    
    Agent1 --> Tasks1[Task Executor]
    Agent1 --> Monitor1[System Monitor]
    Agent1 --> Auth1[Auth Module]
    
    Agent2 --> Tasks2[Task Executor]
    Agent2 --> Monitor2[System Monitor]
    Agent2 --> Auth2[Auth Module]
    
    Agent3 --> Tasks3[Task Executor]
    Agent3 --> Monitor3[System Monitor] 
    Agent3 --> Auth3[Auth Module]
    
    subgraph Security
        TLS[TLS 1.3 Encryption]
        Cert[Certificate Validation]
        RBAC[Role-Based Access]
    end
    
    subgraph Monitoring
        Metrics[Performance Metrics]
        Logs[Audit Logging]
        Health[Health Checks]
    end
```

## 🔧 Development

### Prerequisites
- **Python 3.9+** for core agent development
- **Go 1.19+** for performance-critical components
- **Node.js 16+** for installer UI components
- **Platform SDKs** (Windows SDK, Xcode, Linux dev tools)

### Local Development
```bash
# Clone the repository
git clone https://github.com/szarastrefa/HyperSearch-Agent.git
cd HyperSearch-Agent

# Set up development environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run in development mode
python src/main.py --dev --config config/dev.yaml
```

### Building Installers
```bash
# Build all platform installers
make build-all

# Build specific platform
make build-windows  # Creates MSI installer
make build-macos    # Creates PKG installer
make build-linux    # Creates DEB/RPM packages
```

### Testing
```bash
# Run all tests
python -m pytest tests/ -v

# Run platform-specific tests
python -m pytest tests/test_windows.py
python -m pytest tests/test_macos.py
python -m pytest tests/test_linux.py

# Integration tests
python -m pytest tests/integration/
```

## 🛠️ Enterprise Features

### **Silent Deployment**
```bash
# Windows (Group Policy)
msiexec /i hypersearch-agent.msi /quiet INSTALLDIR="C:\\HyperSearch" SERVER_URL="https://hypersearch.company.com"

# macOS (MDM)
sudo installer -pkg hypersearch-agent.pkg -target / -applyChoiceChangesXML choices.xml

# Linux (Ansible/Puppet)
sudo apt-get install -y hypersearch-agent
sudo systemctl enable hypersearch-agent
```

### **Configuration Management**
- **Centralized Config** - Push configuration from server
- **Policy Enforcement** - Ensure compliance with security policies
- **Template Management** - Configuration templates for different environments
- **Validation** - Automatic configuration validation and error reporting

### **Monitoring and Analytics**
- **Real-time Metrics** - CPU, memory, disk, network usage
- **Task Performance** - Execution times and success rates
- **Security Events** - Authentication failures and access violations
- **Health Dashboards** - Agent fleet health and performance overview

### **Security and Compliance**
- **Certificate Management** - Automatic certificate renewal
- **Access Auditing** - Complete audit trail for compliance
- **Privilege Separation** - Run with minimal required permissions
- **Sandboxing** - Isolate task execution from system

## 📊 Performance

### **System Requirements**
- **CPU**: 1 core minimum, 2+ cores recommended
- **RAM**: 512MB minimum, 1GB+ recommended
- **Disk**: 100MB installation, 1GB+ for logs and cache
- **Network**: Broadband connection for server communication

### **Performance Metrics**
- **Startup Time**: <5 seconds on modern systems
- **Memory Footprint**: <100MB average runtime usage
- **CPU Usage**: <2% during idle, <10% during task execution
- **Network Efficiency**: Compressed communication with batching

## 📚 API Reference

### **Agent Control API**
```python
# Get agent status
GET /api/agent/status

# Execute task
POST /api/agent/tasks
{
  "type": "system_info",
  "parameters": {},
  "timeout": 30
}

# Get system metrics
GET /api/agent/metrics

# Update configuration
PUT /api/agent/config
{
  "server_url": "https://new-server.com",
  "max_tasks": 10
}
```

### **Task Types**
- **system_info** - Gather system information
- **file_operations** - File read/write/execute
- **network_scan** - Network discovery and scanning
- **process_monitor** - Process monitoring and management
- **custom_script** - Execute custom scripts safely

## 🔒 Security

### **Communication Security**
- **TLS 1.3** - Latest encryption standards
- **Certificate Pinning** - Prevent man-in-the-middle attacks
- **Mutual Authentication** - Both server and agent verify identity
- **Message Signing** - Cryptographic verification of messages

### **Execution Security**
- **Sandboxing** - Isolate task execution
- **Permission Validation** - Verify task permissions before execution
- **Resource Limits** - Prevent resource exhaustion attacks
- **Code Signing** - Verify agent binary integrity

## 📋 Deployment Guides

- 📖 **[Windows Deployment](docs/deployment/windows.md)** - Enterprise Windows deployment
- 🍎 **[macOS Deployment](docs/deployment/macos.md)** - macOS deployment and MDM
- 🐧 **[Linux Deployment](docs/deployment/linux.md)** - Linux deployment and automation
- 🌐 **[Network Configuration](docs/network.md)** - Network setup and security
- 🔒 **[Security Configuration](docs/security.md)** - Security hardening guide

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### **Development Guidelines**
- **Cross-platform Code** - Ensure code works on all supported platforms
- **Security First** - Security review required for all changes
- **Testing** - Comprehensive tests for all platforms
- **Documentation** - Update docs for any API or behavior changes

## 📄 License

This project is licensed under the Enterprise License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

- **Documentation**: [docs.hypersearch.ai/agent](https://docs.hypersearch.ai/agent)
- **Issues**: [GitHub Issues](https://github.com/szarastrefa/HyperSearch-Agent/issues)
- **Enterprise Support**: enterprise@hypersearch.ai
- **Security Issues**: security@hypersearch.ai

---

**Ready for Enterprise Deployment** 🚀

*Cross-platform AI agent for distributed HyperSearch operations*