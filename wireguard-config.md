# RHEL9
# RHEL8
## Update RHEL8 Image
```
yum update -y
```

## Install Wireguard
```
yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-8.noarch.rpm https://www.elrepo.org/elrepo-release-8.el8.elrepo.noarch.rpm
```

```
yum install kmod-wireguard wireguard-tools
```

## Generate private and public keys.

```
cd /etc/wireguard
wg genkey | tee privatekey | wg pubkey > publickey
```

## Add the public key to the wireguard server wg0.conf

## Create wg0.conf file on host

