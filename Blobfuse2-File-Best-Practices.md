## Config File Best Practices
- If `type` is **not provided** in the `azstorage` section of the config file:  
  - **Blobfuse** will auto-detect the account type and set the respective endpoint.  
  - For **private endpoints**, exposing the DFS endpoint is required, otherwise the mount will fail.  
- If `type` **is provided** in the `azstorage` section of the config file:  
  - **HNS account** should **not** be mounted with `type: block` (used to specify FNS) in the `azstorage` section.  
    - This will result in failure of certain directory operations.  
  - **FNS account** should **not** be mounted with `type: adls` (used to specify HNS) in the `azstorage` section.  
    - This will cause mount failures.
- To disable all forms of caching at kernel as well as at Blobfuse level, set `-o direct_io` CLI parameter.
  - This option forces every operation to call the storage service directly, ensuring you always have the most up-to-date data.
  - This configuration will lead to increased storage costs, as it generates more transactions.
- To disable only kernel cache but keep Blobfuse cache (data and metadata), set `disable-kernel-cache: true` in common configurations.
  - Both `direct-io: true` and `disable-kernel-cache: true` should not be use together.
  - To control metadata caching at blobfuse set `attr-cache-timeout`.
  - To control data caching at blobfuse set `file-cache-timeout`.
  - For e.g. if your workflow requires file contents to be refreshed within 3 seconds of update, then set both above timeouts to 3.
  - Setting them to 0 may give your instant refresh of contents but at cost of higher REST calls to storage.

For details on the correct format, please refer to this [config file](https://github.com/Azure/azure-storage-fuse/blob/ba815585e3ce3b2d08f0009de26c212e655af50c/setup/advancedConfig.yaml#L37).