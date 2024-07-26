## List of known issues associated with different versions of Blobfuse2

### 2.3.0
1. Avoid using versions 2.2.0, 2.2.1, or 2.3.0 for conducting random writes in Block-cache mode due to the possibility of writing incorrect data to blobs. For precautionary measures, opt for [file-cache mode](https://github.com/Azure/azure-storage-fuse/blob/c1f2909aa3747bb4955b2555a36b6d9b5c741648/sampleFileCacheConfig.yaml) until the issue has been addressed. 
2. When carrying out random write operations, any introduced gaps in the data won't be maintained after being stored to blobs, leading to incorrect data. For instance, using a block-cache mode with a block size of 4MB and performing 2MB writes at the offsets of 0MB and 8MB would result in a file size of 4MB rather than the expected 10MB. If this problem occurs, switch to [file-cache mode](https://github.com/Azure/azure-storage-fuse/blob/c1f2909aa3747bb4955b2555a36b6d9b5c741648/sampleFileCacheConfig.yaml).
2. When reading files, if the final block of a file contains incomplete data, you might encounter inaccurate information at the file's conclusion. This may manifest as nonsensical data, but it will not compromise the fidelity of the data present in blobs. If this problem occurs, switch to [file-cache mode](https://github.com/Azure/azure-storage-fuse/blob/c1f2909aa3747bb4955b2555a36b6d9b5c741648/sampleFileCacheConfig.yaml).

### 2.3.0~preview.1
Refer [2.3.0](#230) list.

### 2.2.1
Refer [2.3.0](#230) list.

### 2.2.0
Refer [2.3.0](#230) list.
