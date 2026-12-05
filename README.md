# Splunk Architecture, Components & Deployment Models

## 1. Introduction to Splunk

Splunk is a platform used to collect, process, index, search, monitor, and analyze machine-generated data.

Organizations use Splunk to monitor their IT infrastructure, investigate security incidents, detect suspicious activities, and perform threat hunting.

In a Security Operations Center (SOC), Splunk is commonly used as a SIEM (Security Information and Event Management) platform.

### Why do organizations use Splunk?

- Collect logs from different systems and devices.
- Monitor security events in real time.
- Detect suspicious activities.
- Investigate security incidents.
- Create dashboards and reports.
- Perform threat hunting.
- Correlate events from multiple sources.

---

## Splunk Component.
<img width="2400" height="1204" alt="image" src="https://github.com/user-attachments/assets/bb6ead4b-5025-428c-a63c-a8041d90fe0e" />

# Splunk Data Flow – Step-by-Step Process

## 1. Data Sources

### Step 1 – Data Collection

Data comes from different sources, such as:

- Windows Servers
- Linux Servers
- Firewalls
- Network Devices
- Applications
- Security Tools (EDR, IDS/IPS)

These devices generate logs and events that Splunk needs to collect.

**Example:**
A Windows server records a failed login attempt.

**In simple words:** Different devices generate data that Splunk needs to collect.

---

## 2. Forwarder

### Step 2 – Data Forwarding

- The Splunk Forwarder collects data from source machines (log sources).
- It sends the collected data to the Splunk Indexer.
- It continuously monitors log files and forwards new events.
- It transfers data without requiring the full Splunk Enterprise installation on every machine.

**Example:**
A Universal Forwarder installed on a Windows server collects Windows Event Logs and forwards them to the Indexer.

**In simple words:** The Forwarder is like a delivery person. It collects logs and delivers them to the Indexer.

---

## 3. Indexer

### Step 3 – Data Processing and Storage

- The Indexer receives data from Forwarders.
- It processes incoming data.
- It breaks data into individual events.
- It identifies timestamps and applies metadata.
- It indexes and stores the data so it can be searched later.

**Example:**
A Windows failed login event is received, processed, indexed, and stored so that a SOC analyst can search for it later.

**In simple words:** The Indexer is like a warehouse. It organizes and stores all the collected logs.

---

## 4. Search Head (GUI of Splunk)

### Step 4 – Searching and Analysis

- The Search Head provides the interface through which users interact with Splunk.
- Analysts write SPL (Search Processing Language) queries.
- It sends search requests to the Indexer.
- The Indexer searches the stored data and returns matching results.
- The Search Head displays results in tables, dashboards, and visualizations.

# 1. Deployment Model 
<img width="2400" height="1222" alt="image" src="https://github.com/user-attachments/assets/9686265d-784a-4ca2-876c-3136435f2634" />

This diagram explains how Splunk is deployed in an organization when multiple servers, applications, security devices, and SOC analysts need to use Splunk together.
The main idea is that Splunk does not always run on one computer. In a large organization, different Splunk components run on different servers and communicate with each other.
The diagram introduces three deployment models:
- Single Instance
- Distributed
- Clustered

### Single Instance Deployment
<img width="806" height="331" alt="image" src="https://github.com/user-attachments/assets/9cf715a5-7996-4c0d-a28a-2ea709ca486d" />

### Single Instance Deployment ( standalone deployment)

All the main Splunk functions run on one server:

- Data collection
- Data indexing and storage
- Searching
- Dashboard creation

**Why do organizations use it?**

- Easy to install and configure.
- Suitable for learning and testing.
- Good for small environments.
- Less infrastructure and maintenance.

**Example:**

Imagine you have a small company with:

- 10 computers.
- 1 firewall.
- 1 Windows server.

You install Splunk Enterprise on one machine and use it to collect, store, and search all the logs. Meaning - When we have indexer and search head in the same server  that becomes a single instance 

**Limitation:**

- If that server goes down, your Splunk service becomes unavailable. It also has limited capacity as data grows.
- It is used in lab environment or testing environment

### Distributed Deployment

<img width="1600" height="982" alt="image" src="https://github.com/user-attachments/assets/74d51d84-de43-483e-ab60-ed1e4e8b460f" />

### 2. Distributed Deployment

**What is it?**

A Distributed Deployment separates Splunk components across multiple machines. Meaning Indexer and Search head are deployed in 2 different server. 

For example:

- Multiple Forwarders collect logs.
- Multiple Indexers process and store logs.
- Search Heads provide search functionality.

