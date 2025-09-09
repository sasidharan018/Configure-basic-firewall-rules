# Configure-basic-firewall-rules (Windows & Linux)
Elevate labs cybersecurity internship task-4: Setup and Use a Firewall on Windows/Linux

## Objective

To configure firewall rules on both **Windows 11** and **Kali Linux (UFW)** to block inbound traffic on **port 23 (Telnet)**, validate the rules using Telnet, and document the process with screenshots and commands.

## Environment Details

| Component        | Configuration                          |
|------------------|----------------------------------------|
| Host OS          | Windows 11                             |
| Guest OS         | Kali Linux (VMware)                    |
| Network Mode     | Bridged                                |
| Test Protocol    | Telnet (TCP port 23)                   |
| Firewall Tools   | Windows Defender Firewall, UFW         |


## Task 1: Windows Firewall Configuration

1. **Open Firewall Tool**  
   - Press `Win + R`, type `wf.msc`, and hit Enter.

2. **List Current Rules**  
   - Navigated to **Inbound Rules** and reviewed existing entries.

3. **Create Rule to Block Port 23**  
   - Clicked **New Rule > Port > TCP > Specific Port: 23**  
   - Selected **Block the connection**  
   - Applied to **Domain, Private, Public**  
   - Named the rule: `Block Telnet Port 23`

4. **Test from Kali Linux VM**  
   - command:
     ```bash
     telnet <Windows_Host_IP> 23
     ```
   - Result: `Unable to connect to remote host:Connection timed out`

5. **Remove the Rule**  
   - Located `Block Telnet Port 23` in Inbound Rules  
   - Right-clicked > **Delete**

6. **Screenshots**  
   - See `/screenshots/windows_firewall/` for GUI steps and test result.


##  Task 2: Linux UFW Configuration (Kali Linux)

1. **Check UFW Status**
   ```bash
   sudo ufw status verbose
   
2. **List Current Rules**
   ```bash
   sudo ufw status numbered
   
4. **Block Port 23**
   ```bash
   sudo ufw deny 23/tcp
   
5. **Test Locally**
   ```bash
   telnet localhost 23
   ```
   - Result: `Connection refused`

6. **Allow SSH (Port 22)**
   ```bash
   sudo ufw allow 22/tcp
   
7. **Remove Block Rule**
   ```bash
   sudo ufw delete deny 23/tcp
   
## Summary: How Firewalls Filter Traffic
Firewalls act as gatekeepers by:
- Inspecting packets based on IP, port, and protocol.
- Applying rules to allow or deny traffic.
- Filtering directionally: inbound (from outside) vs outbound (from inside).
- Enforcing policies based on zones, services, or user-defined rules.
This exercise demonstrates basic perimeter defense and validates rule enforcement across platforms.

## Learning Outcomes
By completing this task, the following skills and insights were gained:
- ✅ Practical Firewall Rule Creation: Learned how to configure inbound rules using both GUI (Windows) and CLI (Linux).
- ✅ Protocol-Specific Blocking: Understood how to block Telnet (port 23) and why it's commonly disabled in secure environments.
- ✅ Cross-Platform Testing: Validated firewall behavior using a Kali Linux VM to simulate external traffic.
- ✅ Rule Management: Practiced adding, verifying, and removing firewall rules safely.
- ✅ Security Awareness: Gained insight into how firewalls contribute to network hardening and intrusion prevention.
- ✅ Documentation Discipline: Captured screenshots and commands for reproducibility and reference.




