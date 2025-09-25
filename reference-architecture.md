---

# The YAML header is required. For more information about the YAML header, see
# https://test.cloud.ibm.com/docs-internal/writing?topic=writing-reference-architectures

copyright:
  years: 2025
lastupdated: "2025-09-25"

keywords: # Not typically populated

subcollection: pattern-falconstor-backup
# The release that the reference architecture describes
version: 1.0

# use-case from 'code' column in
# https://github.ibm.com/digital/taxonomy/blob/main/topics/topics_flat_list.csv
#use-case: Backup and restore

content-type: reference-architecture



---


{{site.data.keyword.attribute-definition-list}}





# Configuring FalconStor StorSafe on IBM Power Virtual Server
{: #falconstor-arch}
{: toc-content-type="reference-architecture"}
{: toc-version="1.0"}

## Architecture diagram
{: #architecture-diagram}

![Configuring FalconStor StorSafe on IBM Power Virtual Server.](images/falconstor-architecture.svg "Configuring FalconStor Storsafe on IBM Power Virtual Server"){: caption="Deployable architecture diagram for FalconStor Storsight on {{site.data.keyword.cloud_notm}}" caption-side="bottom"}

The architecture diagram illustrates a reference solution that includes FalconStor StorSafe and IBM PowerVS. The diagram shows connectivity to IBM Cloud through Direct Link and access to PowerVS via a VPC landing zone. Within the PowerVS workspace, an IBM i LPAR is provisioned alongside the FalconStor appliance. The appliance connects to local block storage for metadata and configuration repositories, and uses a Virtual Private Endpoint (VPE) to access IBM Cloud Object Storage for the deduplication repository. A StorSight server, deployed on a VPC virtual server instance, provides centralized administration for the VTL.

### The landing zone VPC
{: #tlzvpc}

In IBM Cloud, the VPC landing zone provides the secure network foundation for accessing PowerVS resources. It establishes a Virtual Private Cloud environment that connects the enterprise network, typically through Direct Link, to PowerVS workspaces. This environment isolates traffic, enforces segmentation, and provides a standardized entry point for connectivity into PowerVS. To enhance availability, the landing zone design also supports Bidirectional Forwarding Detection (BFD), which enables rapid detection of path failures across Direct Link connections and helps ensure high resiliency for enterprise workloads.

Within this pattern, the landing zone is more than just a transit layer. It also hosts key supporting services. A next-generation firewall (NGFW) is deployed in the landing zone to provide deep packet inspection, intrusion prevention, and secure routing between the enterprise network, PowerVS workloads, and IBM Cloud services. This ensures that all traffic into and out of PowerVS is filtered, monitored, and protected.

The landing zone also hosts the FalconStor StorSight administration server on a VPC virtual server instance (VSI). StorSight acts as the management and monitoring control plane for the FalconStor VTL, centralizing appliance administration, configuration, and reporting. By running in the landing zone, StorSight has secure, low-latency access to both the FalconStor appliance in PowerVS and external integration points.

Finally, the landing zone provides access to Virtual Private Endpoints (VPEs), which the FalconStor appliance uses to securely connect to IBM Cloud Object Storage. This ensures that deduplicated backup data is transmitted entirely within IBM’s private network rather than traversing the public internet. Together, these components make the landing zone the central integration hub that links enterprise systems, PowerVS workloads, FalconStor management, and IBM Cloud storage services into a unified, resilient, and secure backup architecture.

The solution component details include:

The solution component details include an instance of the FalconStor StorSafe VTL appliance deployed in the IBM PowerVS workspace. This appliance provides the virtual tape library environment and attaches to local block storage that functions as the metadata and configuration repositories. Backup data is stored in {{site.data.keyword.cos_full_notm}}, which acts as the deduplication repository. The FalconStor appliance connects to this storage through a Virtual Private Endpoint (VPE), ensuring secure and private network access.

{{site.data.keyword.keymanagementservicelong_notm}} is used to enable Bring Your Own Key (BYOK) encryption of data at rest within {{site.data.keyword.cos_full_notm}}. The StorSight administration server is deployed on a VPC VSI instance in the landing zone and serves as the centralized control plane for FalconStor, providing management, monitoring, and reporting capabilities. A Next Generation Firewall (NGFW) is also hosted in the landing zone to provide secure routing, intrusion prevention, and policy enforcement between the enterprise network, PowerVS resources, and IBM Cloud services.

To extend operational visibility, {{site.data.keyword.logs_full_notm}} can be integrated to collect platform logs and activity events generated by FalconStor components, and {{site.data.keyword.mon_full_notm}} can be used to capture and visualize performance metrics such as deduplication ratios and repository utilization. These integrations are optional and require configuration to forward FalconStor logs and metrics into IBM Cloud monitoring services. Similarly, {{site.data.keyword.secrets-manager_full_notm}} is an optional component in the deployable architecture, which can be used by the FalconStor appliance or supporting services to securely store certificates, API keys, or credentials for integration with enterprise systems.

## Design concepts
{: #design-concepts}

![In scope cloud capabilities.](images/falconstor-heatmap.svg "Cloud capabilities in scope for reference architecture"){: caption="Cloud capabilities included in reference architecture" caption-side="bottom"}

## Requirements
{: #requirements}

The following table outlines the requirements that are addressed in this architecture.

| Aspect | Requirements |
| -------------- | -------------- |
| Compute | Provide CPU and RAM to support backup components. |
| Storage            | Provide storage to support customer retention schedules. |
| Networking         | Provide enterprise to cloud network connectivity. \n Provide secure, encrypted connectivity to the cloud’s private network for management purposes.  |
| Security           | Encrypt all application data in transit and at rest to protect it from unauthorized disclosure. \n Encrypt all security data (operational and audit logs) to protect from unauthorized disclosure. |
| Resiliency         | Provide backups for data retention for IBM i workloads.  |
| Service management | Monitor the usage and performance of the backups |
{: caption="Requirements" caption-side="bottom"}

## Components
{: #components}

The following table outlines the products or services that are used in the architecture for each aspect.

| Aspects | Architecture components | How the component is used |
| -------------- | -------------- | -------------- |
| Compute | PowerVS LPARs | FalconStor backup workload virtual servers, Production workload virtual servers
|  | VPC VSI | Compute for Next Generation Firewall and managment tools, Falconstor Storsight admin server 
| Storage | Cloud Object Storage | Logs for short and long-term retention (application, operational, and audit logs), Falconstor deduplication respository |
|  | Flashsystem Storage | Production data, Falconstor configuration repository
| Networking | IBM Cloud Direct Link | Enterprise to cloud network connectivity |
|  | Transit Gateway (TGW) | Connectivity between PowerVS and VPCs |
|  | Service Endpoints | Private network access to cloud services such IBM Cloud Logs, Cloud Object Storage. |
|  | DMS Services | Private DNS resolution |
| Security | Next-Generation Firewall (NGFW) | Provide IDS/IPS and edge firewall capabilities |
|  | IAM | Access control is managed by the Identity and Access Management service |
|  | Virtual Private Clouds (VPCs), Subnets, Security Groups, ACLs | Core Network Protection for web, app, and database tiers |
| Service management | {{site.data.keyword.mon_full_notm}} | Platform monitoring |
|  | {{site.data.keyword.logs_full_notm}} | Apps and operational logs, Audit Logs |
{: caption="Components" caption-side="bottom"}
