## CLI Parameters
- Note: Blobfuse2 accepts all CLI parameters that Blobfuse does, but may ignore parameters that are no longer applicable. 
- General options
    * `--config-file=<PATH>`: The path to the config file.
    * `--log-level=<LOG_*>`: The level of logs to capture.
    * `--log-file-path=<PATH>`: The path for the log file.
    * `--foreground=true`: Mounts the system in foreground mode.
    * `--read-only=true`: Mount container in read-only mode.
    * `--default-working-dir`: The default working directory to store log files and other blobfuse2 related information.
    * `--disable-version-check=true`: Disable the blobfuse2 version check.
    * `--secure-config=true` : Config file is encrypted suing 'blobfuse2 secure` command.
    * `--passphrase=<STRING>` : Passphrase used to encrypt/decrypt config file.
    * `--wait-for-mount=<TIMEOUT IN SECONDS>` : Let parent process wait for given timeout before exit to ensure child has started. 
    * `--block-cache` : To enable block-cache instead of file-cache. This works only when mounted without any config file.
    * `--lazy-write` : To enable async close file handle call and schedule the upload in background.
    * `--filter=<STRING>`: Enable blob filters for read-only mount to restrict the view on what all blobs user can see or read.
    * `--preload`: Enable preload for read-only mount to start downloading all blobs from container when mount succeeds.

- Attribute cache options: 
Attribute cacge stores file metadata such as file size, timestamp, other file attributes returened during listing/stat operations. By caching metadata, BlobFuse avoids repeated ListBlob/GetProperties calls to Azure Storage. 
    * `--attr-cache-timeout=<TIMEOUT IN SECONDS>`: The timeout for the attribute cache entries.
    * `--no-symlinks=false`: By default symlinks will be supported and the performance overhead, that earlier existed, has been resolved.
    * `--attr-cache-max-size-mb=<SIZE IN MB>`: controls the maximum memory that BlobFuse's attribute cache can consume. 
      * When the limit is reached, BlobFuse evicts older metadata entries using a least-recently-used (LRU) eviction policy and a background sweeper that reclaims memory from TTL-expired entries when the cache is idle.
      * By default, the limit is auto-tuned to 1% of total system RAM, clamped to [64 MB, 1 GB] (~70 K–1.1 M file entries depending on machine size).                
      * Omitting max-size-mb or setting it to 0 both use the auto-tuned value. 
      * Increase the limit for workloads with large directory trees or many distinct file paths.

- Storage options
    * `--container-name=<CONTAINER NAME>`: The container to mount.
    * `--cancel-list-on-mount-seconds=<TIMEOUT IN SECONDS>`: Time for which list calls will be blocked after mount. ( prevent billing charges on mounting)
    * `--virtual-directory=true` : Support virtual directories without existence of a special marker blob for block blob account.
    * `--subdirectory=<path>` : Subdirectory to mount instead of entire container.
    * `--disable-compression:false` : Disable content encoding negotiation with server. If blobs have 'content-encoding' set to 'gzip' then turn on this flag.
    * `--use-adls=false` : Specify configured storage account is HNS enabled or not. This must be turned on when HNS enabled account is mounted.
    * `--cpk-enabled=true`: Allows mounting containers with cpk. Use config file or env variables to set cpk encryption key and cpk encryption key sha.

- File cache options
    * `--file-cache-timeout=<TIMEOUT IN SECONDS>`: Timeout for which file is cached on local system.
    * `--tmp-path=<PATH>`: The path to the file cache.
    * `--cache-size-mb=<SIZE IN MB>`: Amount of disk cache that can be used by blobfuse. Default - 80% of free disk space.
    * `--high-disk-threshold=<PERCENTAGE>`: If local cache usage exceeds this, start early eviction of files from cache.
    * `--low-disk-threshold=<PERCENTAGE>`: If local cache usage comes below this threshold then stop early eviction.
    * `--sync-to-flush=false` : Sync call will force upload a file to storage container if this is set to true, otherwise it just evicts file from local cache.

- Block-Cache options
    * `--block-cache-block-size=<SIZE IN MB>`: Size of a block to be downloaded as a unit.
    * `--block-cache-pool-size=<SIZE IN MB>`: Size of pool to be used for caching. This limits total memory used by block-cache. Default - 80% of free memory available.
    * `--block-cache-path=<PATH>`: Path where downloaded blocks will be persisted. Not providing this parameter will disable the disk caching.
    * `--block-cache-disk-size=<SIZE IN MB>`: Disk space to be used for caching. Default - 80% of free disk space.
    * `--block-cache-disk-timeout=<seconds>`: Timeout for which disk cache is valid.
    * `--block-cache-prefetch=<Number of blocks>`: Number of blocks to prefetch at max when sequential reads are in progress. Default - 2 times number of CPU cores.
    * `--block-cache-parallelism=<count>`: Number of parallel threads doing upload/download operation. Default - 3 times number of CPU cores.
    * `--block-cache-prefetch-on-open=true`: Start prefetching on open system call instead of waiting for first read. Enhances perf if file is read sequentially from offset 0.
    * `--block-cache-strong-consistency=true`: Enable strong data consistency checks in block-cache. This will increase load on your CPU and may introduce some latency. 
    This will need support of `xattr` on your system. Kindly install the feature manually before using this cli parameter.

- Fuse options
    * `--attr-timeout=<TIMEOUT IN SECONDS>`: Time the kernel can cache inode attributes.
    * `--entry-timeout=<TIMEOUT IN SECONDS>`: Time the kernel can cache directory listing.
    * `--negative-timeout=<TIMEOUT IN SECONDS>`: Time the kernel can cache non-existance of file or directory.
    * `--allow-other`: Allow other users to have access this mount point.
    * `--disable-writeback-cache=true`: Disallow libfuse to buffer write requests if you must strictly open files in O_WRONLY or O_APPEND mode.
    * `--ignore-open-flags=true`: Ignore the append and write only flag since O_APPEND and O_WRONLY is not supported with writeback caching.
    * `--kernel-list-cache-timeout=<TIMEOUT IN SECONDS>`: enables kernel caching of directory listings and sets the TTL (time-to-live) for those cached listings.  0 = disabled. Default - 120 sec. It is supported only with fuse3. When enabled:
      * The first ls / readdir operation fetches the directory contents from Azure Storage. The result is cached in the Linux kernel.
      * Subsequent directory listings within the TTL are served directly from kernel memory.
      * Faster ls operations, fewer azure storage list blob calls and lower transaction costs for listing-heavy workloads.
