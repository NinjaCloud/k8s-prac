# Lab: Create an Azure Kubernetes Service (AKS) Cluster Using Terraform

## Objective

In this lab, you will use **Terraform from Azure Cloud Shell (Bash)** to create an AKS cluster in an **existing Azure resource group**.

At the end of the lab, you will have:

- One AKS cluster.
- One Linux node pool using the **Ubuntu** node image.
- **Two worker nodes** in the node pool.
- The VM size of your choice, based on availability in your Azure region.

> **Important:** The resource group must already exist. This lab reads the resource group and its location; Terraform will not create or delete the resource group.

## Prerequisites

- An active Azure subscription.
- Access to the Azure portal and Azure Cloud Shell.
- An existing resource group.
- Permission to create AKS and related networking resources in that resource group.
- Sufficient regional vCPU quota for the selected VM size.

## Step 1: Open Azure Cloud Shell

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. Select the **Cloud Shell** icon from the top menu.
3. Select **Bash**.
4. If prompted for storage, complete the Cloud Shell storage setup.

Cloud Shell includes Azure CLI and normally includes Terraform. We will check the Terraform installation and install/update it if required.

## Step 2: Check and install Terraform

Check whether Terraform is already available:

```bash
terraform version
```

If a Terraform version is displayed, Terraform is installed. You can continue to Step 3.

If Terraform is missing or you need a newer version:

