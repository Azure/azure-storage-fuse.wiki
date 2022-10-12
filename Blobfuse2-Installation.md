# Install from Apt/Yum Package Repositories
blobfuse2 is currently available in the Microsoft product repositories for Ubuntu, Debian, CentOS, RedHat, SUSE and Mariner distros. Packages are only available for x86 platforms. 

1. Configure the apt/yum repository for Microsoft products following [this](https://docs.microsoft.com/en-us/windows-server/administration/Linux-Package-Repository-for-Microsoft-Software) guideline.

2. Install blobfuse2
### Ubuntu 18.04/Debian 9/Debian 10
```
sudo apt-get install fuse blobfuse2
```
### Ubuntu 20.04/Ubuntu 22.04/Debian 11
```
sudo apt-get install fuse fuse3 blobfuse2
``` 
### CentOS / RedHat
```
sudo yum install fuse fuse3 blobfuse2
```
### SUSE
```
sudo zypper install fuse fuse3 blobfuse2
```
### Mariner
```
sudo tdnf install fuse fuse3 blobfuse2
```

Now you're all set to go! 

# Install from Source 
1. Clone the GitHub repository
```
git clone https://github.com/Azure/azure-storage-fuse/
git checkout main
```
If you do not have git, install git via `sudo apt-get install git`

2. 

