## List of known issues outside the scope of blobfuse
### SAS Authentication

**SAS Token from Azure portal does not work for ADLS rename and chmod commands**
Workaround: `Use the az cli command specified in the file tools/generateSasForBlobfuse to get a valid sas token`

**The list of known bugs are here:**
https://github.com/Azure/azure-storage-fuse/issues?q=is%3Aopen+is%3Aissue+label%3Abug