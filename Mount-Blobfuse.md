# How to mount Azure Blob Storage using BlobFuse

## Step 1: Install BlobFuse

BlobFuse can be installed from Microsoft repository for Linux by using simple command to install the BlobFuse package. In addition, there is an option to build the binary from the source code. Instructions for installation - [here](./Blobfuse2-Installation)

Visit [this](./Blobfuse2-Supported-Platforms) page to see list of supported Linux distros.

## Step 2: Mount a Blob storage container using BlobFuse

There are two methods available for mounting:

1. Command-line interface (CLI) 
1. Configuration file (config file)

You must also decide if you want to mount BlobFuse in Caching mode (File Cache) or Streaming mode (Block cache) before mounting. For guidance, please refer [this guide](https://github.com/Azure/azure-storage-fuse/wiki/Blobfuse2%E2%80%90Config-Guide).

### Command-line interface (CLI)

This is the simplest way to mount by specifying Caching (File cache) mode or Streaming (Block cache) mode in the mount command. The parameters like memory, disk limits, and parallelism are automatically decided based on system configuration.

> [!NOTE]
> Azure storage configurations like account name, container name, auth type and authentication details should be provided via. [Environment Variables](./Blobfuse2‐Environment-Variables) as shown below:

```
AZURE_STORAGE_AUTH_TYPE="msi"
AZURE_STORAGE_ACCOUNT="mystorageaccount"
AZURE_STORAGE_IDENTITY_OBJECT_ID="myobjectid"
AZURE_STORAGE_ACCOUNT_CONTAINER="mycontainer"
```

Then, BlobFuse can be mounted in Caching (file cache) mode using the command:

```
# blobfuse2 mount <mount path> --tmp-path=<local_cache_path>
```

Or Streaming (block cache) mode using following command:

```
# blobfuse2 mount <mount path> --streaming
```

For more precise control over mount settings, you may specify them through individual command-line interface (CLI) parameters. Please refer the [complete list of cli parameters](./Blobfuse2‐Cli‐Parameters).

The following is an example command for mounting with Caching (File cache) mode:

```
# blobfuse2 mount <mount path> --tmp-path=<local cache path> --attr-cache-timeout=120 --file-cache-timeout=120
```

The following is an example command for mounting with Streaming (Block cache) mode:

```
# blobfuse2 mount <mount path> --streaming --attr-cache-timeout=120
```

### Using a configuration file (config file)

You should specify the necessary BlobFuse configuration and Azure storage credentials in a configuration file in YAML format, which BlobFuse can then use to mount with the following command:

```
# blobfuse2 mount <mount path> –-config-file=<config file>
```

[Sample File Cache Config](https://github.com/Azure/azure-storage-fuse/blob/main/sampleFileCacheConfig.yaml) 

[Sample Block-Cache Config](https://github.com/Azure/azure-storage-fuse/blob/main/sampleBlockCacheConfig.yaml) 

[All Config options](https://github.com/Azure/azure-storage-fuse/blob/main/setup/baseConfig.yaml)

Guidance for creating a configuration file can be found [here](https://github.com/Azure/azure-storage-fuse/wiki/BlobFuse2-ConfigFile).

> [!NOTE]
> Config file can be automatically generated with partially pre-filled settings using the command *gen-config*. Refer the [page](./Blobfuse2‐Generate-Config) for details. 

Permissions
-----------
When a container is mounted with the default options, all files get 770 permissions and are accessible only by the user who does the mounting. To allow any user to access the BlobFuse2 mount, mount BlobFuse2 by using the --allow-other option. You also can configure this option in the YAML config file.

As stated earlier, chown operations are not supported for either block blob storage (FNS) or Data Lake Storage (HNS). FNS storage accounts do not support chmod operations, HNS storage accounts do support chmod operations but only on child objects inside of the mount directory, not on the root mount directory. chmod may appear to succeed on mounted FNS containers or the HNS root mount directory, but the operation doesn't actually succeed.