# WAZUH SOC HOME LAB 
This is description of my WAZUH SOC LAB  it's  a A virtualized local Security Operations Center (SOC) home lab built using **Dockerized Wazuh SIEM** on Kali Linux to
monitor network traffic, collect logs from a target VM, and practice L1 alert triage.
I am using a Linux ubuntu  distro as victim as per my machine so it can work smoothly without a breakdown or running out of memory.
 ## LAB Architecture 
 In this I  have used three Linux distros two kali machines one is as a attacker & one is for detecting and monitoring. 
 For victim I am using Linux Ubuntu distro. 
 This environment is designed as an isolated, virtualized host-only/NAT network simulating an enterprise SOC ingestion pipeline:
 ```text
[ Attacker Node ]                    [ Victim Endpoint ]
Kali Linux (Nmap / CLI)  --TCP/IP-->  Ubuntu  VM
                                            │
                                (Syslog / Auth / Security Logs)
                                            │
                                            ▼
                             [ Dockerized Wazuh SIEM Stack ]
                         ┌─────────────────────────────────────┐
                         │  1. Wazuh Manager (Rule Engine)     │
                         │     • Decodes & parses raw logs     │
                         │     • Matches against XML rules     │
                         │     • Generates JSON alerts         │
                         │                                     │
                         │  2. Wazuh Indexer (OpenSearch)      │
                         │     • Indexes & stores JSON alerts  │
                         │     • Enables fast KQL/DSL queries  │
                         │                                     │
                         │  3. Wazuh Dashboard (Web UI)        │
                         │     • Visualizes alert severity     │
                         │     • Supports L1 triage & hunting  │
                         └─────────────────────────────────────┘
```
## A Quick Summary 
(This section  is for define how the lab works)
In this we are using VM for the distros to run .  As VMs (Kali Linux and Ubuntu ) isolate the attacker and victim nodes on
a private virtual network. This keeps all reconnaissance and exploitation traffic completely contained while mimicking separate enterprise endpoints.
The WAZUH lab is Running Wazuh in Docker containers keeps the three core services (**Manager, Indexer, and Dashboard**) isolated, lightweight, and 
easy to deploy, restart, or troubleshoot without breaking the host OS. IN the "## Screenshot " I have uploaded how the lab is works more specifically. 
I am using WAZUH because  Wazuh collects raw security logs from the endpoint, decodes and evaluates them against XML
detection rules, indexes the alerts in OpenSearch, and displays them in a web dashboard—the exact workflow an L1 SOC analyst uses daily.
The CLI and Nmap for to get familiar with Linux commandline and also  they generate controlled, realistic network telemetry (like port scans and service enumeration) 
so I can verify that detections fire accurately and practice distinguishing true positives from noise.
## Screenshots
In this section I have displayed the screenshots of my lab the screenshot are taken before connecting with victim OS and after connecting the victim OS .

1.This screenshot shows the CLI of kali distro the defender one where I  created the WAZUH Lab.In this screen it displays the Verified  official Wazuh Docker deployment directory on kali linux . 
confirming the single-node and multi-node Compose stacks, indexer-certs-creator for TLS setup, build-docker-images, and wazuh-agent assets were present and owned by the docker group.
<img width="1280" height="610" alt="WhatsApp Image 2026-12-27 at 1 24 18 PM" src="https://github.com/user-attachments/assets/48488c26-9fe0-4425-918e-34fd5c71c9a3" />

2.In second image it shows deployed single-node Wazuh SIEM stack from /home/rj/wazuh-docker/single-node using docker compose up -d,
bringing up the isolated single-node_default Docker network along with the three core containers: wazuh.indexer, wazuh.manager, and wazuh.dashboard.
the first command was because of a typo error as I spelled the 'coumpose'  insted of 'compose' so the massage shows the error.
<img width="1280" height="606" alt="WhatsApp Image 2026-12-27 at 1 33 28 PM" src="https://github.com/user-attachments/assets/7817778a-273c-4fc1-bfed-02ae05eedf0e" />

3.After bringing up the single-node Wazuh stack via docker compose up -d, verified that the wazuh.dashboard web UI was accessible at 
https://localhost/app/login. During initial login verification as admin, we are using the default ID and Password here but due to some typo we encountered an Invalid username or password error from the 
wazuh.indexer authentication backend—confirming container connectivity while flagging a credential mismatch to resolve before accessing the dashboard.
<img width="1280" height="558" alt="WhatsApp Image 2026-12-27 at 1 37 34 PM" src="https://github.com/user-attachments/assets/8d929c5b-6c87-460e-83c4-8d08270109af" />

4.In this image as we can after resolving the initial admin credential mismatch and the typos  on the login screen, accessed the Wazuh Dashboard → Explore → Discover view . This confirms 
end-to-end connectivity between wazuh.dashboard, wazuh.indexer, and wazuh.manager, enabling real-time log querying, alert inspection, and L1 triage.
<img width="1280" height="605" alt="WhatsApp Image 2026-12-27 at 1 43 41 PM" src="https://github.com/user-attachments/assets/731b29ce-4187-42e2-bef1-db7558a4b256" />

5.As we can see in the following image that  confirmes the  active log ingestion and rule enrichment in Wazuh Dashboard → Explore → Discover . The indexed event  demonstrates end-to-end parsing 
by wazuh-monitord and automatic compliance framework mapping inside wazuh-alerts-4.x-2026.12.27 . You can see the left sidebar field list in that we can see as it displays the 
agent.id, agent.name, decoder.name, full_log, rule.description, rule.groups , and compliance tags used for L1 alert triage and filtering.IN this the alert occurs
when I ran docker compose up -d and the wazuh.manager container came online, its internal monitoring daemon (wazuh-monitord) logged ossec: Manager started.. Wazuh decoded that 
event, matched it against Rule 502, enriched it with compliance mappings, and indexed it into OpenSearch as a searchable alert.The alert alert states it's date and time under the time section and also above
the graph shown in the image. 
<img width="1280" height="531" alt="WhatsApp Image 2026-12-27 at 1 43 41 PM (1)" src="https://github.com/user-attachments/assets/3a31e005-f458-4f4a-a19f-e48cc6ad214f" />

 The above screenshots are taken before connecting to a victim OS so the agent id states 000 in the image and the screenshots after this shows some comman attacks how I monitored the logs for it and the report. 





