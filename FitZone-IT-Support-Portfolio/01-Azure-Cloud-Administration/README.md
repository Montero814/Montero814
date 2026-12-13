# Lab 01: Azure Cloud Administration

[Back to main README](../README.md) | [Next: Azure Virtual Machines & Networking](../02-Azure-Virtual-Machines-Networking/README.md)

> Part of **FITZONE GYM | AZURE IT SUPPORT & HELP DESK LAB** by Arlette Montero, Aspiring IT Support Professional.

## Lab Objective

Document how the FitZone lab was deployed in Microsoft Azure: the virtual machines, their region and the Azure Bastion service.

## Environment

| Item | Detail |
| --- | --- |
| Cloud platform | Microsoft Azure, region East US 2 |
| Resource group | **FitZone-Gym** per the project notes and earlier screenshots (E1, E3). The current VM list (A1) shows **FZ-ADMIN-RG**. See the review report, item N1. |
| Virtual machines | FZ-DC01 and FZ-ADMIN-AM, size Standard_D2alds_v6 |
| Remote access | Remote Desktop; Azure Bastion (Developer SKU) provisioned for FZ-DC01 |

## Technologies Used

- Microsoft Azure portal (resource groups, virtual machines, Azure Bastion)
- Remote Desktop

## Implementation

1. Deployed the domain controller **FZ-DC01** and the administration client **FZ-ADMIN-AM** as Azure virtual machines in East US 2 (Figures A1, E1, E2).
2. Provisioned **Azure Bastion** (Developer SKU) for FZ-DC01 and confirmed that provisioning succeeded (Figure A2). An earlier capture shows the Bastion configuration page for FZ-ADMIN-AM (Figure E3).

## Configuration

No commands were needed for this lab; the work was done in the Azure portal. Settings visible in the screenshots: region East US 2, VM size Standard_D2alds_v6, Bastion SKU Developer.

## Troubleshooting

No deployment problems are documented in the project. The resource group name differs between screenshots; see the review report (N1).

## Actual Results

Both virtual machines were running in East US 2 (A1) and Azure Bastion showed a provisioning state of **Succeeded** (A2). A Bastion connection session is not shown.

## Screenshot Evidence

### Figure A1. Azure virtual machines running

![Figure A1: Azure virtual machines running](screenshots/A1-azure-vm-list-running.png)

*The Azure portal lists **FZ-ADMIN-AM** and **FZ-DC01**, both in **East US 2**, both **Running**, size Standard_D2alds_v6. The resource group column reads **FZ-ADMIN-RG** (see discrepancy N1 in the review report).*

### Figure A2. Azure Bastion provisioned for FZ-DC01

![Figure A2: Azure Bastion provisioned for FZ-DC01](screenshots/A2-azure-bastion-provisioned-fz-dc01.png)

*The Bastion page for **FZ-DC01** shows the Bastion **vnet-eastus2-2-bastion**, SKU **Developer** and Provisioning State **Succeeded**. The portal notes that the Developer SKU is not recommended for production, which is acceptable for this training lab.*

### Figure E1. Azure deployment complete for FZ-DC01 (earlier evidence)

![Figure E1: Azure deployment complete for FZ-DC01 (earlier evidence)](screenshots/E1-azure-deployment-complete-fz-dc01.png)

*The deployment completed successfully in the Azure portal. Carried over from the earlier version of the project document.*

### Figure E3. Azure Bastion configuration page (earlier evidence)

![Figure E3: Azure Bastion configuration page (earlier evidence)](screenshots/E3-azure-bastion-configuration-page.png)

*The Bastion configuration page for **FZ-ADMIN-AM** with SKU choices and the Deploy Bastion button. Carried over from the earlier version of the project document.*


## Skills Demonstrated

- Azure virtual machine deployment
- Azure region and resource organization
- Azure Bastion provisioning