1. Open the official [Terraform downloads page](https://developer.hashicorp.com/terraform/install).
2. Select the Linux AMD64 download.
3. Copy the download URL for the version you want to install.
4. In Cloud Shell, run the following commands, replacing the URL with the one you copied:

```bash
cd ~
curl -LO "<PASTE_TERRAFORM_LINUX_AMD64_DOWNLOAD_URL>"
```

Unzip the downloaded file:

```bash
unzip terraform_*.zip
```

Create a personal bin directory and move Terraform into it:

```bash
mkdir -p ~/bin
mv terraform ~/bin/
```

Add this directory to the PATH for the current Cloud Shell session:

```bash
export PATH="$HOME/bin:$PATH"
```

Verify the installation:

```bash
terraform version
```

If you close and reopen Cloud Shell, add `export PATH="$HOME/bin:$PATH"` to `~/.bashrc` and run `source ~/.bashrc` so the command remains available.

## Step 3: Sign in and select the Azure subscription

Cloud Shell normally signs you in automatically. Check the active account and subscription:

```bash
az account show --output table
```

If you have multiple subscriptions, list them:

```bash
az account list --output table
```

Set the subscription you want to use:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

Confirm the selected subscription:

```bash
az account show --query "{Subscription:name, SubscriptionId:id}" --output table
```

Terraform will use the Azure CLI sign-in in Cloud Shell.

## Step 4: Identify the existing resource group

List the available resource groups:

```bash
az group list --output table
```

Set a shell variable to the name of the resource group created earlier:

```bash
RG_NAME="<YOUR_EXISTING_RESOURCE_GROUP_NAME>"
```

Check that the resource group exists and note its location:

```bash
az group show --name "$RG_NAME" --query "{Name:name, Location:location}" --output table
```

If the command returns the resource group details, continue. If it does not, check the resource group name and the selected subscription.

## Step 5: Choose an available VM size

The AKS node pool will contain **two Ubuntu Linux nodes**. You must choose a VM size that is available in the resource group's region and has sufficient quota.

Get the resource group's region:

```bash
LOCATION=$(az group show --name "$RG_NAME" --query location --output tsv)
echo "$LOCATION"
```

List some available VM sizes in that region:

```bash
az vm list-skus \
  --location "$LOCATION" \
  --resource-type virtualMachines \
  --query "[?restrictions==null].{Name:name, vCPUs:capabilities[?name=='vCPUs'].value | [0]}" \
  --output table
```

Choose a suitable size from the output. For a basic learning cluster, a general-purpose size with 2 or more vCPUs per node is a reasonable starting point, subject to subscription quota and regional availability.

For example, you may use `Standard_D2s_v5` **only if it is available** in your region and subscription. The VM size affects the cost of the cluster.

Set your selected size in a variable. Replace the example if you selected another size:

```bash
NODE_VM_SIZE="Standard_D2s_v5"
```

## Step 6: Create a working directory

Create a directory for the Terraform configuration:

```bash
mkdir aks-terraform-lab
cd aks-terraform-lab
```

Confirm your current directory:

```bash
pwd
```

## Step 7: Create the Terraform configuration

Create a file named `main.tf`:

```bash
code main.tf
```

If the editor does not open, use the Cloud Shell editor or create the file with:

```bash
nano main.tf
```

Paste the following Terraform configuration into `main.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

# Read the existing resource group.
data "azurerm_resource_group" "existing" {
  name = var.resource_group_name
}

# Create the AKS cluster in the existing resource group.
resource "azurerm_kubernetes_cluster" "aks" {
  name                = var.aks_cluster_name
  location            = data.azurerm_resource_group.existing.location
  resource_group_name = data.azurerm_resource_group.existing.name
  dns_prefix          = var.dns_prefix

  default_node_pool {
    name       = "agentpool"
    node_count = 2
    vm_size    = var.node_vm_size
    os_sku     = "Ubuntu"
  }

  identity {
    type = "SystemAssigned"
  }

  tags = {
    Environment = "Learning"
    CreatedBy   = "Terraform"
  }
}

output "aks_cluster_name" {
  value = azurerm_kubernetes_cluster.aks.name
}

output "aks_resource_group" {
  value = data.azurerm_resource_group.existing.name
}

output "aks_node_vm_size" {
  value = var.node_vm_size
}

output "aks_kubernetes_version" {
  value = azurerm_kubernetes_cluster.aks.kubernetes_version
}
```

Save the file and close the editor.

## Step 8: Create the variables file

Create a file named `variables.tf`:

```bash
nano variables.tf
```

Paste the following code:

```hcl
variable "subscription_id" {
  description = "Azure subscription ID"
  type        = string
}

variable "resource_group_name" {
  description = "Name of the existing resource group"
  type        = string
}

variable "aks_cluster_name" {
  description = "Name of the AKS cluster"
  type        = string
  default     = "my-terraform-aks"
}

variable "dns_prefix" {
  description = "DNS prefix for the AKS cluster"
  type        = string
  default     = "myterraformaks"
}

variable "node_vm_size" {
  description = "Azure VM size for each AKS worker node"
  type        = string
  default     = "Standard_D2s_v5"
}
```

Save and close the file.

## Step 9: Create the Terraform values file

Get the subscription ID:

```bash
SUBSCRIPTION_ID=$(az account show --query id --output tsv)
echo "$SUBSCRIPTION_ID"
```

Create a file named `terraform.tfvars`:

```bash
nano terraform.tfvars
```

Add the following values. Replace the resource group name and VM size with the values you selected:

```hcl
subscription_id     = "<YOUR_SUBSCRIPTION_ID>"
resource_group_name = "<YOUR_EXISTING_RESOURCE_GROUP_NAME>"
aks_cluster_name    = "my-terraform-aks"
dns_prefix          = "myterraformaks"
node_vm_size        = "Standard_D2s_v5"
```

Save and close the file.

> Use the exact subscription ID displayed in Step 9. The VM size in this file must match the size you selected in Step 5.

## Step 10: Initialize Terraform

Run:

```bash
terraform init
```

Terraform downloads the Azure Resource Manager provider required to manage Azure resources.

You should see a message similar to:

```text
Terraform has been successfully initialized!
```

## Step 11: Validate the Terraform configuration

Run:

```bash
terraform validate
```

Expected result:

```text
Success! The configuration is valid.
```

If validation reports an error, check the spelling and syntax in `main.tf`, `variables.tf`, and `terraform.tfvars`.

## Step 12: Review the Terraform execution plan

Run:

```bash
terraform plan -out main.tfplan
```

Review the plan carefully. Confirm that:

- Terraform will create one AKS cluster.
- The cluster will be created in your existing resource group.
- The default node pool has `node_count = 2`.
- The node image setting is `Ubuntu`.
- The selected VM size is correct.

The plan should show the AKS cluster as a resource to be created. It should not show the existing resource group being created or deleted.

## Step 13: Create the AKS cluster

If the plan is correct, apply it:

```bash
terraform apply main.tfplan
```

Terraform will provision the AKS cluster and its required Azure resources. This can take several minutes.

Because you are applying a saved plan file, Terraform applies the reviewed plan directly without asking you to approve it again. If you want an additional confirmation step, run `terraform apply` without the plan filename and review the proposed changes before typing `yes`.

## Step 14: Verify the AKS cluster in Azure

Check the cluster:

```bash
az aks show \
  --resource-group "$RG_NAME" \
  --name my-terraform-aks \
  --query "{Name:name, Location:location, ProvisioningState:provisioningState, KubernetesVersion:kubernetesVersion}" \
  --output table
```

You can also verify it in the Azure portal:

1. Open the Azure portal.
2. Search for **Kubernetes services**.
3. Select `my-terraform-aks`.
4. Review the cluster overview and node pools.

## Step 15: Connect to the AKS cluster

Download the cluster credentials into your Cloud Shell kubeconfig:

```bash
az aks get-credentials \
  --resource-group "$RG_NAME" \
  --name my-terraform-aks
```

Check the worker nodes:

```bash
kubectl get nodes -o wide
```

You should see two worker nodes. Their operating system image should indicate Ubuntu Linux.

Check the nodes in more detail:

```bash
kubectl describe nodes
```

## Step 16: Clean up the resources

**Important:** AKS and its associated networking resources can incur charges while they exist. Delete the cluster when you have finished the lab.

From the same directory containing the Terraform files and state file, run:

```bash
terraform destroy
```

Review the resources Terraform proposes to delete. Type `yes` only if you are sure you want to remove the AKS cluster.

> This Terraform configuration reads the existing resource group as a data source. It does not manage or delete the resource group itself. However, the AKS cluster and resources created for it will be removed.

---

## Expected Result

At the end of this lab:

| Setting | Expected value |
|---|---|
| Azure service | Azure Kubernetes Service (AKS) |
| Deployment tool | Terraform |
| Execution environment | Azure Cloud Shell (Bash) |
| Resource group | Existing resource group |
| Node operating system | Ubuntu Linux |
| Node count | 2 |
| Node VM size | Selected by the student |
| Cluster identity | System-assigned managed identity |

## Student Practice Questions

1. Which Terraform resource is used to create an AKS cluster?
2. Why do we use a `data` block for the resource group?
3. Which argument defines the number of worker nodes?
4. Which argument defines the VM size of each worker node?
5. Which setting specifies the Ubuntu node image?
6. What is the purpose of `terraform init`?
7. What is the difference between `terraform plan` and `terraform apply`?
8. Which command is used to connect `kubectl` to the AKS cluster?

## Reference Documentation

- [Create an AKS cluster using Terraform - Microsoft Learn](https://learn.microsoft.com/en-us/azure/aks/learn/quick-kubernetes-deploy-terraform)
- [Install and configure Terraform in Azure Cloud Shell - Microsoft Learn](https://learn.microsoft.com/en-us/azure/developer/terraform/get-started-cloud-shell-bash)
- [AzureRM Terraform provider documentation](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/kubernetes_cluster)
