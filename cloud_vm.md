# Cloud VM: Oracle Cloud Instance (the "OCI")

> - Instance has a Public IP assigned
> - Internet Gateway
> - Routing rule including this IGW
> - Security list or Network Security Group opening necessary ports or protocols.

## OS

Canonical Ubuntu 22.04
This was the latest LTS version available on Oracle Cloud instance image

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
