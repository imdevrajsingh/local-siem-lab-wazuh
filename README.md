# local-siem-lab-wazuh
A local SIEM lab setup using Ubuntu and Wazuh to monitor and analyze security events.
🧠 Local SIEM Lab Setup using Wazuh & Ubuntu



A hands-on project to build a local Security Information and Event Management (SIEM) lab using Wazuh on Ubuntu.
This project demonstrates how logs from systems can be collected, analyzed, and used to detect suspicious or malicious activities — just like in a real Security Operations Center (SOC).

📌 Project Overview



This project is designed to help beginners in cybersecurity understand how a SIEM works in real time.




Goal:
To set up a local SIEM environment where Wazuh Manager and Wazuh Agent communicate and generate alerts for different system events (like failed logins, file changes, etc.).

🧩 Tools & Technologies Used
Operating System: Ubuntu (latest version)
SIEM Tool: Wazuh (Manager + Agent)
Virtualization: VirtualBox
Terminal Tools: SSH, system logs, basic Linux commands
⚙️ Lab Architecture
+-------------------------+
|  Wazuh Manager (Ubuntu) |
|  - Collects logs        |
|  - Detects anomalies    |
|  - Generates alerts     |
+-----------+-------------+
            |
            |  Log Communication (Agent → Manager)
            |
+-----------v-------------+
|  Wazuh Agent (Ubuntu)   |
|  - Sends logs/events    |
|  - Monitored system     |
+-------------------------+

🧠 Step-by-Step Setup Guide
Step 1: Create Virtual Machines
Install VirtualBox.
Create two Ubuntu VMs:
VM 1: Wazuh Manager
VM 2: Wazuh Agent (or use the same VM for both in a small setup)

Step 2: Update & Upgrade System
Run the following commands on both systems:
sudo apt update && sudo apt upgrade -y

Step 3: Install Wazuh Manager
Run the installation commands for Wazuh Manager on the Manager VM:
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash wazuh-install.sh -a

This installs:
Wazuh Manager
Wazuh Dashboard
Wazuh Indexer
Once done, access the Wazuh Dashboard via your browser:
https://<manager-ip>

Step 4: Install Wazuh Agent
On the Agent VM, run:
curl -sO https://packages.wazuh.com/4.x/wazuh-agent-4.x.x.deb
sudo apt install ./wazuh-agent-4.x.x.deb

Then configure the agent to connect to your Wazuh Manager:
sudo nano /var/ossec/etc/ossec.conf

Locate the <server> section and add your manager’s IP address:
<server>
  <address>MANAGER_IP</address>
</server>

Save and start the Wazuh Agent:

sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

Step 5: Verify Communication
On the Wazuh Dashboard, go to:
Agents → Status
You should see your agent listed as active once it starts communicating.

Step 6: Generate Sample Events
Try creating system activities to test detection:

Failed SSH logins
File modification using touch or rm commands
System restarts or user logins

Check if these actions trigger alerts in the Wazuh Dashboard.

📊 What I Learned
How SIEM tools collect and analyze security logs.
The process of agent-manager communication in monitoring environments.
Basics of threat detection, alerting, and response.
Importance of centralized visibility in Security Operations Centers (SOCs).

📁 Repository Structure
📂 Local-SIEM-Lab-Wazuh
├── 📄 README.md              # Documentation
├── 📸 screenshots/           # Lab setup screenshots
├── 📜 setup-commands.txt     # Command reference
└── ⚙️ config-files/          # Example config files (optional)

💡 Future Improvements
Add Elasticsearch & Kibana integration for advanced visualization.
Connect multiple agents for centralized monitoring.
Automate setup using Bash or Terraform scripts.
Deploy in AWS EC2 instances for cloud-based SIEM setup.


🙌 Author
Devraj Singh
💼 Aspiring Cloud Security & Cybersecurity Professional
📧 [try.devraj.com@gmail.com or LinkedIn Profile Name: Devraj Singh (https://www.linkedin.com/in/devraj-singh-095489297/)]


