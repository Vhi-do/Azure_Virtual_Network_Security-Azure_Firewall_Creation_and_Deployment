##### Azure Virtual Network Security: Azure Firewall Learning Program

###### Project Overview
As organizations migrate workloads to the cloud, securing network infrastructure becomes a top priority. This project focuses on implementing enterprise-grade network security using **Azure Firewall**, a fully managed, stateful Firewall-as-a-Service (FWaaS). 

The project covers the deployment and configuration of a secure virtual network, the transition from basic filtering (like Network Security Groups) to centralized traffic control, and the application of the principle of least privilege in a cloud-native environment.

###### Technologies Used
- Microsoft Azure Portal
- Azure CLI (Command Line Interface)
- Azure Firewall (FWaaS)
- Virtual Networks (VNet) and Subnets
- Route Tables (User Defined Routes - UDRs)
- Network Security Groups (NSGs)
- DNAT (Destination Network Address Translation)

###### Implementation Steps

###### 1. Network Preparation & Firewall Deployment
A dedicated Virtual Network was created, and the mandatory `AzureFirewallSubnet` was configured to host the firewall service.

**BASH**

###### Create the Resource Group

> az group create --name rg-firewall-project --location westus2

###### Create the VNet

```

az network vnet create
--resource-group rg-firewall-project
--name vnet-firewall
--address-prefix 10.0.0.0/16
--location westus2

```

###### Create the mandatory AzureFirewallSubnet

```

az network vnet subnet create
--resource-group rg-firewall-project
--vnet-name vnet-firewall
--name AzureFirewallSubnet
--address-prefix 10.0.1.0/24

```

###### Create a Static Public IP for the Firewall

```
az network public-ip create
--resource-group rg-firewall-project
--name pip-firewall
--sku Standard
--allocation-method Static
```

###### Deploy the Azure Firewall

```
az network firewall create
--resource-group rg-firewall-project
--name fw-vnet
--location westus2
--vnet-name vnet-firewall
--public-ip pip-firewall

```

###### Associate the Firewall IP Configuration (Critical step)

```

az network firewall ip-config create
--resource-group rg-firewall-project
--firewall-name fw-vnet
--name fw-ip-config
--vnet-name vnet-firewall
--public-ip-address pip-firewall
--subnet AzureFirewallSubnet

```

###### 2. Route Table Configuration (UDRs)
A Route Table was created to direct outbound internet traffic (destination `0.0.0.0/0`) to the Azure Firewall's private IP address. This forces all traffic through the firewall for inspection.

- **Firewall Private IP:** `10.0.1.4`

**BASH**
Create the Route Table
az network route-table create
--resource-group rg-firewall-project
--name rt-fw
--location westus2

Create the User Defined Route (UDR)
az network route-table route create
--resource-group rg-firewall-project
--route-table-name rt-fw
--name default-route
--address-prefix 0.0.0.0/0
--next-hop-type VirtualAppliance
--next-hop-ip-address 10.0.1.4

text

###### 3. Testing Infrastructure Setup
A server subnet (`snet-server`) was created to host a test VM, and the Route Table was attached to this subnet.

**BASH**

###### Create the Server Subnet

```

az network vnet subnet create
--resource-group rg-firewall-project
--vnet-name vnet-firewall
--name snet-server
--address-prefix 10.0.2.0/24

```

###### Attach the Route Table to the Server Subnet

```

az network vnet subnet update
--resource-group rg-firewall-project
--vnet-name vnet-firewall
--name snet-server
--route-table rt-fw

```

**BASH**

###### Deploy a Test VM (to generate traffic)

```

az vm create 
--resource-group rg-firewall-project
--name vm-test
--image Canonical:0001-com-ubuntu-server-focal:20_04-lts:latest
--admin-username azureuser
--generate-ssh-keys
--vnet-name vnet-firewall
--subnet snet-server
--public-ip-sku Standard

```

###### 4. Application Rules & Traffic Filtering

To enforce security policies, an Application Rule was created to allow traffic only to specific Fully Qualified Domain Names (FQDNs). The rule was configured to block all traffic unless explicitly allowed.

**BASH**

###### Configure Application Rule (Allow only azure.com)

```

az network firewall application-rule create
--resource-group rg-firewall-project
--firewall-name fw-vnet
--collection-name AppRuleCollection
--priority 200
--action Allow
--rule-name AllowAzure
--source-addresses '*'
--target-fqdns 'azure.com'
--protocol 'http=80' 'https=443'

```

###### 5. Inbound Access via DNAT (Destination NAT)

Since the test VM was placed behind the firewall with no direct public IP, a DNAT rule was configured to allow inbound SSH access. This maps the Firewall's Public IP (Port 22) to the VM's Private IP (Port 22).

- **Firewall Public IP:** `4.154.160.199`
- **VM Private IP:** `10.0.2.4`

**BASH**

###### Configure DNAT rule for SSH access

```
az network firewall nat-rule create
--resource-group rg-firewall-project
--firewall-name fw-vnet
--collection-name SshNatCollection
--priority 100
--rule-name SshToVM
--source-addresses '*'
--destination-addresses 4.154.160.199
--destination-ports 22
--translated-address 10.0.2.4
--translated-port 22
--protocol Tcp
--action Dnat

```

###### 6. Validation & Troubleshooting
Connectivity was tested using the Azure Firewall's public IP. The Firewall successfully applied the security policies:

- **Test 1 (Allowed):** Traffic to `https://azure.com` returned a `301` response.
- **Test 2 (Blocked):** Traffic to `https://google.com` was dropped (connection timed out/error).

**BASH**

###### SSH into the VM via the Firewall's Public IP

> ssh azureuser@4.154.160.199

###### Test allowed traffic

>curl -I https://azure.com

###### Test blocked traffic

> curl -I https://google.com