**Why do organizations use it?**

- To handle larger volumes of logs.
- To separate workloads.
- To support multiple analysts.
- To improve performance.
- To scale infrastructure as data grows.

**Example:**

Imagine a company has:

- 2,000 computers.
- 50 Windows servers.
- 20 Firewalls.
- 10 SOC analysts.

Instead of using one Splunk server, the company deploys:

- Multiple Universal Forwarders.
- Three Indexers.
- One or more Search Heads.

Now data collection, indexing, and searching are handled by separate systems.

**In simple words:** Distributed Deployment means different Splunk components run on different servers and work together.

## 3 Clustered Deployment

### What is it?

Clustering means deploying multiple Splunk instances that work together as a coordinated group.

There are two important types:

### A. Indexer Cluster

Multiple Indexers work together to store and manage copies of data.

**Why do organizations use it?**

- Data replication.
- High availability.
- Fault tolerance.
- Scalability.

**Example:**

Imagine your organization has three Indexers:

- Indexer 1
- Indexer 2
- Indexer 3

If one Indexer goes down, the other available Indexers can continue providing access to replicated data, depending on the cluster configuration.

**In simple words:** An Indexer Cluster helps store multiple copies of data and maintain availability.

### B. Search Head Cluster

Multiple Search Heads work together to provide search services to analysts.

**Why do organizations use it?**

- High availability.
- Support for multiple analysts.
- Search service availability.
- Configuration consistency.

**Example:**

Imagine your organization has three Search Heads and 50 SOC analysts.

If one Search Head becomes unavailable, another available member can continue providing search services, subject to cluster health and configuration.

**In simple words:** A Search Head Cluster allows multiple Search Heads to work together and provide search services.

---

## Comparison of Splunk Deployment Models

| Deployment Model | Description | Common Use |
|---|---|---|
| Single Instance | Main Splunk functions run on one server | Small environments and labs |
| Distributed | Splunk components run on multiple servers | Medium and large environments |
| Clustered | Multiple Splunk instances work together as a coordinated cluster | Enterprise environments requiring availability and scalability |

**Important Note:** Clustering is not completely separate from distributed deployment. A clustered deployment is a type of distributed architecture that adds coordinated cluster functionality.

### License Master ; 
 License master (now called a license manager) is the central "referee" that holds your Splunk license and tracks how much data your Splunk servers are using. Central Splunk server that holds your license file and tracks how much daily data your other Splunk servers are using. 
 ### Simple Use Case: Splunk License Manager

Imagine a company has **5 Splunk servers** handling logs from different offices and purchases a **100 GB/day license**.

#### A. Without a License Manager

You would need to split the 100 GB/day license into five separate 20 GB/day licenses and install one on each server.

**Example:**

- Office A sends 30 GB of data.
- Office B sends 5 GB of data.
- The remaining offices send their respective data volumes.

Office A triggers a license warning because it exceeds its individual 20 GB limit, even though the company as a whole has only consumed 35 GB.

#### B. With a License Manager

Instead of installing separate licenses on all five servers, you upload the single **100 GB/day license** to one server (the License Manager).

Then, you connect the other four Splunk servers to it.

**Benefits:**

- All five servers share a centralized license pool.
- License usage is managed centrally.
- You don't need to upload or renew licenses individually on every server.
- License administration becomes easier.

### **What is we lost the connection of License master :** We will still have the data but we can't search 

## Hardware and Software Requirement: 

<img width="1553" height="704" alt="Screenshot 2026-12-05 at 12 53 43 PM" src="https://github.com/user-attachments/assets/aa6fa217-24b8-425d-b285-81880746226e" />

## Installing Splunk  -  Things to remember and understand 



- :8000 : It is accessible only in port 8000







## Understanding Splunk APP
- Applications that runs in Splunk
- Provides User interface
- Every App has specific sort of data and knowledge
- It may include custome dashboard for certain applications

### To get Apps --> Click on 9 dot's on the right corner --> click manager apps. 
--> Some important apps are : Network and Security , Security Compliance and Fraud , Vulnerability Scanning , SIEM , Sandbox Threat Intel , Network Access control , Investigative

#### Mostly we work with (most important) 
- Splunk Enterprise Security : ( To access you need to talk to Splunk sales team) : use cases including continuous security monitoring, advanced threat detection, compliance, incident investigation, forensics and incident response.
- Splunk Security Essential : 

### Data Ingestion and Parsing : 
- Different log sources including network data, application data and Vulnerability scanner data and much has diffrent log sources. It upto log collection (universal forwarder) goes to indexer and then Search head
- When it comes to data ingestion we can use a add-data to upload a .log file


