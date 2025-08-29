## Following file-system operations are not supported in Blobfuse2
- mknod
- link (hard link api)
- setxattr
- getxattr
- listxattr
- removexattr
- access
- lock
- bmap
- ioctl
- poll
- write_buf
- read_buf
- flock
- fallocate
- copyfilerange
- lseek

## Following file-system workflows are not supported in Blobfuse2
- Creation of pipes, FIFO queues, Device files
- XAttrs for file or directory
- Hardlinks for file or directory
- Last access time and Last change time for any file or directory


## Following file-system operations have altered behavior in Blobfuse2
- fsync() force deletes file from local cache and invalidates attribute cache. This forces blobfuse2 to refresh the file metadata and contents on next open call to that file.
- fsyncdir() invalidates metadata of that directory recursively. This forces blobfuse2 to refresh metadata of any child of that directory on next metadata query by kernel.

## Unsupported scenarios
- Blobfuse2 does not support overlapping mount paths. While running multiple instances of Blobfuse2 make sure each instance has a unique and non-overlapping mount point.
- Blobfuse2 does not support co-existence with NFS on same mount path. Behavior in this case is undefined.
- For non-HNS accounts (flat name space), Blobfuse2 expects special directory marker files to identify any directory. If such files do not exist on storage and '--virtual-directory=true' cli flag is not provided, Blobfuse2 will fail to identify directories.
- On non-HNS accounts chmod operations are not permitted and Blobfuse2 will return back success in such cases. 

## Breaking changes
- *direct_io*:  In V1 kernel caching was not supported and hence contents were always returned back based on blobfuse level caching. With V2, to improve performance of repetitive reads from a file we started utilizing kernel cache. Kernel page cache can only be turned on or off but cannot be controlled by timeout-based expiry. This creates an issue in environment where you wish to sync the latest file from container to your local mount. As long as kernel cache is valid, kernel will not ask for new contents from underlying filesystem (blobfuse in our case). 
To disable the kernel data cache *direct_io* is the option most customer use. Other than data cache, kernel also maintains a metadata cache. This metadata cache is driven by timeouts configured using *attribute_timeout, entry_timeout and negative_timeout*. If user wants immediate refresh of contents, then they need to set all these timeouts to 0 as well along with using *direct_io*. With these configuration parameters kernel level caching will be disabled and on top of this user also have to disable blobfuse level caching (file_cache and attr_cache) with timeouts for them set to 0. 
This means to disable all caching; user needs to configure roughly 7 parameters. To simplify this, as part of *auto config* feature in version 2.4.0 we started disabling everything when user gives *direct_io* option. This was to simplify the customer experience, which earlier was generating some issues and complains about the config being too complicated. 
However, with this change as both kernel and blobfuse caching is disabled, blobfuse started making more calls to storage. This had a cost impact on the customer where higher number of calls were not only degrading performance but were increasing the bill as well. To fix this with correct measures with version 2.5.0 we have introduced a new cli parameter called *disable-kernel-cache* which only disables kernel level data and metadata caching and then you can control blobfuse level caching with file-cache timeout and attr-cache timeout values. This allows you to refresh the contents as per your application needs. For e.g. if application is fine if it gets refreshed contents in 5 seconds then set the file and attribute cache timeouts to 5 seconds and use this new cli flag. With this your application will get refreshed contents in 5 seconds and cost will also be under control.