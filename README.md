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

## Installing Splunk and managing 
# 1. Introduction to Splunk Search & Reporting App

## What is it?

The **Search & Reporting App** is the default interface in Splunk used to search, analyze, and investigate collected log data.

It provides several functionalities that help SOC analysts and SIEM engineers search, filter, and understand security events more efficiently.

## Key Functionalities

When accessing the Search & Reporting App, you will find the following features:

1. **Search Bar:** Allows you to write and execute SPL (Search Processing Language) queries to search, filter, and aggregate log data.

2. **Time Picker:** Allows you to select a specific time range for your searches, such as the last 15 minutes, last 24 hours, or a custom time range.

3. **Search History:** Displays previously executed search queries, allowing you to revisit and reuse searches.

4. **Data Summary:** Provides an overview of the available data in Splunk, including:
   - **Hosts:** Systems or devices generating logs.
   - **Sources:** Where the log data originates.
   - **Sourcetypes:** Categories that identify the format and structure of incoming data.


# 2. Understanding Splunk Deployment Architecture

## What is it?

Before setting up a Splunk environment, it is important to understand how **Splunk's deployment architecture** works.

Splunk deployment architecture consists of multiple components that work together to collect, forward, store, search, and analyze machine-generated data.

In a SOC environment, these components help security analysts monitor logs, investigate security incidents, and detect potential threats.

## Main Components

1. **Universal Forwarder (UF):** Collects log data from endpoints, servers, and other systems and forwards it to Splunk.

2. **Heavy Forwarder (HF):** Collects, processes, filters, and forwards data to indexers. It can also perform parsing and data routing.

3. **Indexer:** Receives incoming data, processes and indexes it, and stores it so that it can be searched later.

4. **Search Head:** Provides the interface where analysts run SPL queries, create dashboards, investigate events, and generate reports.

5. **Deployment Server:** Centrally manages and distributes configurations and apps to Universal Forwarders.

6. **Cluster Manager:** Manages indexer clustering, including data replication and cluster health.

7. **License Manager:** Monitors Splunk license usage and ensures that the environment stays within its licensed ingestion limits.

## How Does It Work in a SOC Environment?

Let's understand the basic flow:

1. Endpoints, servers, firewalls, and other security devices generate logs.
2. Universal Forwarders collect logs from these systems.
3. Forwarders send the collected data to Heavy Forwarders or directly to Indexers.
4. Indexers process, index, and store the incoming data.
5. Search Heads allow SOC analysts and SIEM engineers to search and investigate indexed data using SPL.

### Example

Imagine an organization with:

- 500 Windows endpoints
- 50 Linux servers
- 10 Firewalls
- 1 EDR solution

All these systems generate security logs. Splunk collects and indexes these logs so that SOC analysts can monitor activity, investigate suspicious behavior, and detect potential security threats.

**Note:** Not every Splunk deployment requires all these components. The architecture depends on the organization's size, data ingestion volume, performance requirements, and availability needs.
<img width="1147" height="214" alt="image" src="https://github.com/user-attachments/assets/f80d9649-554c-4f7b-9f86-52b044550728" />





# 3. Splunk Architecture Components

Splunk deployment architecture consists of several components that work together to collect, process, store, and analyze machine-generated data.

Let's understand the major components and their roles in a SOC environment.

## 1. Forwarders

Splunk Forwarders are lightweight agents installed on endpoints and servers to collect and send log data to Splunk.

They are essential in both small and large-scale environments where logs are generated across multiple systems.

There are two main types of forwarders:

- **Universal Forwarder (UF):** A lightweight agent that collects and forwards raw data to Splunk. It has limited processing capabilities.
- **Heavy Forwarder (HF):** A more powerful forwarder that can parse, filter, modify, and route data before forwarding it to indexers.

### SOC Example

Imagine an organization with 500 Windows endpoints and 50 Linux servers.

Universal Forwarders can be installed on these systems to collect security logs and forward them to Splunk for monitoring and investigation.

