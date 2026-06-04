## List of known issues associated with different versions of Blobfuse2

### 2.5.1
1. `--hard-limit` regression: the file_cache hard-limit flag was defaulted to true, enforcing strict cache-size limits out-of-the-box. As a result, open on files exceeding the cache size failed with ENOSPC (I/O errors). This was a default-configuration regression isolated to one component and was fixed by reverting the default back to false. Upgrade to [`v2.5.3`](https://github.com/Azure/azure-storage-fuse/releases/tag/blobfuse2-2.5.3) (or later) — all these issues are fixed and the default config is safe.

2. File cache download failure: if a blob download failed during a `OpenFile` call in the file cache (e.g., due to a transient network/storage error), it resulted in transport endpoint not connected error leaving the mountpoint stale. This was a narrow edge case isolated to the file-cache component, triggered only when a download failed. Upgrade to [`v2.5.3`](https://github.com/Azure/azure-storage-fuse/releases/tag/blobfuse2-2.5.3) (or later) for the fix.

### 2.5.2
Refer [2.5.1](#251) list.


### 2.3.0
If you are using versions 2.2.0, 2.2.1 and 2.3.0, refrain from using Block-cache mode and switch to [file-cache](https://github.com/Azure/azure-storage-fuse/blob/c1f2909aa3747bb4955b2555a36b6d9b5c741648/sampleFileCacheConfig.yaml) mode till below issues are fixed. 

Scenarios with potential issues
1. Conducting random writes in Block-cache mode could result in writing incorrect data to blobs.  
2. When reading files, if the final block of a file contains incomplete data, you might encounter inaccurate information at the file's conclusion. This may manifest as nonsensical data, but it will not compromise the fidelity of the data present in blobs.

### 2.3.0~preview.1
Refer [2.3.0](#230) list.

### 2.2.1
Refer [2.3.0](#230) list.

### 2.2.0
Refer [2.3.0](#230) list.
