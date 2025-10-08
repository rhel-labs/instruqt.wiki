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

### Run the script that copies all the stuff you need on to the server

```bash
/media/sat/setup_containers
```

### Enable Red Hat Lightspeed services

```bash
satellite-installer --scenario satellite --enable-iop
```
