## Following are unsupported in blobfuse:
* multiple nodes writing to a single blob
If you have applications that try to write to the same file simultaneously, mounted on different nodes, the last writer will win. Your previous writes will be lost. 

* chmod, chown
Blob storage does not support permissions and ACLs per object. Because of this, blobfuse does not support chown and chmod.

When mounted with default options, all files will get 770 permissions, and only be accessible by the user mounting with blobfuse.

If you desire to allow anyone on your machine to access the blobfuse mount, mount it with option _-o allow_other_

* truncate to non-zero
Truncating to zero is supported, however truncating to anything other than zero is unsupported. This is a very rarely used functionality (specifically truncating to non-zero), hence not prioritized in the backlog.

* readdir not reporting correct hardlinks
For performance reasons, blobfuse does not correctly report the hardlinks inside a directory. Hard links for empty directories are returned as 2. Hard links for non-empty directories are always returned 3 regardless of the actual hard links.