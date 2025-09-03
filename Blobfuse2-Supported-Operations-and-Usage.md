## Supported Operations
The general format of the Blobfuse2 commands is `blobfuse2 [command] [arguments] --[flag-name]=[flag-value]`
* `help` - Help about any command
* `mount` - Mounts an Azure container as a filesystem. The supported containers include
  - Azure Blob Container
  - Azure Datalake Gen2 Container
* `mount all` - Mounts all the containers in an Azure account as a filesystem. The supported storage services include
  - [Blob Storage](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)
  - [Datalake Storage Gen2](https://docs.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction)
* `mount list` - Lists all Blobfuse2 filesystems.
* `secure decrypt` - Decrypts a config file.
* `secure encrypt` - Encrypts a config file.
* `secure get` - Gets value of a config parameter from an encrypted config file.
* `secure set` - Updates value of a config parameter.
* `unmount` - Unmounts the Blobfuse2 filesystem.
* `unmount all` - Unmounts all Blobfuse2 filesystems.
* `unmount all --lazy` - Unmounts all Blobfuse2 filesystems in lazy unmount mode.
* `gen-config` -  Auto generate recommended blobfuse2 config file.
## Usage
- Mount with blobfuse2
    * blobfuse2 mount \<mount path\> --config-file=\<config file\>
- Mount blobfuse2 using legacy blobfuse config and cli parameters
    * blobfuse2 mountv1 \<blobfuse mount cli with options\>
- Mount all containers in your storage account
    * blobfuse2 mount all \<mount path\> --config-file=\<config file\>
- List all mount instances of blobfuse2
    * blobfuse2 mount list
- Unmount blobfuse2
    * sudo fusermount3 -u \<mount path\>
- Unmount blobfuse2 in lazy mode
    * sudo fusermount3 -u \<mount path\> --lazy
- Unmount all blobfuse2 instances
    * blobfuse2 unmount all 
- Auto generate config file
    * blobfuse2 gen-config --tmp-path=\<local cache path\> --o \<path to save generated config\>
    * blobfuse2 gen-config --block-cache --o \<path to save generated config\>

<!---TODO Add Usage for mount, unmount, etc--->