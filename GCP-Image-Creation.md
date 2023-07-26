# Creating Images in GCP

## Image creation command

```bash
gcloud compute images create rhel-9-1-05-09-2023 --source-disk=rhel-9-1-05-09-2023 --source-disk-zone=us-central1-a
```

## Added software

```
mlocate buildah podman wget vim cockpit ca-certificates httpd mod_ssl git subscription-manager bash-completion tmux tuned tree nc nmstate man-db stress-ng buildah podman
```

## Special Satellite images
myee-satellite
myee-satellite-client