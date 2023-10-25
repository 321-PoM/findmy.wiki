# Cloud VM: Azure VM
- Name: `findmy-vm`
- Region: West US 2
- OS: Ubuntu Server 22.04 LTS x64
  
## Scaling
- With initial investigation, we decided not to run multiple VM instances, and run single instance.
    - We don't require heavy computational power.
    - We will not need horizontal scaling (scale out).
- Vertical scaling in Azure is easy.
    - [Change the size of a virtual machine](https://learn.microsoft.com/en-us/azure/virtual-machines/resize-vm?tabs=portal)

## SKU
- For now, we will use `Standard_B1s` ([US$7.59/Month](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes-b-series-burstable))    

## Disk
- For now, Image default (30GiB)

## Connect

### Public IP
Request Junsu.

### SSH
Request Junsu for ssh public key.

> _**Notes:**_              
> - Make sure to move your public key to `.ssh` keys folder.
> - Make sure to configure your public key permission level. e.g. `chmod 0700 $HOME/.ssh/findmy-vm_key.pem`

---

## Setup

### Environment
- Installed MySQL 

### Packages

### Security

#### Firewall (os-level)
(**Deprecated**)

- Check firewall status

  > `sudo firewall-cmd --list-all`

- Open port 3306 for the MySQL

  > `sudo firewall-cmd --permanent --add-port=3306/tcp`

- Reload
  > `sudo firewall-cmd --reload`

### Firewall

Using `ufw` to manage firewall.
- To check status: `sudo ufw status``
- Allow port 3306
    > `sudo ufw allow 3306/tcp`

#### Virtual network
VM is under vnet `findmy-vm-vnet`

- Added an inbound rule for 
    - port 22 (ssh)
    - port 3306 (MySQL)
- Configure Internet Gateway and Route table
