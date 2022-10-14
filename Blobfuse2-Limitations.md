## Following file-system operations are not supported in blobfuse2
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

## Following file-system workflows are not supported in blobfuse2
- Creation of pipes, FIFO queues, Device files
- XAttrs for file or directory
- Hardlinks for file or directory
- Last access time and Last change time for any file or directory


## Following file-system operations have altered behavior in blobfuse2
- fsync() force deletes file from local cache and invalidates attribute cache. This forces blobfuse2 to refresh the file metadata and contents on next open call to that file.
- fsyncdir() invalidates metadata of that directory recursively. This forces blobfuse2 to refresh metadata of any child of that directory on next metadata query by kernel.