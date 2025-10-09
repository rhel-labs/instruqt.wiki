# Installing Satellite from ISO

## Remove google-guest-agent

The `google-guest-agent` will periodically reset the hostname and edit the `/etc/hosts`. Remove it.

```bash
dnf remove -y google-guest-agent
```

## Register the system

```bash
subscription-manager register something something
```

## Update the system

```bash
dnf update -y
```

## Install skopeo

```bash
dnf install -y skopeo
```

## Mount the iso

```bash
mkdir /media/sat
mount -o loop /tmp/Satellite-6.18-RHEL-9-20251008.n.2-x86_64-dvd.iso /media/sat/
```

## Install the satellite packages

```bash
cd /media/sat/
./install_packages --nogpgsigs
```

## Install Satellite

```bash
satellite-installer --scenario satellite \
--foreman-initial-organization "Acme Org" \
--foreman-initial-location "Kicking_Horse" \
--foreman-initial-admin-username admin \
--foreman-initial-admin-password bc31c9a6-9ff0-11ec-9587-00155d1b0702 \
--tuning development \
--foreman-proxy-plugin-remote-execution-script-install-key true
```

## Install iop packages

```bash
/media/sat/setup_containers
```

## Install iop

```bash
satellite-installer --scenario satellite --enable-iop
```