**Official Documentation:**
- [Universal Forwarder](https://help.splunk.com/en/splunk-cloud-platform/forward-and-process-data/universal-forwarder-manual/9.2/about-the-universal-forwarder/about-the-universal-forwarder)
- [Heavy Forwarder](https://help.splunk.com/en/splunk-enterprise/forward-and-process-data/forwarding-and-receiving-data/9.2/deploy-heavy-and-light-forwarders/deploy-a-heavy-forwarder)

## 2. Indexers

Splunk Indexers are responsible for receiving, processing, indexing, and storing incoming data from forwarders.

When data reaches an indexer:

1. It receives incoming log data.
2. It processes and parses the data.
3. It creates searchable events.
4. It stores the data in a structure called an **index**.

This allows SOC analysts to efficiently search, retrieve, and correlate events from different data sources.

### SOC Example

Imagine a firewall generates thousands of logs related to network traffic.

The indexer processes and stores these logs, allowing analysts to investigate suspicious IP addresses, unusual connections, and potential network attacks using SPL.

## 3. Search Head

The Search Head is the component that SOC analysts and SIEM engineers interact with to search and investigate log data.

It communicates with indexers to retrieve search results and presents the information through dashboards, reports, and alerts.

### Key Responsibilities

- Execute SPL queries.
- Search and retrieve indexed data.
- Create dashboards and reports.
- Configure alerts and scheduled searches.
- Perform search-time field extraction.
- Correlate events from different data sources.
- Visualize suspicious activities and security trends.

### What is Search-Time Parsing?

Splunk primarily uses search-time field extraction to transform raw events into meaningful, searchable fields.

For example, consider the following raw log:

`Failed login attempt from 192.168.1.10 for user admin`

During a search, Splunk can extract meaningful fields such as:

- `src_ip = 192.168.1.10`
- `user = admin`
- `action = failed_login`

This allows analysts to search and investigate specific fields without manually reading every raw event.

**Important:** Search-time field extraction does not mean that Splunk stores every event as completely unprocessed raw data. Splunk performs parsing and indexing operations during data ingestion as well.

## 4. Deployment Server

The Deployment Server is a centralized management component used to distribute configurations, apps, and updates to multiple Splunk Universal Forwarders.

Instead of manually configuring every forwarder, SIEM engineers can manage configurations centrally.

### Key Responsibilities

- Distribute configuration files.
- Deploy apps and technology add-ons (TAs).
- Manage multiple Universal Forwarders.
- Update input and output configurations.
- Maintain consistent configurations across endpoints.

### SOC Example

Imagine an organization with 500 Windows endpoints running Universal Forwarders.

As a SIEM engineer, you need to configure all forwarders to collect Windows Security Event Logs.

Instead of manually configuring all 500 systems, you can use the Deployment Server to distribute the required configurations.

## 5. Deployment Architecture: Standalone vs. Distributed

In smaller environments or training labs, the Indexer and Search Head roles can run on the same Splunk instance.

However, in larger enterprise environments, these roles are often separated across different servers.

### Standalone Environment

- One Splunk instance performs both Indexer and Search Head roles.
- Suitable for learning, testing, and smaller environments.
- Simpler to manage.

### Distributed Environment

- Multiple Indexers handle data ingestion and storage.
- One or more Search Heads handle searches and visualizations.
- Forwarders collect and send logs from different systems.
- Deployment Server manages forwarder configurations.

This architecture provides better scalability and performance for large organizations.

## Key Takeaway

As a SIEM Engineer, understanding these components is important because each one performs a different responsibility:

| Component | Main Responsibility |
|---|---|
| Universal Forwarder | Collects and forwards logs |
| Heavy Forwarder | Processes and forwards logs |
| Indexer | Processes, indexes, and stores data |
| Search Head | Searches and analyzes data |
| Deployment Server | Centrally manages forwarder configurations |

Understanding how these components communicate with each other helps you troubleshoot ingestion issues, manage data sources, and maintain a reliable Splunk environment.


<img width="1147" height="407" alt="image" src="https://github.com/user-attachments/assets/baf1dbc6-63ce-4783-9f94-c213d8e19c76" />



## 4. Deployment Server

Managing a few Universal Forwarders is relatively simple. However, managing hundreds or thousands of forwarders manually becomes challenging.

A **Splunk Deployment Server** is an optional centralized management component used to manage multiple Splunk instances, particularly Universal Forwarders.

It allows SIEM engineers to remotely configure, update, and manage forwarders without logging in to each system individually.

### How Does It Work?

Imagine an organization with servers and endpoints distributed across different offices throughout the country.

All these systems generate logs that need to be forwarded to a centralized Splunk environment.

Instead of manually configuring every forwarder, the Deployment Server acts as a central manager that distributes configurations to the forwarders.

### Key Responsibilities

- Centrally manage multiple Universal Forwarders.
- Distribute configuration files and updates.
- Manage input and output configurations.
- Deploy apps and technology add-ons (TAs).
- Keep forwarder configurations consistent across the environment.

### SOC Example

Imagine an organization with 1,000 Windows endpoints across multiple locations.

As a SIEM Engineer, you need to collect Windows Security Event Logs from all these endpoints.

Using the Deployment Server, you can:

1. Create a configuration to collect Windows Security Event Logs.
2. Assign that configuration to the appropriate forwarders.
3. Distribute the configuration centrally.
4. Monitor and manage forwarder configurations.

This eliminates the need to manually configure all 1,000 endpoints.

### Why Is It Important?

In a large SOC environment, centralized forwarder management simplifies log collection and ensures that endpoints maintain consistent configurations.

**Official Documentation:**
[Splunk Deployment Server Architecture](https://help.splunk.com/en/splunk-enterprise/administer/update-your-deployment/9.3/deployment-server-and-forwarder-management/deployment-server-architecture)


## Linux deployment : 

## 5. Installing Splunk Enterprise

Splunk supports major operating systems, including Windows and Linux, and provides a straightforward installation process.

You can install Splunk Enterprise on your local machine or a server to start collecting, searching, and analyzing machine-generated data.

### Installation Steps

1. Create an account on the official Splunk website.
2. Visit the Splunk Enterprise download page.
3. Select your operating system (Windows or Linux).
4. Download the appropriate installation package.
5. Follow the installation instructions for your operating system.
6. Launch Splunk and access the web interface.

### Official Download

[Download Splunk Enterprise](https://www.splunk.com/en_us/download/splunk-enterprise.html?locale=en_us)

**Note:** Installation time depends on your system specifications and environment. A basic installation can often be completed in under 10 minutes.
<img width="525" height="130" alt="image" src="https://github.com/user-attachments/assets/c1dce42a-dccf-4284-846f-9230d9e5a31e" />


## 6. Connecting to the Splunk Lab Environment

**Note:** You are not required to create a Splunk account or download Splunk Enterprise during this activity. All the necessary installation files are already available in the lab environment.

### Starting the Lab Machine

This activity focuses on installing and configuring Splunk Enterprise on a Linux machine.

Follow these steps to connect to the lab:

1. Click the **Start Lab Machine** button.
2. The virtual machine (VM) will start in Split Screen View on the right side of the screen.
3. Wait a few minutes for the VM to finish booting.
4. Once the machine is ready, you can begin working with the Linux environment.

### Troubleshooting Splunk

If Splunk stops responding during the lab, restart the Splunk service using the following command as `root`:

```bash
/opt/splunk/bin/splunk restart
```

Wait a few minutes for Splunk to restart completely.

### Splunk Installer Location

For convenience, the Splunk Enterprise installer has already been downloaded and is available at:

```bash
~/Downloads/splunk
```

You can access this directory to locate the installation package during the setup process.

## 7. Installing Splunk Enterprise on Linux

Let's begin installing Splunk Enterprise on the Linux lab machine.

### Step 1: Navigate to the Splunk Directory

Open the terminal and navigate to the directory containing the Splunk installer.

```bash
cd ~/Downloads/splunk
```

### Step 2: Switch to the Root User

Switch to the root user to perform the installation.

```bash
sudo su
```

### Step 3: Extract the Splunk Installer

Use the `tar` command to extract the Splunk installation package into the `/opt` directory.

```bash
tar -xvzf splunk*.tgz -C /opt
```

**Explanation:**

- `tar`: Used to extract archived files.
- `-x`: Extract files from an archive.
- `-v`: Display extracted files.
- `-z`: Decompress a gzip-compressed archive.
- `-f`: Specify the archive filename.
- `-C /opt`: Extract the files into the `/opt` directory.

After extraction, Splunk Enterprise will be available under:

```bash
/opt/splunk
```

### Important Security Note

Although this lab uses the `root` user to manage Splunk, running Splunk with root privileges is not recommended in production environments.

Instead, create a dedicated, low-privileged user account to manage Splunk services.

This account should have:

- Permission to read the required log files.
- Permission to manage Splunk operations.
- Only the minimum privileges necessary.
- No unnecessary administrative privileges.

**Why is this important?**

Running Splunk with root privileges increases the potential impact if the Splunk service or one of its components is compromised.

Following the principle of least privilege helps reduce security risks.


## 8. Splunk Installation – Practical Example

Let's walk through the actual terminal commands used to install Splunk Enterprise on the Linux lab machine.

### Step 1: Navigate to the Splunk Directory

```bash
ubuntu@coffely:~$ cd Downloads/splunk
```

### Step 2: Verify the Installation Files

Use the `ls` command to list the available files.

```bash
ubuntu@coffely:~/Downloads/splunk$ ls

splunk_installer.tgz
splunkforwarder.tgz
```

**Explanation:**
- `splunk_installer.tgz`: Splunk Enterprise installation package.
- `splunkforwarder.tgz`: Splunk Universal Forwarder installation package.

### Step 3: Switch to Root User

```bash
ubuntu@coffely:~/Downloads/splunk$ sudo su
```

### Step 4: Extract Splunk Enterprise

Use the following command to extract the installer into `/opt`.

```bash
root@coffely:~/Downloads/splunk# tar xvzf splunk_installer.tgz -C /opt
```

### Expected Output

```bash
splunk/
splunk/splunk-9.0.3-dd0128b1f8cd-linux-2.6-x86_64-manifest
...
```

**Explanation:**

- `tar`: Extracts archived files.
- `x`: Extracts files.
- `v`: Displays extracted files.
- `z`: Decompresses gzip files.
- `f`: Specifies the archive filename.
- `-C /opt`: Extracts the files into the `/opt` directory.

### Verify Installation Directory

After extraction, Splunk Enterprise should be available at:

```bash
/opt/splunk
```

**Note:** The lab also includes the Universal Forwarder installer. It is separate from Splunk Enterprise and is used to collect and forward logs from other systems.


## 9. Starting Splunk Enterprise

After extracting the Splunk installer, all the necessary binaries and files are available on the Linux machine.

Now, let's start Splunk Enterprise for the first time.

### Step 1: Navigate to the Splunk Binary Directory

```bash
cd /opt/splunk/bin
```

### Step 2: Start Splunk and Accept the License

Run the following command:

```bash
./splunk start --accept-license
```

**Explanation:**

- `./splunk`: Executes the Splunk command-line utility.
- `start`: Starts the Splunk service.
- `--accept-license`: Automatically accepts the Splunk software license agreement.

### Step 3: Create an Administrator Account

During the first startup, Splunk will ask you to create an administrator account.

Example:

```shell-session
root@coffely:~/Downloads/splunk/# cd /opt/splunk/bin

root@coffely:/opt/splunk/bin# ./splunk start --accept-license

This appears to be your first time running this version of Splunk.

Splunk software must create an administrator account during startup.

Create credentials for the administrator account.

Please enter an administrator username: admin

Please enter a new password:
Please confirm new password:

Waiting for web server at http://127.0.0.1:8000 to be available........ Done

The Splunk web interface is at http://coffely:8000
```

**Important:**
- Create a username and strong password.
- The password must contain at least 8 printable ASCII characters.
- Password characters will not appear on the terminal while typing.
- Keep your credentials safe because you will need them to access Splunk Web.

## 10. Accessing Splunk Web

Congratulations! Splunk Enterprise is now installed and running on your Linux machine.

You can access the Splunk Web interface through your browser.

### Option 1: Access from the Lab VM

Open the browser inside the virtual machine and navigate to:

```text
http://coffely:8000
```

### Option 2: Access Using the Machine IP

If you are connected to the lab VPN, you can access Splunk directly from your local browser using:

```text
http://MACHINE_IP:8000
```

Replace `MACHINE_IP` with your actual lab machine IP address.

### Default Splunk Web Port

Splunk Web uses the following default port:

| Service | Default Port |
|---|---|
| Splunk Web | 8000 |

### Login to Splunk

1. Open the Splunk Web URL.
2. Enter the administrator username you created during installation.
3. Enter your password.
4. Click **Sign In**.

You should now be able to access the Splunk dashboard.

**Key Takeaway:** Splunk Enterprise is installed and running. You can now use Splunk Web to search logs, analyze events, create dashboards, and perform SIEM operations.


# 11. Managing Splunk Through the Command Line Interface (CLI)

Now that Splunk Enterprise is installed, it is important to understand some essential commands used to manage Splunk through the Command Line Interface (CLI).

These commands are executed from the following directory:

```bash
/opt/splunk/bin
```

## 1. Splunk Start

The `splunk start` command is used to start the Splunk server.

It starts the necessary Splunk processes and allows the server to receive incoming data.

If Splunk is already running, executing this command will have no effect on the running instance.

**Command:**

```bash
./splunk start
```

### Example

```shell-session
root@coffely:/opt/splunk/bin# ./splunk start

Splunk> Finding your faults, just like mom.

Checking prerequisites...
    Checking http port [8000]: open
    Checking mgmt port [8089]: open
    Checking appserver port [127.0.0.1:8065]: open
    Checking kvstore port [8191]: open
    Checking configuration... Done.

The Splunk web interface is at http://coffely:8000
```

## 2. Splunk Stop

The `splunk stop` command is used to stop the Splunk server and its running processes.

**Command:**

```bash
./splunk stop
```

**Use Case:** Useful when performing maintenance or shutting down a Splunk instance.

## 3. Splunk Restart

The `splunk restart` command stops and starts the Splunk server.

It is commonly used after making configuration changes that require a restart.

**Command:**

```bash
./splunk restart
```

**Use Case:** Useful when applying configuration changes or troubleshooting Splunk services.

## 4. Splunk Enable Boot-Start

The `splunk enable boot-start` command configures Splunk to start automatically whenever the Linux system boots.

**Command:**

```bash
./splunk enable boot-start
```

**Use Case:** Useful in production environments where Splunk needs to start automatically after a server reboot.

## 5. Splunk Status

The `splunk status` command checks whether Splunk is currently running.

It displays information about the Splunk server processes and their process IDs (PIDs).

**Command:**

```bash
./splunk status
```

### Example

```shell-session
root@coffely:/opt/splunk/bin# ./splunk status

splunkd is running (PID: 45852).
splunk helpers are running (PIDs: 45853 46296 46305 46414 46511 46786).
```

**Explanation:**

- `splunkd`: The main Splunk server process.
- `PID`: Process ID assigned to a running process.
- `splunk helpers`: Supporting processes used by Splunk.

## 6. Splunk Add Oneshot

The `splunk add oneshot` command is used to ingest a single file into a Splunk index.

This is useful for testing purposes or manually ingesting individual log files.

**Command:**

```bash
./splunk add oneshot /path/to/logfile -index yourindex
```

**Example:**

```bash
./splunk add oneshot /var/log/auth.log -index security
```

**Explanation:**

- `add oneshot`: Ingests a file once.
- `/var/log/auth.log`: Path to the log file.
- `-index security`: Specifies the destination index.

**SOC Example:** A SIEM engineer can use this command to ingest a Linux authentication log file into a test index and practice detecting failed login attempts.

## 7. Splunk Search

The `splunk search` command allows you to search indexed data directly from the terminal using Splunk Search Processing Language (SPL).

**Command:**

```bash
./splunk search "search_query"
```

### Example

```shell-session
root@coffely:/opt/splunk/bin# ./splunk search coffely

WARNING: Server Certificate Hostname Validation is disabled.

Feb 18 21:09:04 coffley ubuntu: coffely-has-the-best-coffee-in-town
Feb 18 13:48:17 coffley ubuntu: COFFELY
Feb 18 13:48:17 coffley ubuntu: COFFELY
```

**Explanation:**

The command searches indexed events containing the keyword `coffely` and displays the matching results in the terminal.

## 8. Splunk Help

The `splunk help` command displays available Splunk CLI commands, their descriptions, and usage instructions.

**Command:**

```bash
./splunk help
```

### Example

```shell-session
root@coffely:/opt/splunk/bin# ./splunk help

Welcome to Splunk's Command Line Interface (CLI).

Type these commands for more help:

    help [command]       Access help for a specific command.
    help [object]        Access help for an object.
    help [topic]         Access help for a topic.
    help commands        Display a full list of CLI commands.
    help clustering      View clustering-related commands.
    help shclustering    View Search Head Cluster commands.
    help control         Manage Splunk processes.
    help datastore       Manage Splunk local filesystem usage.
```

You can also get information about a specific command:

```bash
./splunk help search
```

## Quick Reference: Essential Splunk CLI Commands

| Command | Description |
|---|---|
| `./splunk start` | Starts Splunk |
| `./splunk stop` | Stops Splunk |
| `./splunk restart` | Restarts Splunk |
| `./splunk status` | Checks Splunk status |
| `./splunk enable boot-start` | Enables automatic startup |
| `./splunk add oneshot` | Ingests a file once |
| `./splunk search` | Searches indexed data |
| `./splunk help` | Displays CLI help |

## Key Takeaway

As a SIEM Engineer, understanding Splunk CLI commands is important for daily administration and troubleshooting.

You will frequently use these commands to:

- Start, stop, and restart Splunk services.
- Check service health.
- Configure automatic startup.
- Ingest test log files.
- Search indexed data.
- Troubleshoot Splunk instances.

**Official Documentation:** [Splunk Administrative CLI Commands](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.0/administer-splunk-enterprise-with-the-command-line-interface-cli/administrative-cli-commands)

## Splunk forwarder 


# 12. Configuring Data Ingestion in Splunk

## What is Data Ingestion?

Configuring data ingestion is an important step when setting up Splunk. It ensures that incoming data is collected, processed, indexed, and made searchable for SOC analysts.

Splunk can receive data from various sources, including:

- Windows and Linux operating systems.
- Web applications.
- Firewalls and network devices.
- Intrusion Detection Systems (IDS).
- Endpoint Detection and Response (EDR) solutions.
- Cloud platforms.

### How Does Data Ingestion Work in a SOC?

In a real-world environment, Universal Forwarders are installed on remote machines such as endpoints and servers.

These forwarders collect logs and send them to a centralized Splunk server, where the data is indexed and made available for analysis.

**Example:**

Imagine an organization with:

- 500 Windows endpoints.
- 50 Linux servers.
- 10 Firewalls.

Universal Forwarders collect logs from these systems and forward them to a centralized Splunk environment.

**Note:** In this lab, we will install the Universal Forwarder on the same machine where Splunk Enterprise is already running.

## 1. Installing the Universal Forwarder

The Splunk Universal Forwarder is a lightweight agent designed to collect and forward machine-generated data to a Splunk instance.

It is available for all major operating systems.

### Download Location

For this exercise, the 64-bit Linux Universal Forwarder installer has already been downloaded and placed in:

```bash
~/Downloads/splunk
```

**Official Download:**

[Download Splunk Universal Forwarder](https://www.splunk.com/en_us/download/universal-forwarder.html?locale=en_us)

### Step 1: Navigate to the Splunk Directory

```bash
cd /home/ubuntu/Downloads/splunk
```

### Step 2: Verify the Installation Files

Use the `ls` command to list the available installation packages.

```bash
ubuntu@coffely:~/Downloads/splunk$ ls

splunk_installer.tgz
splunkforwarder.tgz
```

### Step 3: Switch to Root User

```bash
sudo su
```

### Step 4: Extract the Universal Forwarder

Use the `tar` command to extract the Universal Forwarder into the `/opt` directory.

```bash
tar xvzf splunkforwarder.tgz -C /opt
```

### Expected Output

```shell-session
root@coffely:~/Downloads/splunk# tar xvzf splunkforwarder.tgz -C /opt

splunkforwarder/
splunkforwarder/swidtag/
...
```

After extraction, the Universal Forwarder will be available at:

```bash
/opt/splunkforwarder
```

## 2. Starting the Universal Forwarder

After installation, we need to start the Universal Forwarder.

### Step 1: Navigate to the Forwarder Binary Directory

```bash
cd /opt/splunkforwarder/bin
```

### Step 2: Start the Forwarder

Run the following command:

```bash
./splunk start --accept-license
```

During the first startup, Splunk will ask you to create an administrator username and password.

### Step 3: Create Administrator Credentials

Example:

```shell-session
Please enter an administrator username: admin

Please enter a new password:
Please confirm new password:
```

Create a username and password for the Universal Forwarder.

## 3. Understanding the Management Port Conflict

An important issue occurs when running Splunk Enterprise and Universal Forwarder on the same machine.

By default, both use port `8089` for management communication through the `splunkd` service.

Since both instances are running on the same machine, they cannot bind to the same IP address and port combination.

Therefore, we need to assign a different management port to the Universal Forwarder.

### Default Ports

| Splunk Component | Management Port |
|---|---|
| Splunk Enterprise | 8089 |
| Universal Forwarder | 8089 (default) |

### Step 4: Change the Forwarder Management Port

When the installer detects that port `8089` is already occupied, it will ask whether you want to change the port.

Enter `y` and assign port `8090`.

### Example

```shell-session
root@coffey:/opt/splunkforwarder/bin# ./splunk start --accept-license

Checking prerequisites...

Checking mgmt port [8089]: not available

ERROR: mgmt port [8089] - port is already bound.

Would you like to change ports? [y/n]: y

Enter a new mgmt port: 8090

Setting mgmt to port: 8090

The server's splunkd port has been changed.

Checking mgmt port [8090]: open

Starting splunk server daemon (splunkd)...

Done
```

**Explanation:**

- `8089`: Already being used by Splunk Enterprise.
- `8090`: Assigned to the Universal Forwarder.
- Both Splunk instances can now run simultaneously without a management-port conflict.

## 4. Verify the Installation

At this point, both Splunk Enterprise and the Universal Forwarder should be running.

You can check their status using:

**Splunk Enterprise:**

```bash
/opt/splunk/bin/splunk status
```

**Universal Forwarder:**

```bash
/opt/splunkforwarder/bin/splunk status
```

## Key Takeaway

We have successfully installed and started both Splunk Enterprise and the Universal Forwarder on the same Linux machine.

The next step is to configure the Universal Forwarder to collect specific log files and forward them to Splunk Enterprise for indexing and analysis.

This is where actual data ingestion configuration begins.

## Configuring forwarder : 


## 13. Configuring Forwarding and Receiving in Splunk

Now that we have installed the Universal Forwarder, we need to configure where it should send the collected log data.

For successful data ingestion, we need to configure two things:

1. **Forwarder Configuration:** Tell the Universal Forwarder where to send the collected data.
2. **Splunk Receiving Configuration:** Configure Splunk Enterprise to accept incoming data from the forwarder.

This establishes communication between the Universal Forwarder and Splunk Enterprise.

## 1. Splunk Enterprise Configuration

First, we need to configure Splunk Enterprise to receive incoming data from the Universal Forwarder.

### Step 1: Log in to Splunk Web

Open your browser and access the Splunk Web interface:

```text
http://coffely:8000
```

Log in using your Splunk Enterprise administrator credentials.

### Step 2: Navigate to Forwarding and Receiving

1. Click **Settings** in the Splunk Web interface.
2. Select **Forwarding and receiving**.
3. Locate the **Receive data** section.

This is where we configure Splunk Enterprise to listen for incoming data from Universal Forwarders.

**Note:** We will configure the receiving port and then configure the Universal Forwarder to send data to that destination.

<img width="530" height="353" alt="image" src="https://github.com/user-attachments/assets/d878077b-1ac2-4544-8240-595e45b3e176" />


## 14. Configuring Splunk to Receive Data

In the **Forwarding and Receiving** settings, Splunk provides multiple options to configure data forwarding and receiving.

Since we want Splunk Enterprise to receive log data from our Linux endpoint through the Universal Forwarder, we need to configure the receiving settings.

### Step 1: Open Receive Data

1. Navigate to **Settings** in Splunk Web.
2. Click **Forwarding and receiving**.
3. Locate the **Receive data** section.
4. Click **+ Add new**.

### Purpose

This option allows us to configure a receiving port on Splunk Enterprise.

The Universal Forwarder will use this port to send collected log data to Splunk.

**Key Takeaway:** We are configuring Splunk Enterprise to act as the receiver, while the Universal Forwarder acts as the sender.
<img width="526" height="181" alt="image" src="https://github.com/user-attachments/assets/6380f7c0-702f-4541-bda9-b8a0096d298d" />


By default, the Splunk instance receives data from the forwarder on port 9997. It's up to us whether we want to use this port or change it. For now, we will configure our Splunk to start listening on port 9997 and Save, as shown below.

<img width="527" height="149" alt="image" src="https://github.com/user-attachments/assets/77c35c4e-7642-468f-9e0f-060defca0532" />

Our listening port 9997 is now enabled and waiting for data. At any time, you can return to this page and disable or delete this configuration. Let's keep it for now and proceed to the next step.

<img width="528" height="100" alt="image" src="https://github.com/user-attachments/assets/58004482-9cba-46b3-bee2-76329cbf4efc" />


## Creating an Index in Splunk

Before receiving data from the Universal Forwarder, we need to decide where Splunk Enterprise will store the incoming log data.

In Splunk, an **Index** is a repository where indexed events are stored, organized, and made searchable.

### Step 1: Navigate to Indexes

1. Log in to Splunk Web.
2. Click **Settings**.
3. Select **Indexes**.

### Step 2: Create a New Index

From the Indexes page, create a new index to store the incoming data from our Linux endpoint.

You can assign a meaningful name to the index based on the type of data you want to collect.

### Why Do We Need an Index?

Indexes help organize data from different sources and make searching and investigation easier.

For example, an organization might create separate indexes for:

- `windows` – Windows event logs.
- `linux` – Linux system and authentication logs.
- `firewall` – Firewall and network security logs.
- `endpoint` – Endpoint security logs.

### Important Note

If you do not create or specify a particular index, Splunk stores incoming data in its default index:

```text
main
```

**Key Takeaway:** Creating dedicated indexes helps SIEM engineers organize log data, manage data retention, and perform searches more efficiently.


<img width="530" height="354" alt="image" src="https://github.com/user-attachments/assets/07f91e45-3273-4d87-a973-7e5439b63899" />


The indexes tab contains all the indexes created by the user or by default. By default, Splunk contains internal logs used to monitor its own operations and performance.  It shows important metadata about the indexes, like size, event count, and home path. Go ahead and click the New Index button.


<img width="525" height="136" alt="image" src="https://github.com/user-attachments/assets/0f20d77b-0628-48e9-9b36-d9aeb2d461e7" />

Add the index name linux_host and keep the default settings for the rest. Go ahead and save your new index.

<img width="530" height="385" alt="image" src="https://github.com/user-attachments/assets/b9262b85-67bb-4d4a-b273-6a9baa5701c7" />

Add the index name linux_host and keep the default settings for the rest. Go ahead and save your new index.

<img width="530" height="385" alt="image" src="https://github.com/user-attachments/assets/59e36b92-0ecc-4734-9f42-290ec0fa731d" />


# 16. Configuring the Universal Forwarder

Now that Splunk Enterprise is configured to receive incoming data, we need to configure the Universal Forwarder to send log data to the correct destination.

We will configure the forwarder on our Linux machine and monitor the Linux system logs.

## 1. Adding a Forward Server

The first step is to tell the Universal Forwarder where to send the collected data.

Navigate to the Universal Forwarder binary directory:

```bash
cd /opt/splunkforwarder/bin
```

Run the following command:

```bash
./splunk add forward-server MACHINE_IP:9997
```

### Example

```shell-session
root@coffely:/opt/splunkforwarder/bin# ./splunk add forward-server MACHINE_IP:9997

Splunk username: admin
Password:

Added forwarding to: MACHINE_IP:9997.
```

**Explanation:**

- `add forward-server`: Configures the destination Splunk server.
- `MACHINE_IP`: IP address of the Splunk receiving server.
- `9997`: Default Splunk receiving port used by Universal Forwarders.

**Note:** Replace `MACHINE_IP` with the actual IP address of your Splunk Enterprise machine.

## 2. Understanding Linux Log Sources

Linux stores important system and application logs inside the following directory:

```bash
/var/log
```

These logs contain information about system activities, authentication attempts, application events, and potential security incidents.

### Step 1: List Available Linux Logs

Use the following command to view the available log files:

```bash
ls /var/log
```

### Example

```shell-session
root@coffely:/opt/splunkforwarder/bin# ls /var/log

README
btmp.1
gpu-manager.log
speech-dispatcher
Xorg.0.log
cloud-init-output.log
journal
syslog
auth.log
kern.log
apache2
dpkg.log
wtmp
```

### Important Linux Log Files

| Log File | Purpose |
|---|---|
| `/var/log/syslog` | General system activity and messages |
| `/var/log/auth.log` | Authentication and authorization events |
| `/var/log/kern.log` | Kernel-related messages |
| `/var/log/apache2/` | Apache web server logs |
| `/var/log/dpkg.log` | Package installation and removal activities |
| `/var/log/btmp` | Failed login attempts |

**SOC Example:**

As a SOC analyst, you can monitor `/var/log/auth.log` to investigate suspicious authentication activities, such as repeated failed SSH login attempts.

For this exercise, we will monitor the `syslog` file.

## 3. Adding a Monitor Input

Now that we know where Linux stores its logs, we need to tell the Universal Forwarder which file to monitor.

Splunk provides the `add monitor` command to configure a file or directory as a data input.

### Step 1: Add the Syslog File

Run the following command:

```bash
./splunk add monitor /var/log/syslog -index linux_host
```

### Example

```shell-session
root@coffely:/opt/splunkforwarder/bin# ./splunk add monitor /var/log/syslog -index linux_host

Added monitor of '/var/log/syslog'.
```

**Explanation:**

- `add monitor`: Tells Splunk to monitor a file or directory.
- `/var/log/syslog`: Specifies the Linux log file to monitor.
- `-index linux_host`: Specifies the destination index where the events should be stored.

**Important:** The index `linux_host` must already exist in Splunk Enterprise.

## 4. Understanding inputs.conf

After adding the monitor input, we can inspect the `inputs.conf` file to verify the configuration.

### What is inputs.conf?

The `inputs.conf` file defines what data Splunk should collect and monitor.

It contains configurations for different data inputs, including log files, directories, scripts, and network inputs.

SIEM engineers can manually edit this file to add new data sources or modify existing input configurations.

### Step 1: View inputs.conf

Run the following command:

```bash
cat /opt/splunkforwarder/etc/apps/search/local/inputs.conf
```

### Example Output

```ini
[monitor:///var/log/syslog]
disabled = false
index = linux_host
```

### Understanding the Configuration

| Configuration | Description |
|---|---|
| `[monitor:///var/log/syslog]` | Specifies the file Splunk should monitor |
| `disabled = false` | Enables the monitoring input |
| `index = linux_host` | Sends collected events to the `linux_host` index |

**Key Takeaway:** The `inputs.conf` file tells the Universal Forwarder what data to collect and where the collected events should be assigned.

## 5. Using the Logger Utility

Now that the Universal Forwarder is monitoring `/var/log/syslog`, we can generate a test log to verify that data collection is working.

Linux provides a built-in command-line utility called `logger`.

### What is Logger?

The `logger` command allows users and administrators to generate log messages through the system logging service.

Since we are already monitoring `/var/log/syslog`, any new message written to that file should be collected by the Universal Forwarder.

### Step 1: Generate a Test Log

Run the following command:

```bash
logger "coffely-has-the-best-coffee-in-town"
```

### Step 2: Verify the Log Entry

Use the `tail` command to check the latest entry in the syslog file.

```bash
tail -1 /var/log/syslog
```

### Example Output

```shell-session
root@coffely:/opt/splunkforwarder/bin# logger "coffely-has-the-best-coffee-in-town"

root@coffely:/opt/splunkforwarder/bin# tail -1 /var/log/syslog

2025-11-06T05:37:11.415531+00:00 coffely root: coffely-has-the-best-coffee-in-town
```

**Explanation:**

- `logger`: Generates a system log message.
- `tail -1`: Displays the last line of the specified file.
- The generated message is written to `/var/log/syslog`.

## 6. Verifying Data Ingestion in Splunk

Now that we have generated a test log, the final step is to confirm that Splunk Enterprise is receiving and indexing the data.

### Step 1: Open Splunk Web

Navigate to the Splunk Enterprise interface:

```text
http://MACHINE_IP:8000
```

### Step 2: Open Search & Reporting

1. Log in to Splunk.
2. Open the **Search & Reporting** app.
3. Enter a search query to find the test event.

### Step 3: Search for the Test Log

```spl
index="linux_host" "coffely-has-the-best-coffee-in-town"
```

This query searches the `linux_host` index for the test message generated using the Linux `logger` utility.

If everything is configured correctly, you should see the test event in your search results.

## Key Takeaway

We have configured the Universal Forwarder to collect Linux system logs and forward them to Splunk Enterprise.

Here is the complete data ingestion flow:

1. **Linux System:** Generates system logs.
2. **Logger Utility:** Generates a test log message.
3. **Universal Forwarder:** Monitors `/var/log/syslog` and collects new events.
4. **Forward Server:** Sends collected data to Splunk Enterprise through port `9997`.
5. **Indexer:** Processes and stores the incoming events in the `linux_host` index.
6. **Search Head:** Allows analysts to search and investigate the collected logs using SPL.

**As a SIEM Engineer, remember:** Data ingestion involves configuring the log source, setting up the forwarder, defining the destination index, and verifying that the events are successfully searchable in Splunk.


## Windows Forwarding : 


# 17. Forwarding Windows Logs to Splunk

## Introduction

So far, we have successfully ingested native Linux logs from our host machine.

In a real-world environment, a SIEM needs to collect logs from multiple sources, such as:

- Windows servers
- Linux servers
- Email servers
- Firewalls
- Endpoint Detection and Response (EDR) tools

This process is called **Log Aggregation**.

Log aggregation is the centralized collection, normalization, and indexing of logs from different sources. It allows security analysts to correlate activities across multiple systems and get a better understanding of potential security incidents.

Since our current lab environment runs Linux, we will use a read-along example to understand how to forward logs from a Windows machine.

## 1. Installing the Universal Forwarder on Windows

To collect logs from a Windows host, we can install the **Splunk Universal Forwarder** on that machine.

During installation, we can specify the IP address of our Linux Splunk instance as the destination indexer.

> **Note:** We cannot complete this practical exercise in our current lab because we can only run one VM at a time. However, it is useful to understand the process.

## 2. Adding a Windows Log Monitor Using PowerShell

Similar to Linux, we can use the command line to specify which log sources the Universal Forwarder should monitor.

On Windows, we can use PowerShell.

For this example, we will monitor the Windows Security event log.

Run the following commands:

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"

.\splunk.exe add monitor C:\Windows\System32\winevt\Logs\Security.evtx
```

If the monitor is added successfully, you should see an output similar to:

```text
Added monitor of 'C:\Windows\System32\winevt\Logs\Security.evtx'.
```

## 3. Verifying Windows Logs in Splunk

After configuring the Universal Forwarder, it will forward the selected Windows Security logs to the configured Splunk receiving server.

To verify the data:

1. Open Splunk Web.
2. Navigate to **Search & Reporting**.
3. Search for the incoming Windows Security events.
4. Confirm that the events are being indexed.

You should now be able to see Windows Security logs alongside the Linux logs collected earlier.

## Key Takeaway

A Splunk Universal Forwarder can collect logs from different operating systems and send them to a centralized Splunk indexer.

By collecting logs from Linux, Windows, firewalls, and other systems, a SIEM can provide analysts with a centralized view of activity across the organization.


<img width="528" height="212" alt="image" src="https://github.com/user-attachments/assets/13b9a530-2b7f-4941-9db0-a6253f1d8266" />




# 18. Configuring Splunk Deployment Server

## Introduction

A Splunk instance can also be configured as a **Deployment Server**.

A Deployment Server allows us to centrally manage other Splunk instances and Universal Forwarders remotely. Instead of configuring each forwarder individually, we can manage their configurations through a centralized Splunk interface.

For example, we can use the Deployment Server to manage our Windows Universal Forwarder through the Splunk Web UI.

## 1. Enabling the Deployment Server

To enable the Deployment Server, navigate to the Splunk Enterprise installation directory:

```bash
cd /opt/splunk/bin
```

Run the following command:

```bash
./splunk enable deploy-server
```

Expected output:

```text
Deployment Server is enabled.
```

Restart Splunk to apply the configuration:

```bash
./splunk restart
```

## 2. Configuring Windows Event Logs Through Splunk Web

After enabling the Deployment Server:

1. Open Splunk Web.
2. Navigate to **Settings**.
3. Select **Data Inputs**.
4. Scroll down to **Forwarded Inputs**.
5. Find **Windows Event Logs**.
6. Select **+ Add new**.

This allows us to configure Windows Event Log collection through the Splunk interface.

## Key Takeaway

The Deployment Server provides centralized management of Universal Forwarders and other Splunk instances.

It makes it easier for SIEM engineers to deploy and manage configurations across multiple endpoints without manually configuring every forwarder.

Heading back to Settings and Data Inputs, scroll down to Forwarded inputs and choose + Add new next to Windows Event Logs.
<img width="525" height="93" alt="image" src="https://github.com/user-attachments/assets/276398de-36cf-4e4f-b2b1-a6e0dd97222d" />

We now see the Windows machine in the Available hosts column. Select it, and give it a new server class name. Server classes are used to define a single instance or group of Splunk deployment clients (Splunk instance, forwarder, indexer, or search head).


<img width="525" height="225" alt="image" src="https://github.com/user-attachments/assets/ccc623d3-492b-4c1a-85e5-b5fa1008e56a" />

Next, you must choose which log types you want forwarded to Splunk. In this case, Application, Security, Setup, and System have been chosen.


<img width="523" height="193" alt="image" src="https://github.com/user-attachments/assets/6fcc0b99-d8aa-40e3-a370-dd2b1831af82" />

Finally, we can create a new index named windows, review our data input, and submit just as we did in the previous steps.
<img width="523" height="184" alt="image" src="https://github.com/user-attachments/assets/36f4c40e-3f60-43f9-a57e-4ae720a103c4" />

Checking out the newly created windows index in the Search & Reporting app.
<img width="528" height="228" alt="image" src="https://github.com/user-attachments/assets/0de34407-7787-467c-997e-a90a1bfa5f46" />

### Ingesing logs 

The Linux machine where we have Splunk running also hosts a local copy of their website, which is under development. It can be accessed via http://coffely.thm:8080 from the VM. You are asked to configure Splunk to receive the web logs from this website to trace the orders and improve coffee sales.

The site will eventually allow users to order coffee online. In the backend, it will track all requests, responses, and orders placed. Let's get started ingesting the web logs into Splunk.

This site is currently run on Apache, and we can find the access logs we want to ingest at /var/log/apache2/access.log. There are several methods for transferring these logs to Splunk. You can use the command line as we did in the previous tasks, but let's use the Splunk interface to monitor the access.log file.
Adding Data

In your Splunk instance, head back to Settings and click Add Data.

<img width="530" height="353" alt="image" src="https://github.com/user-attachments/assets/507a697a-bb17-40b9-aab0-7bdbdc69c95f" />


Scroll down and choose the Monitor option.
<img width="525" height="142" alt="image" src="https://github.com/user-attachments/assets/e7c78d55-b4db-4f59-998b-17e84f8384be" />

Next, choose File & Directories and enter the path of the file we want to monitor: /var/log/apache2/access.log. For reference, you can choose to index the file once, but we want to continuously monitor it so that all logs are ingested as they arrive.


<img width="525" height="186" alt="image" src="https://github.com/user-attachments/assets/f8238647-31b7-4187-afeb-ea0555976863" />

Next, we must select our source type. Click the Select Source Type dropdown, select Web, and then choose access_combined.

<img width="529" height="437" alt="image" src="https://github.com/user-attachments/assets/37fb362c-d9bb-4f28-89e6-d569481f20df" />

***<img width="529" height="437" alt="image" src="https://github.com/user-attachments/assets/6deb0a32-8bd7-443e-8a0d-39b744f1810c" />
Next, we need to assign a name to the host field value. Let's change it to coffelyweb, then create a new index named web, just like we did for the previous logs.

The Splunk Input Settings menu with the Host field value coffelyweb and Index web highlighted.
<img width="529" height="307" alt="image" src="https://github.com/user-attachments/assets/b7df5895-d019-4670-8f5a-7ea1743da238" />




# SPL (Search Processing Language)

## 1. Search for Specific Error Messages

Search for events containing specific error-related keywords.

```spl
index=botsv1 ("error" OR "FAILED" OR "failure")
```

**Notes:**
- This search looks for events containing any of the specified keywords.
- This is not the most efficient way to investigate an issue because it searches broadly.
- In a real SOC environment, narrow down your search using additional fields such as `src_ip`, `dest_ip`, `user`, and `EventCode`.

---

## 2. Filter Events by Source IP Address

Search for events associated with a specific source IP address.

```spl
index=botsv1 src_ip="192.168.250.1"
```

**Notes:**
- `src_ip` identifies the source IP address associated with an event.
- Useful when investigating suspicious IP addresses or tracking activity from a particular host.
- You can further narrow your investigation by adding fields such as `dest_ip`, `user`, or `action`.

---

## 3. Search for Login Failures

Search for failed Windows login attempts using Event ID `4625`.

```spl
index=botsv1 EventCode=4625
```

**Notes:**
- Windows Security Event ID `4625` indicates a failed logon attempt.
- Useful for identifying potential brute-force attacks, unauthorized access attempts, and suspicious login activity.
- You can also specify a time range using the **Time Range Picker** in Splunk's Search & Reporting interface.

---

## 4. Combine Searches with Wildcards for Flexible Filtering

Use wildcards to search for values that contain a specific keyword or pattern.

```spl
index=botsv1 user="*admin*"
```

**Notes:**
- The `*` wildcard represents zero or more characters.
- This search looks for events where the `user` field contains the word `admin`.
- Before using a field in your search, make sure that the field actually exists in your events.
- Verify field availability in the **Interesting Fields** or **Selected Fields** section.

**Example matches:**
- `admin`
- `administrator`
- `test_admin`


# SPL (Search Processing Language)

## 1. Search for Specific Error Messages

Search for events containing specific error-related keywords.

```spl
index=botsv1 ("error" OR "FAILED" OR "failure")
```

**Notes:**
- This search looks for events containing any of the specified keywords.
- This is not the most efficient way to investigate an issue because it searches broadly.
- In a real SOC environment, narrow down your search using additional fields such as `src_ip`, `dest_ip`, `user`, and `EventCode`.

---

## 2. Filter Events by Source IP Address

Search for events associated with a specific source IP address.

```spl
index=botsv1 src_ip="192.168.250.1"
```

**Notes:**
- `src_ip` identifies the source IP address associated with an event.
- Useful when investigating suspicious IP addresses or tracking activity from a particular host.
- You can further narrow your investigation by adding fields such as `dest_ip`, `user`, or `action`.

---

## 3. Search for Login Failures

Search for failed Windows login attempts using Event ID `4625`.

```spl
index=botsv1 EventCode=4625
```

**Notes:**
- Windows Security Event ID `4625` indicates a failed logon attempt.
- Useful for identifying potential brute-force attacks, unauthorized access attempts, and suspicious login activity.
- You can also specify a time range using the **Time Range Picker** in Splunk's Search & Reporting interface.

---

## 4. Combine Searches with Wildcards for Flexible Filtering

Use wildcards to search for values that contain a specific keyword or pattern.

```spl
index=botsv1 user="*admin*"
```

**Notes:**
- The `*` wildcard represents zero or more characters.
- This search looks for events where the `user` field contains the word `admin`.
- Before using a field in your search, make sure that the field actually exists in your events.
- Verify field availability in the **Interesting Fields** or **Selected Fields** section.

**Example matches:**
- `admin`
- `administrator`
- `test_admin`

---

## 5. Search for Specific Event IDs

Search for multiple Windows Event IDs using the `IN` operator.

```spl
index=botsv1 EventCode IN (4623, 4625, 4634)
```

**Notes:**
- The `IN` operator allows you to search for multiple values within the same field.
- Useful when investigating multiple event types simultaneously.
- You can use this approach to investigate authentication-related activity.

**Example Event IDs:**
- `4625` - An account failed to log on.
- `4634` - An account was logged off.
- `4623` - Verify the event ID before using it; it is not a standard Windows logoff event.

---

## 6. Filter Web Requests by URL Path

Search for HTTP events targeting a specific URL path.

```spl
index=botsv1 sourcetype="stream:http" uri_path="/admin*"
```

**Notes:**
- `sourcetype` identifies the type of data being searched.
- `uri_path` represents the requested URL path.
- The wildcard `*` allows you to search for paths beginning with `/admin`.
- Useful for investigating suspicious web requests and unauthorized access attempts to administrative endpoints.

---

## 7. Search by Protocols and Application Stack

Search for events associated with a specific network protocol.

```spl
index=botsv1 sourcetype="amazon_aws" protocols="tcp"
```

**Notes:**
- `protocols` identifies the network protocol associated with the event, assuming the field exists.
- Useful when investigating network traffic and filtering events based on protocols.
- You can further investigate TCP, UDP, and other network-related activity depending on the available data.

---

## 8. Find Events Using User-Agent Strings

Search for events containing a specific user-agent string, such as Googlebot.

```spl
index=botsv1 useragent="*googlebot*"
```

**Notes:**
- `useragent` identifies the user-agent string associated with an HTTP request, assuming the field exists.
- Useful when investigating web traffic, automated requests, and suspicious scanning activity.
- This technique can help identify requests associated with tools such as `sqlmap`, `Metasploit`, and other automated security testing tools.
- Be aware that user-agent strings can be spoofed, so they should not be treated as definitive evidence of a tool being used.

---

# Understanding the Difference Between `where` and `search`

Both `where` and `search` are used to filter events in Splunk, but they serve different purposes.

## 9. When to Use the `search` Command

The `search` command filters events based on field values and search conditions.

**Use `search` when:**

### A. Direct Text Matches

Use `search` when filtering simple, direct text values in fields.

**Example:**

```spl
index=botsv1 | search user="admin"
```

**Note:**
- Returns events where the `user` field matches `admin`.

### B. Exact Match on Specific Fields

When you need to match a known field value, `search` is effective and straightforward.

**Example:**

```spl
index=botsv1 | search action="failed_login"
```

**Note:**
- Filters events where the `action` field matches `failed_login`.

### C. Multiple Simple Field Filters

Use `search` to apply multiple basic conditions across different fields.

**Example:**

```spl
index=botsv1 | search status="200" user="guest"
```

**Note:**
- Returns events where the `status` field is `200` AND the `user` field is `guest`.
- Both conditions must match.

---

## 10. When to Use the `where` Command

The `where` command is useful when applying more complex conditional logic.

**Use `where` when:**
- Performing numeric comparisons.
- Comparing values between fields.
- Applying conditional expressions.
- Filtering based on calculated fields.
- Working with fields created or modified by previous search commands.

**Example 1: Numeric Comparison**

```spl
index=botsv1 | where status=500
```

**Note:**
- Returns events where the status field equals `500`.

**Example 2: Greater Than Comparison**

```spl
index=botsv1 | where response_time > 5
```

**Note:**
- Returns events where the response time is greater than 5.

**Example 3: Comparing Two Fields**

```spl
index=botsv1 | where src_ip != dest_ip
```

**Note:**
- Returns events where the source IP address differs from the destination IP address.

**Example 4: Multiple Conditions**

```spl
index=botsv1 | where status=500 AND response_time > 5
```

**Note:**
- Returns events where the HTTP status is `500` and the response time is greater than `5`.

---

## Quick Comparison: `search` vs `where`

| Feature | search | where |
|---|---|---|
| Direct field filtering | Yes | Yes |
| Exact value matching | Yes | Yes |
| Numeric comparisons | Limited | Yes |
| Greater than / Less than | No | Yes |
| Field-to-field comparison | No | Yes |
| Conditional expressions | Limited | Yes |
| Filtering calculated fields | Depends on pipeline position | Yes |

**Key Takeaway:**

- Use `search` for simple field-value filtering.
- Use `where` for complex conditions, numeric comparisons, and field-to-field comparisons.
