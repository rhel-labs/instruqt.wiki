# Creating Images in GCP

## Image creation command

```bash
gcloud compute images create rhel-9-1-05-09-2023 --source-disk=rhel-9-1-05-09-2023 --source-disk-zone=us-central1-a
```

## Added software

```
mlocate buildah podman wget vim cockpit ca-certificates httpd mod_ssl git subscription-manager bash-completion tmux tuned tree nc nmstate man-db stress-ng libguestfs
```

## virt image compose
```json
{
  "distribution": "rhel-92",
  "image_name": "myee-virt",
  "image_requests": [
    {
      "architecture": "x86_64",
      "image_type": "gcp",
      "upload_request": {
        "type": "gcp",
        "options": {
          "share_with_accounts": [
            "user:myee@redhat.com"
          ]
        }
      }
    }
  ],
  "customizations": {
    "packages": [
      "mlocate",
      "buildah",
      "podman",
      "wget",
      "vim-enhanced",
      "cockpit",
      "cockpit-machines",
      "cockpit-pcp",
      "cockpit-podman",
      "cockpit-session-recording",
      "cockpit-storaged",
      "cockpit-composer",
      "cockpit-packagekit",
      "cockpit-system",
      "ca-certificates",
      "httpd",
      "mod_ssl",
      "git",
      "subscription-manager",
      "bash-completion",
      "tmux",
      "tuned",
      "tree",
      "nmap-ncat",
      "nmstate",
      "man-db",
      "stress-ng",
      "libguestfs",
      "libguestfs-bash-completion"
    ],
    "filesystem": [
      {
        "mountpoint": "/",
        "min_size": 21474836480
      }
    ]
  }
}
```

## Special Satellite images
myee-satellite
myee-satellite-client

## Red Hat Insights Compose request

```json
{
  "client_id": "api",
  "customizations": {
    "packages": [
      "mlocate",
      "buildah",
      "podman",
      "wget",
      "vim-enhanced",
      "cockpit",
      "cockpit-machines",
      "cockpit-pcp",
      "cockpit-podman",
      "cockpit-session-recording",
      "cockpit-composer",
      "cockpit-packagekit",
      "cockpit-storaged",
      "cockpit-system",
      "ca-certificates",
      "httpd",
      "mod_ssl",
      "git",
      "subscription-manager",
      "bash-completion",
      "tmux",
      "tuned",
      "tree",
      "nmap-ncat",
      "nmstate",
      "man-db",
      "stress-ng",
      "libguestfs",
      "libguestfs-bash-completion"
    ]
  },
  "distribution": "rhel-94",
  "image_description": "Instruqt 9.4 image",
  "image_name": "myee-instruqt-9.4",
  "image_requests": [
    {
      "architecture": "x86_64",
      "image_type": "gcp",
      "upload_request": {
        "options": {
          "share_with_accounts": [
            "user:myee@redhat.com"
          ]
        },
        "type": "gcp"
      }
    }
  ]
}
```