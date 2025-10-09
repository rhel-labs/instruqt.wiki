# Red Hat Lightspeed services installation from ISO

## Install skopeo

```bash
foreman-maintain packages install skopeo
```

## Mount the iso

[Official Docs](https://docs.redhat.com/en/documentation/red_hat_satellite/6.17/html/installing_satellite_server_in_a_disconnected_network_environment/installing_server_disconnected_satellite#configuring-the-base-operating-system-with-offline-repositories_satellite)

```bash
mkdir /media/sat
mount -o loop sat-DVD.iso /media/sat
```

## Run the script that copies all the stuff you need on to the server

```bash
cd /media/sat
./setup_containers
```

## Enable Red Hat Lightspeed services

```bash
satellite-installer --scenario satellite --enable-iop
```

## Test Advisor

```bash
[root@sat618-client2 ~]# ssh-keygen
Generating public/private ed25519 key pair.
Enter file in which to save the key (/root/.ssh/id_ed25519):
Enter passphrase for "/root/.ssh/id_ed25519" (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /root/.ssh/id_ed25519
Your public key has been saved in /root/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:NBYlpSVw3/mPhRtEdzbeOSxvf+k6i+YMEezijr6D5kc root@sat618-client2.lab
The key's randomart image is:
+--[ED25519 256]--+
|      ..=o+   ..+|
|       ..B . ooo=|
|        =o. o..=.|
|       o...  oo..|
|       .So    +o.|
|     E. . .   .*o|
|    o  . .    o.+|
|   o oo   o.... .|
|  o.o+o.  o+ o+. |
+----[SHA256]-----+
[root@sat618-client2 ~]# ls .ssh/
authorized_keys  id_ed25519  id_ed25519.pub
```

```bash
chmod 777 .ssh/id_ed25519
insights-client
```

Trigger data collection.

```bash
Starting to collect Insights data for sat618-client2.lab
```
