---

copyright:
  years: 2025
lastupdated: "2025-09-26"

keywords:

subcollection: pattern-falconstor-backup

---

{{site.data.keyword.attribute-definition-list}}


# Deploying FalconStor on {{site.data.keyword.powerSys_notm}}
{: #deploying}

This section describes how to deploy FalconStor StorSafe (VTL) in an {{site.data.keyword.cloud_notm}} {{site.data.keyword.powerSys_notm}} environment as a reference pattern. It brings together connectivity, deployable architectures, and workload components to form a secure and scalable backup solution.
{: shortdesc}


## On-premises environment and connectivity to {{site.data.keyword.cloud_notm}} with VPC landing zone
{: #connectivity}


The deployment begins in the enterprise data center, where connectivity to {{site.data.keyword.cloud_notm}} is established using {{site.data.keyword.dl_full_notm}} or VPN. Traffic enters through a VPC landing zone, which provides the network foundation for {{site.data.keyword.powerSys_notm}}. The landing zone enforces segmentation and security by using subnets, gateways, routing rules, and security controls. It also hosts supporting services such as a Next-Generation Firewall (NGFW) for traffic inspection, the StorSight admin server for FalconStor management, and access to Virtual Private Endpoints (VPEs) for private connectivity to {{site.data.keyword.cloud_notm}} services like {{site.data.keyword.cos_short}}.
To deploy a {{site.data.keyword.dl_short}} on {{site.data.keyword.cloud_notm}} to VPC, complete the steps in the [{{site.data.keyword.dl_full_notm}} - Interconnectivity](/docs/vpc?topic=vpc-interconnectivity) documentation.

## Deploying the {{site.data.keyword.powerSys_notm}} with VPC landing zone deployable architecture
{: #pvsvpcda}

The next step is to deploy the {{site.data.keyword.powerSys_notm}} with VPC landing zone deployable architecture from the {{site.data.keyword.cloud_notm}} catalog. This architecture describes how {{site.data.keyword.powerSys_notm}} resources, including {{site.data.keyword.IBM_notm}} i LPARs, are deployed within a secure workspace and connected back to the enterprise network through the landing zone. It ensures that workloads are reachable through {{site.data.keyword.dl_short}} or VPN, integrated with security controls, and connected to {{site.data.keyword.cloud_notm}} services through private networking. To deploy a power virtual server with a VPC server, complete the following steps in the [Power Systems Virtual Server with VPC landing zone](/docs/powervs-vpc?topic=powervs-vpc-automation-solution-overview) documentation. 

The overview explains how the landing zone provides the foundational networking layer, including subnets, gateways, and routing, while the deployable architecture provisions the {{site.data.keyword.powerSys_notm}} workspace itself. Together, they ensure that {{site.data.keyword.IBM_notm}} i or AIX LPARs running in {{site.data.keyword.powerSys_notm}} are accessible through {{site.data.keyword.dl_short}} or VPN, benefit from network isolation, and can leverage private connectivity to services such as {{site.data.keyword.cos_full_notm}}.

## Deploying the FalconStor deployable architecture in the workspace
{: #pvsfsda}

After the {{site.data.keyword.powerSys_notm}} environment is in place, the FalconStor StorSafe deployable architecture is provisioned in the same workspace. This deployable architecture deploys the FalconStor VTL appliance and attaches local block storage that serves as the metadata and configuration repositories. Deduplicated backup data is stored in {{site.data.keyword.cos_full_notm}}, accessed through a VPE, ensuring secure and private transfer of backup data.

The StorSight administration server, deployed in the VPC landing zone, provides centralized management, monitoring, and reporting for the appliance. Together, these components deliver a complete hybrid backup design that connects on-premises environments, {{site.data.keyword.powerSys_notm}} workloads, FalconStor appliances, and {{site.data.keyword.cloud_notm}} storage services.

Go to the [FalconStor StorSafe {{site.data.keyword.powerSys_notm}} deployable architecture](https://cloud.ibm.com/catalog/architecture/storsafe-pvs-da-921f7e70-d116-449c-8b3f-a6263b907c11-global) in the {{site.data.keyword.cloud_notm}} catalog to deploy it. 
