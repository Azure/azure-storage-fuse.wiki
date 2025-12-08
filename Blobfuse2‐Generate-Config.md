# How to create a configuration file

BlobFuse needs following important configuration to mount Blob Storage account:

1. Pipeline configuration: Helps to determine the components to be engaged. For example:

```
components:
- libfuse
- block_cache
- file_cache
- attr_cache
- azstorage
																 
```

> [!NOTE]
> Only one of filecache or blockcache can be used.

1. Cache configuration: BlobFuse2 has 2 modes - Caching (File Cache) and Streaming (Block cache). Choosing the caching mode is crucial in getting optimal performance for your workload. Details about caching modes are present [here](./How-Blobfuse2-Works). 

   Note: You should only mention component related to one caching mode in pipeline configuration. For example:

```
file_cache:
  path: /tmp/blobfusecache
  timeout-sec: 120 
```

 or

```
block_cache:
  block-size-mb: 16
  mem-size-mb: 80
  disk-timeout-sec: 120
```

1. Azure storage configuration: It contains settings for connecting to an Azure Storage account. This includes parameters for storage account name, account key, blob container name, endpoint URL, and authentication mode (such as key, msi, or spn). For example:

```
azstorage:
  type: adls
  account-name: myaccount
  container: mycontainer
  endpoint: blob.core.windows.net
  mode: msi
  appid: myappid
```

In addition, there are other optional configuration setting which can be used to fine tune the mount. For details about the configuration options, refer the [baseSampalConfig](https://github.com/Azure/azure-storage-fuse/blob/main/setup/baseConfig.yaml) and [config file best practices.](https://github.com/Azure/azure-storage-fuse/wiki/Config-File-Best-Practices)