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

## Setup

### Packages

- Install Python
- Install PostgresSQL

### IP Address

Assigned reserved IP address

### Security

#### Firewall (os level)

- Check firewall status

  > `firewall-cmd --list-all`

- Open port 5432 for the PostgreSQL

  > `firewall-cmd --permanent --add-port=5432/tcp`

- Reload
  > `firewall-cmd --reload`

### Firewall

Using `ufg` to manage firewall.

- Allow port 5432

#### VNIC / Subnet

- Added an ingress rule for port 22 (ssh)
- New ingress rule for PostgreSQL, port 5432
- Configure Internet Gateway and Route table

#### SSH

I created new `ed25519` ssh-key
`ssh -i /{PATH_TO_.SSH_KEY}/id_ed25519 ubuntu@XXX.X.XXX.XXX`
Note that `ubuntu` is the default user name for OCI
