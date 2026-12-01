# Blobfuse2 Docker Container

The documentation of the BlobFuse2 container images is now in the repository: [docker/README.md](https://github.com/Azure/azure-storage-fuse/blob/main/docker/README.md). It covers:

- pulling the images from the GitHub Container Registry (`ghcr.io/azure/blobfuse2`) and Azure Container Registry (`blobfuse2containers.azurecr.io`), and which tags and architectures are available;
- running a container, the credentials it accepts, and using your own configuration file;
- unmounting with `docker exec <container> bash unfuse`;
- building an image from source.

Quick start:

```bash
export AZURE_STORAGE_ACCOUNT=<storage account name>
export AZURE_STORAGE_ACCOUNT_CONTAINER=<container name>
export AZURE_STORAGE_ACCESS_KEY=<account key>

docker run -d --name blobfuse2 \
    --cap-add SYS_ADMIN --device /dev/fuse --security-opt apparmor=unconfined \
    -e AZURE_STORAGE_ACCOUNT -e AZURE_STORAGE_ACCOUNT_CONTAINER -e AZURE_STORAGE_ACCESS_KEY \
    ghcr.io/azure/blobfuse2:latest
```

The storage container is mounted at `/mnt/blobfuse_mnt` inside the container.
