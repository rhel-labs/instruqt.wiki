## What is it?
An image of RHEL containing KVM is used for a subset of labs. In other words, virtual machines are nested in VMs provisioned in Instruqt for some labs.

## Current virt image

```
projects/tmm-instruqt-11-26-2021/global/images/virt-rhel-9-2-08-03-23-4
```
### October 11, 2023

This update enables logging in as root on the `rhel07` vm. This simplifies the `in-place-upgrades` lab.

```
virt-rhel-9-2-10-11-23-2
```

## Nested virtualization labs
This is a list of labs that currently use the virt image.

convert2rhel
edge-management
firewall-system-role
networking-basics
imagebuilder-service

## Image creation process
1) Create image in Insights Image Builder. 
2) Add extra software from this [list](https://github.com/rhel-labs/instruqt/wiki/GCP-Image-Creation#virt-image-compose).
3) Export image to TMM GCP project `tmm-instruqt-11-26-2021`.
4) Sanity check the image by logging into it. Provision a VM from the image in GCP.
    1) Launch the image with the following command to enable nested virtualization.

    ```bash
    gcloud compute instances create virt-test-jul26-2 --enable-nested-virtualization --zone=us-central1-a --min-cpu-platform="Intel Haswell" --image=projects/tmm-instruqt-11-26-2021/global/images/virt-rhel-9-2-07-26-2023-2-imagebuilder
    ```

    2) Check that the Instruqt SSH public key is added to `/root/.ssh/authorized_hosts`
    3) Ensure that the following VM qcow2 files are available in `/var/lib/libvirt/images`
        - `composer-api-ee3492f7-5d95-4c1b-a223-bbf04b9adef4-disk.qcow2`
        - `vm1`
        - `rhel07`
        - `centos`
        - `converted`
        - `rhel08`
        - `rhel09`
        - `upgraded08`
        - `upgraded09`
    4) Check that these qcow2 VMs have been imported into the `virtual machines` application in Web Console. If not, import them. **Make sure each VM is using an e1000 NIC.**
    5) Set the rhel user credentials to `redhat`.
    
    ## Virt image scripting 
    
    #### Hosts file
    Virt images require a special set up script. The `setup-<hostname>` script must contain the following
        - `virsh start <vm name>`
        - We need to wait for the VM to boot and the NIC to come online. To figure out if the NIC is online, we'll run a one-line script that looks for the NIC based on its MAC address. As well, this script will append the IP address matching the specified MAC address to the VM name into the `/etc/hosts` file.

    ```bash
    while ! [ $( arp -an | grep 52:54:00:68:79:84 | awk '{print $2}' | tr -d '()' )  ]; do echo "Waiting for arp to return centos MAC address."; sleep 10; done;
    echo "$( arp -an | grep 52:54:00:68:79:84 | awk '{print $2}' | tr -d '()' ) centos" >> /etc/hosts
    ```

    Here's a list of the MAC addresses.

    ```bash
    # MAC Addresses
    # vm1:          52:54:00:d6:0c:72
    # centos:       52:54:00:68:79:84
    # converted:    52:54:00:87:d3:fc
    # rhel07:       52:54:00:02:ce:bb
    # rhel08:       52:54:00:43:26:d3
    # rhel09:       52:54:00:7f:e1:4e
    # upgraded08:   52:54:00:22:37:93
    # upgraded09:   52:54:00:e6:14:ee
    ```

    For more information, see this [script](https://github.com/rhel-labs/instruqt/blob/master/convert2rhel/track_scripts/setup-host)

    #### Instruqt VM terminal
    The Instruqt VM terminal requires the terminal tab look like this:
    ```
    tabs:
    - title: centos
      type: terminal
      hostname: host
      cmd: ssh -o "StrictHostKeyChecking no" root@centos
    ```

    The `cmd` key-value pair creates a tab in Instruqt that creates an SSH session with the VM.
## Software
See [this page](https://github.com/rhel-labs/instruqt/wiki/GCP-Image-Creation#virt-image-compose)