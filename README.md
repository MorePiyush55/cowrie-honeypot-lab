# Basic Honeypot Project Using Cowrie

## 📋 Project Overview

This project demonstrates the implementation and deployment of a Cowrie honeypot within a simulated enterprise network environment. The primary objective is to capture and analyze attacker tactics, techniques, and procedures (TTPs) while maintaining the security of operational systems through deception technology.

## 🎯 Objectives

- Deploy a Cowrie honeypot to attract and engage potential attackers
- Capture detailed logs of attacker activities and behaviors
- Integrate with Splunk for centralized log analysis and visualization
- Analyze attack patterns to enhance defensive strategies
- Simulate a realistic enterprise network environment

## 🏗️ System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Splunk Log    │    │     Central     │    │   Simulated     │
│   Collector     │◄───┤     Router      ├───►│    Hacker       │
│                 │    │ 192.168.75.1    │    │ 192.168.75.224  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Active Dir.   │    │    Cowrie       │    │   Client VMs    │
│ 192.168.75.227  │    │   Honeypot      │    │ Linux: .229     │
│                 │    │ 192.168.75.221  │    │ Windows: .232   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🔧 System Requirements

### Host Environment
- **Host OS:** Windows
- **Virtualization:** VMware
- **Guest OS:** Kali Linux (Latest Rolling Release)
- **Network:** NAT or Bridged configuration

### Dependencies
- Python 3.x
- Git
- Virtual environment support
- Development tools and libraries

## 🚀 Installation Guide

### Step 1: System Update
```bash
sudo apt update && sudo apt upgrade
```

### Step 2: Install Dependencies
```bash
sudo apt install git python3-venv python3-pip libssl-dev libffi-dev build-essential -y
```

### Step 3: Clone Cowrie Repository
```bash
git clone https://github.com/cowrie/cowrie.git
cd cowrie
```

### Step 4: Setup Virtual Environment
```bash
python3 -m venv cowrie-env
source cowrie-env/bin/activate
```

### Step 5: Install Python Requirements
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Step 6: Start the Honeypot
```bash
bin/cowrie start
```

## 🧪 Testing & Simulation

### Testing Honeypot Functionality
To verify the honeypot is running correctly:
```bash
ssh root@127.0.0.1 -p 2222
```

### Simulating Attacks
1. **Port Scanning:** Use nmap to scan for open ports
2. **SSH Brute Force:** Attempt multiple login combinations
3. **Command Execution:** Execute various commands within the honeypot environment

## 📊 Log Analysis

### Real-time Log Monitoring
```bash
tail -f ~/cowrie/var/log/cowrie/cowrie.json
```

### Log Location
Detailed logs are stored in:
```
~/cowrie/var/log/cowrie/cowrie.json
```

### Splunk Integration
- Logs are automatically forwarded to Splunk for centralized analysis
- Custom dashboards display attack patterns, IP addresses, and command execution
- Real-time alerting for suspicious activities

## 📈 Project Outcomes

### ✅ Successful Deployments
1. **Honeypot Installation:** Cowrie successfully deployed on 192.168.75.221
2. **Attack Capture:** Successfully logged attack attempts from simulated attacker (192.168.75.224)
3. **Traffic Isolation:** All malicious traffic redirected away from production systems
4. **Log Integration:** Seamless integration with Splunk for analysis

### 📊 Analysis Results
- **Brute Force Detection:** Multiple consecutive failed login attempts identified
- **Command Tracking:** Detailed logs of all commands executed by attackers
- **Session Metadata:** Complete session information including duration and source IPs
- **TTP Analysis:** Clear insights into attacker methodologies

## 🔒 Security Benefits

### Threat Detection
- Early detection of attack attempts
- Real-time monitoring of malicious activities
- Detailed forensic data collection

### Network Protection
- Diversion of attackers from valuable assets
- Isolation of threats in controlled environment
- Enhanced overall network visibility

## 🎓 Learning Outcomes

This project demonstrates:
- Practical implementation of deception technology
- Integration of security tools for comprehensive monitoring
- Analysis of cyber attack patterns and methodologies
- Importance of layered security approaches

## 📝 Key Features

- **SSH/Telnet Emulation:** Realistic service emulation to attract attackers
- **Comprehensive Logging:** JSON-formatted logs with detailed event information
- **Splunk Integration:** Centralized log analysis and visualization
- **Network Isolation:** Safe analysis environment without production system risks
- **Real-time Monitoring:** Immediate detection and logging of attack attempts

## 🔍 Future Enhancements

- Integration with additional honeypot services (HTTP, FTP, etc.)
- Machine learning-based attack pattern recognition
- Automated threat intelligence generation
- Integration with SIEM platforms beyond Splunk
- Advanced deception techniques implementation

## 📚 References

- [Cowrie Official Repository](https://github.com/cowrie/cowrie)
- [Splunk Documentation](https://docs.splunk.com/)
- [Honeypot Best Practices](https://www.sans.org/reading-room/whitepapers/detection/honeypots-tracking-hackers-37090)

## 🤝 Contributing

This project serves as an educational demonstration of honeypot technology. For improvements or suggestions, please consider:
- Code optimization
- Additional attack simulation scenarios
- Enhanced logging capabilities
- Integration with other security tools

---

**⚠️ Disclaimer:** This project is for educational and research purposes only. Ensure proper authorization before deploying honeypots in any network environment.