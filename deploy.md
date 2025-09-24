---

copyright:
  years: 2025
lastupdated: "2025-09-24"

keywords:

subcollection: pattern-falconstor-backup

---

{{site.data.keyword.attribute-definition-list}}


# Deploying Private Path Service and MQ as a Service
{: #deploying}

The IBM MQ service and the other components can be partially deployed by using deployment architectures that are present in the {{site.data.keyword.cloud}} Community registry.
{: shortdesc}


## On-premises environment and connectivity to {{site.data.keyword.cloud_notm}}
{: #connectivity}


The components, such as the on-premises IBM MQ queue manager and the virtual private network (VPN) gateway for the VPN IPsec tunnel will be provided by the customer.
Deploy a transit virtual private cloud (VPC) and the network components to allow connectivity from and to the on-premises network.
To deploy a VPN gateway on VPC, complete the steps in the [About site-to-site VPN gateways](/docs/vpc?topic=vpc-using-vpn) documentation.

The configuration to create the VPN IPsec tunnel to on-premises depends on the type of VPN gateway. For more information, see [Connecting to your on-premises network](/docs/vpc?topic=vpc-vpn-onprem-example).

## Deploy the Private Path service
{: #ppnlb}

The deployable architecture [Cloud automation for VPC Private Path](/docs/vpc?topic=vpc-using-vpn) is used to provision and configure a VPC Private Path service. A VPC and one subnet together with a {{site.data.keyword.ppnlb_full}} plus the {{site.data.keyword.pp_short}} are deployed.
To complete the deployment, an {{site.data.keyword.alb_full}}, that routes the traffic to the IBM MQ queue manager on-prem, needs to be manually deployed. The following steps are required:

* Create a back-end pool for the {{site.data.keyword.ppnlb_full}} that set the {{site.data.keyword.alb_full}} as its member.
* Create a back-end pool for the {{site.data.keyword.alb_full}} that contains the on-premises IBM MQ queue manager as member.

## Deploy the IBM MQ service on {{site.data.keyword.cloud_notm}}
{: #mqaas}

The deployable architecture [Cloud automation for MQ on Cloud](/docs/vpc?topic=vpc-vpn-onprem-example) supports deploying an instance of {{site.data.keyword.mq_full}} together with the observability cloud services and also some optional security services.

The required components are:
* {{site.data.keyword.mq_full}}
* {{site.data.keyword.mon_full_notm}}
* {{site.data.keyword.logs_full_notm}}
* {{site.data.keyword.cos_full_notm}}

The optional components include:
* {{site.data.keyword.secrets-manager_full_notm}}
* {{site.data.keyword.en_full_notm}}
* {{site.data.keyword.keymanagementservicelong_notm}}
