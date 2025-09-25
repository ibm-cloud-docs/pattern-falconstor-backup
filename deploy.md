---

copyright:
  years: 2025
lastupdated: "2025-09-25"

keywords:

subcollection: pattern-falconstor-backup

---

{{site.data.keyword.attribute-definition-list}}


# Deploying FalconStor on PowerVS
{: #deploying}

This section describes how to deploy FalconStor StorSafe (VTL) in an IBM Cloud PowerVS environment as a reference pattern. It brings together connectivity, deployable architectures, and workload components to form a secure and scalable backup solution.
{: shortdesc}


## On-premises environment and connectivity to IBM Cloud with VPC landing zone
{: #connectivity}


The deployment begins in the enterprise data center, where connectivity to IBM Cloud is established using IBM Cloud Direct Link or VPN. Traffic enters through a VPC landing zone, which provides the network foundation for PowerVS. The landing zone enforces segmentation and security by using subnets, gateways, routing rules, and security controls. It also hosts supporting services such as a Next-Generation Firewall (NGFW) for traffic inspection, the StorSight admin server for FalconStor management, and access to Virtual Private Endpoints (VPEs) for private connectivity to IBM Cloud services like Object Storage.
To deploy a Direct Link on IBM clud to VPC, complete the steps in the [IBM Cloud Direct Link - Interconnectivity](/docs/vpc?topic=vpc-interconnectivity) documentation.

## Deploying the PowerVS with VPC landing zone deployable architecture
{: #pvsvpcda}

The next step is to deploy the PowerVS with VPC landing zone Deployable Architecture from the IBM Cloud catalog. This architecture describes how PowerVS resources, including IBM i LPARs, are deployed within a secure workspace and connected back to the enterprise network through the landing zone. It ensures that workloads are reachable through Direct Link or VPN, integrated with security controls, and connected to IBM Cloud services through private networking. To deploy a power virtual server with a VPC server, complete the following steps in the [Power Systems Virtual Server with VPC landing zone](/docs/powervs-vpc?topic=powervs-vpc-automation-solution-overview) documentation. 

The overview explains how the landing zone provides the foundational networking layer, including subnets, gateways, and routing, while the deployable architecture provisions the PowerVS workspace itself. Together, they ensure that IBM i or AIX LPARs running in PowerVS are accessible through Direct Link or VPN, benefit from network isolation, and can leverage private connectivity to services such as IBM Cloud Object Storage.

## Deploying the FalconStor Deployable Architecture in the workspace
{: #pvsfsda}

After the PowerVS environment is in place, the FalconStor StorSafe Deployable Architecture is provisioned in the same workspace. This deployable architecture deploys the FalconStor VTL appliance and attaches local block storage that serves as the metadata and configuration repositories. Deduplicated backup data is stored in IBM Cloud Object Storage, accessed through a VPE, ensuring secure and private transfer of backup data.

The StorSight administration server, deployed in the VPC landing zone, provides centralized management, monitoring, and reporting for the appliance. Together, these components deliver a complete hybrid backup design that connects on-premises environments, PowerVS workloads, FalconStor appliances, and IBM Cloud storage services.

The deployable architecture can be deployed using the following link [FalconStor StorSafe PowerVS Deployable Architecture](https://cloud.ibm.com/catalog/architecture/storsafe-pvs-da-921f7e70-d116-449c-8b3f-a6263b907c11-global)
