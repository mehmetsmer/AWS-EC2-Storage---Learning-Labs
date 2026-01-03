# AWS EC2 & Storage - Learning Labs

## 📚 About This Repository
This repository documents my progress and lab notes while studying for AWS certifications. It covers the practical implementation of EC2, EBS, and Security Groups based on hands-on course scenarios.

## 🛠️ Technologies & Tools

* **AWS Services:** EC2, EBS (Elastic Block Store), EFS, AMIs, Security Groups
* **Operating Systems:** Amazon Linux 2, Ubuntu, Windows Server
* **Tools:** AWS Console, SSH (Secure Shell), EC2 Instance Connect
* **Scripts:** Bash Scripts (User Data) for bootstrapping

## 📋 Key Implementations

### 1. EC2 Instance Management
* **Launching Instances:** Provisioned EC2 instances using various OS (Linux, Windows) and instance types (t2.micro, etc.).
* **Bootstrapping (User Data):** Automated the installation of software (e.g., Apache HTTP Server) upon instance launch using Bash scripts in the User Data field.
* **Connectivity:**
    * Configured **SSH** access for Linux instances using `.pem` key pairs.
    * Established RDP connections for Windows instances.
    * Utilized **EC2 Instance Connect** for browser-based access.

### 2. Security & Networking
* **Security Groups:**
    * Configured strict Inbound/Outbound rules (acting as a virtual firewall).
    * Managed ports like 22 (SSH), 80 (HTTP), and 443 (HTTPS) based on the Principle of Least Privilege.
    * Understood the difference between Security Group references vs. CIDR blocks.
* **Private vs Public IPs:** Managed Elastic IPs (EIP) and understood the behavior of public IP reassignment upon restart.

### 3. Storage Operations (EBS & Instance Store)
* **EBS Volume Management:**
    * Created and attached distinct EBS volumes to running instances.
    * Formatted and mounted volumes within the Linux OS.
    * Practiced resizing EBS volumes on the fly to handle capacity changes.
* **Snapshots & AMIs:**
    * Created EBS Snapshots for data backup.
    * Built custom **AMIs (Amazon Machine Images)** from configured instances to speed up future deployments.
* **Instance Store:** Experimented with EC2 Instance Store for high-performance, ephemeral (temporary) storage needs.
* **Encryption:** Enabled encryption for EBS volumes and snapshots to ensure data security at rest.

### 4. Advanced EC2 Features
* **Pricing Models:** Analyzed different purchasing options:
    * *On-Demand* for short workloads.
    * *Spot Instances* for cost optimization (stateless applications).
    * *Reserved Instances* for long-term savings.
* **Placement Groups:** Configured placement strategies (Cluster, Spread, Partition) for specific performance or availability requirements.

## 🎯 Learning Outcomes

* Mastered the lifecycle of a virtual server in the cloud (Launch -> Configure -> Stop -> Terminate).
* Gained hands-on experience with **Block Storage (EBS)** vs **Ephemeral Storage (Instance Store)**.
* Learned how to create reusable server images (AMIs) for consistent deployments.
* Understood how to secure compute resources using Security Groups effectively.