# Data Ingestion and Parsing in SIEM Engineering

## What is it?

Data Ingestion and Parsing are two of the most important steps in SIEM Engineering.

In simple words:

- **Data Ingestion:** Collecting security logs from different devices and systems and bringing them into your SIEM.
- **Data Parsing:** Understanding those logs and organizing the information into meaningful fields so the SIEM can search, analyze, and detect threats.

Let's understand both concepts with a real SOC example.

---

## Data Ingestion – Collecting the Logs

Imagine you are a SIEM Engineer working for a company.

Your company has:

- 500 Windows computers.
- 50 Linux servers.
- 10 Firewalls.
- 1 EDR solution.

All these systems generate security logs.

For example:

- Windows generates login events.
- Linux generates SSH login events.
- Firewalls generate network traffic logs.
- EDR generates malware detection alerts.

Your job is to make sure these logs reach your SIEM platform, such as Splunk.

### Example: Data Ingestion

```text
Windows Computers ──┐
Linux Servers ──────┤
Firewalls ──────────┼──> Forwarders / Data Inputs
EDR Solutions ──────┘             |
                                  v
                            Splunk Indexers
                                  |
                                  v
                            Search Heads
```

**In simple words:** Data Ingestion means collecting logs from different sources and bringing them into your SIEM.

---

## Data Parsing – Understanding the Logs

Now imagine Splunk receives this raw Windows security event:

```text
2026-12-05 10:30:15
EventCode=4625
Computer=WORKSTATION-01
User=admin
SourceIP=192.168.1.50
Status=Failure
```

This is raw log data.

As a SIEM Engineer, you want Splunk to understand each piece of information separately.

After parsing, Splunk can identify:

| Field | Value |
|---|---|
| Timestamp | 2026-12-05 10:30:15 |
| EventCode | 4625 |
| Computer | WORKSTATION-01 |
| User | admin |
| SourceIP | 192.168.1.50 |
| Status | Failure |

Now you can search and analyze these fields.

### Example: Find Failed Login Attempts

```spl
index=windows EventCode=4625
| stats count by User, SourceIP
```

This helps a SOC analyst identify accounts and IP addresses generating failed login attempts.

**In simple words:** Data Parsing means converting raw logs into structured information that your SIEM can understand and analyze.

---

## 3.3 Why Are Both Important in SIEM Engineering?

| Data Ingestion | Data Parsing |
|---|---|
| Collects logs | Understands logs |
| Brings data into SIEM | Extracts meaningful fields |
| Ensures data reaches the SIEM | Makes data searchable and usable |
| Example: Collect Windows logs | Example: Extract username and source IP |

Think about it this way:

- If ingestion fails, your SIEM might not receive important security logs.
- If parsing fails, your SIEM might receive the logs but fail to correctly identify important fields.

---

## Real-World SOC Scenario

Imagine an attacker tries to log in to an employee's Windows account 100 times.

Here is how the SIEM handles the situation:

1. **Data Ingestion:** Windows sends the security events to Splunk.
2. **Data Parsing:** Splunk extracts the username, source IP, timestamp, and event code.
3. **Detection:** A correlation rule identifies repeated failed login attempts.
4. **Alert:** Splunk generates an alert for the SOC analyst.
5. **Investigation:** The analyst investigates the source IP and targeted account.

### Complete Process

```text
Log Generation
      |
      v
Data Ingestion
      |
      v
Data Parsing
      |
      v
Threat Detection
      |
      v
Alert Generation
      |
      v
SOC Investigation
```

---

## What Should You Learn as a SIEM Engineer?

1. **Log Sources:** Windows, Linux, Firewalls, EDR.
2. **Data Collection:** Universal Forwarders, Heavy Forwarders, APIs, Syslog.
3. **Data Ingestion:** Inputs, data routing, ingestion monitoring.
4. **Data Parsing:** Field extraction, timestamps, sourcetypes, event breaking.
5. **Data Normalization:** Mapping different log formats into consistent fields.
6. **Data Quality:** Missing fields, duplicate events, incorrect timestamps, and ingestion delays.

---
- **Data Ingestion** = Collecting the logs. We can either add logs via installing agent (UF) or uploading via upload files such as logs including DHCP , attacker logs and more. 
- **Data Parsing** = Understanding and organizing the logs.
- **Data Normalization** = Making data consistent across different log sources.
- **Threat Detection** = Using the collected and structured data to identify suspicious activity.

## Search Processing Language (SPL) : 
