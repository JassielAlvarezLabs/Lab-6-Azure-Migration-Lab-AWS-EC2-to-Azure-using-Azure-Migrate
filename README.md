# Lab 06: Azure Migration Lab: AWS EC2 to Azure using Azure Migrate

I moved a running Windows Server from Amazon Web Services (AWS) to Microsoft Azure. After the move, the server had the same name, the same Windows version and the same login. Only the cloud changed.

**Walkthrough video:** coming soon

## The Lab in One Minute

| Question | Answer |
| --- | --- |
| What did I move? | One Windows Server 2022 virtual machine (VM) |
| From where? | AWS Elastic Compute Cloud (EC2), Ohio region |
| To where? | An Azure VM, Central US region |
| Which tool did the move? | Azure Migrate (now shown as Azure Catalyst in the portal) |
| How were the resources deployed? | Terraform, with one folder per cloud |
| Did it work? | Yes. I logged in to the server in Azure with its original password. |

**Why it matters:** companies move servers between clouds to save money, meet compliance rules or combine systems after buying another business. This lab follows the same steps: discover, assess, copy, test, then switch over.

## Architecture

```mermaid
flowchart TB
    subgraph AWS["AWS (us-east-2)"]
        EC2["Source server<br/>Windows Server 2022"]
    end

    subgraph AZ["Azure (Central US)"]
        subgraph SRC["Staging: rg-migrate-source-jassiel"]
            DISC["Discovery appliance<br/>finds and measures the server"]
            REPL["Replication appliance<br/>receives the disk copy"]
            PROJ["Azure Migrate project<br/>assessment and tracking"]
            VAULT["Recovery Services vault<br/>manages replication"]
        end
        subgraph TGT["Target: rg-migrate-target-jassiel"]
            VM["Migrated server<br/>Windows Server 2022"]
        end
    end

    DISC -->|"1. Reads server details (port 5985)"| EC2
    DISC -->|"2. Sends results"| PROJ
    EC2 -->|"3. Copies the disk (ports 443 and 9443)"| REPL
    REPL -->|"4. Replicates"| VAULT
    VAULT -->|"5. Creates the VM at cutover"| VM
```

**How to read it:** the discovery appliance looks at the AWS server and reports what it finds. The replication appliance receives a copy of the server's disk. At cutover, Azure creates a new VM from that copy.

## How the Migration Works

```mermaid
flowchart LR
    A["Deploy<br/>both clouds"] --> B["Discover<br/>the server"]
    B --> C["Assess<br/>size and cost"]
    C --> D["Replicate<br/>the disk"]
    D --> E["Test<br/>a practice copy"]
    E --> F["Cut over<br/>for real"]
    F --> G["Verify<br/>it matches"]
```

## What I Did, Step by Step

### 1. Deployed the AWS side

I used Terraform to deploy a network, a firewall (security group), the access permissions and one Windows Server 2022 machine. This was the server to migrate.

### 2. Deployed the Azure side

I used Terraform again to deploy the Azure network, storage, a vault and two resource groups. One group held the migration tools, and the other was where the migrated server would land. I created the Azure Migrate project in the portal because Terraform does not support it.

### 3. Discovered the server

I set up a discovery appliance, which is a Windows VM running Microsoft's discovery software. It signed in to the AWS server and sent its details to Azure Migrate.

### 4. Assessed the server

Azure Migrate checked whether the server could run in Azure and what it would cost.

| Result | Value |
| --- | --- |
| Readiness | Ready, with no blocking issues |
| Recommended size | Standard_D2as_v5 |
| Estimated cost | $143.02 per month if left running (pay-as-you-go) |

### 5. Copied the server to Azure

I set up a second appliance for replication and installed Microsoft's Mobility agent on the AWS server. The agent sent a full copy of the disk to Azure, then kept it up to date. I waited until the status showed **Protected**.

### 6. Tested before the real move

I ran a test migration, which creates a practice copy without touching the original. I logged in, confirmed the server name and network address, then deleted the copy.

### 7. Cut over and verified

I ran the real migration, gave the new server a public IP address and logged in.

| Check | In AWS | In Azure |
| --- | --- | --- |
| Server name | EC2AMAZ-EPCKNVG | EC2AMAZ-EPCKNVG |
| Windows version | Windows Server 2022 Datacenter | Windows Server 2022 Datacenter |
| Login | Administrator | Same account and password |
| Private network | 10.0.1.0/24 | 10.1.1.0/24 |

The network address is supposed to change, because the server now lives on a different network.

## Problems I Solved

Some settings in the lab guide no longer worked, so I had to find out why and fix them.

| What went wrong | Why | How I fixed it |
| --- | --- | --- |
| AWS refused to create the network | My account was only allowed to use one region | Switched to us-east-2 and used the matching Windows image |
| Azure refused my vault settings | Soft delete could not be turned off | Left it on and imported the vault into Terraform |
| The VM size was not available | Azure is limiting capacity for older VM sizes | Used a newer v6 size with a Generation 2 Windows image |
| The appliance could not sign in | Security defaults blocked device code sign-in | Allowed it temporarily, only to register the appliances |
| Discovery needed a closed port | Port 5985 was not open | Opened it to the appliances only, not the whole internet |
| The replication installer stopped | It needed 600 GB of free space | Increased the disk to 1 TB |
| The replication appliance failed its CPU check | It counts physical cores, and my 8 vCPU size had only 4 | Moved to a size where each vCPU is a full core |
| The recommended VM size had a limit of 0 | New subscriptions can start with no quota for some sizes | Requested a quota increase before cutover |

## What I Learned

- **vCPUs and cores are not the same.** Many VM sizes give you two vCPUs for each physical core.
- **Check quota and capacity separately.** Quota is what your account may use. Capacity is what the region has available right now.
- **Always run a test migration.** It showed that the server started and accepted its login before I made the real move.
- **"Agentless" depends on the source.** Moving a server from AWS this way needed an agent installed on it.

## Tools Used

- **Terraform:** deployed the resources in both clouds
- **Azure Migrate:** discovery, assessment and migration
- **Azure Site Recovery:** copied the disk behind the scenes
- **AWS EC2:** hosted the original server
- **AWS CLI and Azure CLI:** command-line tools for checks and small changes
- **PowerShell and Remote Desktop:** set up and verified the servers

## Files in This Repo

```
aws-side/        Terraform for the source server in AWS
azure-side/      Terraform for the Azure network, vault and appliances
.gitignore       Keeps passwords and Terraform state out of GitHub
README.md        This page
```

## Run It Yourself

You need an AWS account, an Azure subscription, Terraform, the AWS CLI and the Azure CLI.

1. Create a `terraform.tfvars` file in each folder with your own name and passwords.
2. Deploy AWS:

   ```powershell
   cd aws-side
   terraform init
   terraform apply
   ```

3. Deploy Azure:

   ```powershell
   cd ../azure-side
   terraform init
   terraform apply
   ```

4. Create the Azure Migrate project in the portal, then follow steps 3 to 7 above.

**Cost:** this lab runs several VMs in two clouds. Delete everything as soon as you finish.

## Clean Up

Delete things in this order to avoid errors:

1. Stop replication in the Azure Migrate project.
2. Run `terraform destroy` in `aws-side`.
3. Delete the target resource group, which holds the migrated server.
4. Run `terraform destroy` in `azure-side`.
5. Delete the source resource group if anything created in the portal is still in it.

## Security Notes

- Passwords and Terraform state files are excluded from this repo.
- Port 5985 was open only to the two appliances.
- Remote Desktop was open to the internet for this short lab. In production, I would limit it to specific IP addresses or use a private connection.
