# Deployment & Verification Commands

Reference commands used to deploy Wazuh 4.7.5 on Ubuntu 24.04 LTS (AWS EC2) and validate detection rules.

## 1. Wazuh Server Installation (Ubuntu 24.04 LTS)

Bypass the OS compatibility check on Ubuntu 24.04 LTS using `-i`:

```bash
sudo bash wazuh-install.sh --wazuh-indexer node-1 -i
```

Verify core services:

```bash
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-dashboard
```

> **Note:** On AWS EC2, bind the Wazuh Indexer to the instance's **private IP** (not the Elastic/public IP) to avoid `BindException` caused by AWS NAT.

## 2. Linux Agent Installation (Version Pinned)

Pin the agent version to match the Wazuh Manager (`4.7.5-1`) so registration succeeds:

```bash
sudo apt-get install wazuh-agent=4.7.5-1
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

## 3. Attack & Integrity Simulations

### SSH Brute-Force Simulation

Run repeated failed SSH attempts from the manager/attacker host against the Linux agent:

```bash
ssh fakeuser@<LINUX_AGENT_PRIVATE_IP>
```

Verify OS-level logging on the Linux agent:

```bash
sudo grep "fakeuser" /var/log/auth.log
```

### File Integrity Monitoring (FIM) Test

Simulate unauthorized file creation and deletion inside `/etc/`:

```bash
sudo touch /etc/hacker.txt
sudo rm /etc/hacker.txt
```
