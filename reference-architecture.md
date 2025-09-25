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





# Connecting FalconStor StorSafe on IBM PowerVS to Existing IBM Cloud Accounts for Backup
{: #falconstor-arch}
{: toc-content-type="reference-architecture"}
{: toc-version="1.0"}

## Architecture diagram
{: #architecture-diagram}

![MQ on {{site.data.keyword.cloud_notm}} connected with on-premises MQ.](images/mq-architecture.svg "MQ on {{site.data.keyword.cloud_notm}} connected with on-premises MQ"){: caption="Deployable architecture diagram for MQ as a Service on {{site.data.keyword.cloud_notm}}" caption-side="bottom"}

The architecture diagram illustrates a reference solution that has {{site.data.keyword.mq_full}} and {{site.data.keyword.vpc_short}}. The diagram shows a connection to the enterprise network through the virtual private network (VPN) gateway service, but this is not included in the deployable architecture.

### A multizone region
{: #mzr}

Virtual private cloud (VPC) environment

Transit VPC: This VPC hosts the {{site.data.keyword.vpe_short}} that is put in front of the {{site.data.keyword.mq_full}}. It might also host (into two separate subnets) a VPN gateway if the enterprise network will be connected through a VPN IPsec tunnel.

It also hosts the {{site.data.keyword.pp_short}} (and its related {{site.data.keyword.ppnlb_full}} and {{site.data.keyword.alb_full}}) that allow outbound connectivity to an on-premises queue manager.
Another Virtual Private Endpoint Gateway is deployed and it is the front end for the {{site.data.keyword.secrets-manager_full_notm}} instance deployed into the {{site.data.keyword.cloud_notm}}, since the on-premises application needs to consume certificates or API keys hosted here.

The solution component details include:

An instance of {{site.data.keyword.mq_full}} (in Reserved Capacity plan). MQ managers will be deployed into this instance.
{{site.data.keyword.logs_full_notm}}, as the {{site.data.keyword.mq_full}} generates platform logs and activity tracking events that can be used to investigate abnormal activity and critical actions and to comply with regulatory audit requirements. {{site.data.keyword.logs_full_notm}} can be used to visualize and create alerts on platform logs and activity tracking events.

{{site.data.keyword.mon_full_notm}}, as the {{site.data.keyword.mq_full}} generate metrics from queue managers (for example, commit count) that are displayed in your {{site.data.keyword.mon_full_notm}} instances.

{{site.data.keyword.cos_full_notm}}, to store the logs and audit.
{{site.data.keyword.keymanagementservicelong_notm}}, used for Bring Your Own Key to encrypt data at rest into the {{site.data.keyword.cos_full_notm}}.
{{site.data.keyword.secrets-manager_full_notm}} is an optional component in the deployable architecture, and it is used by the MQ manager to eventually host certificates and API keys to be consumed by the client applications.

## Design concepts
{: #design-concepts}

![In scope cloud capabilities.](images/mqaas-heatmap.svg "Cloud capabilities in scope for reference architecture"){: caption="Cloud capabilities included in reference architecture" caption-side="bottom"}

## Requirements
{: #requirements}

The following table outlines the requirements that are addressed in this architecture.

| Aspect | Requirements |
| -------------- | -------------- |
| Application platform | The solution must be fully managed from end to end. |
| Storage            | Provide storage that meets the MQ performance requirements. |
| Networking         | Deploy workloads in isolated environment and enforce information flow policies. \n Provide secure, encrypted connectivity to the cloud’s private network for management purposes. \n Support failover of application to an alternative site when planned or unplanned outages occur. |
| Security           | Encrypt all application data in transit and at rest to protect it from unauthorized disclosure. \n Encrypt all security data (operational and audit logs) to protect from unauthorized disclosure. |
| Resiliency         | Support application availability targets and business continuity policies. \n Help ensure availability of the application when planned and unplanned outages occur. \n Provide highly available compute, storage, network, and other cloud services to handle application load and performance requirements. |
| Service management | Monitor system and application health metrics and logs to detect issues that might impact the availability of the application. \n Generate alerts/notifications about issues that might impact the availability of applications to trigger appropriate responses to minimize downtime. \n Monitor audit logs to track changes and detect potential security problems. |
{: caption="Requirements" caption-side="bottom"}

## Components
{: #components}

The following table outlines the products or services that are used in the architecture for each aspect.

| Aspects | Architecture components | How the component is used |
| -------------- | -------------- | -------------- |
| Storage | Cloud Object Storage | Logs for short and long-term retention (application, operational, and audit logs) |
| Networking | Virtual Private Gateway & Virtual Private Endpoint (VPE) | Virtual Private Endpoint to allow connectivity from the on-premises network through Transit Gateway |
|  | Private Path Service | To allow outbound connectivity to a queue manager on premises |
|  | Application Load Balancer | To allow outbound connectivity to a queue manager on premises |
|  | Cloud native connectivity | Secure connection to Cloud Services ({{site.data.keyword.logs_full_notm}} and {{site.data.keyword.mon_full_notm}}, {{site.data.keyword.secrets-manager_short}}, and KMS, Cloud Object Storage) |
| Security | IAM | Access control is managed by the Identity and Access Management service |
|  | Virtual Private Clouds (VPCs), Subnets, Security Groups, ACLs | Core Network Protection for web, app, and database tiers |
|  | Key protect or HPCS | Hardware security module (HSM) and Key Management Service |
|  | Secrets Manager | Certificate and Secrets Management |
| Service management | {{site.data.keyword.mon_full_notm}} | Platform monitoring |
|  | {{site.data.keyword.logs_full_notm}} | Apps and operational logs, Audit Logs |
|  | {{site.data.keyword.en_full_notm}} | Critical events in the {{site.data.keyword.cloud_notm}} account |
{: caption="Components" caption-side="bottom"}
