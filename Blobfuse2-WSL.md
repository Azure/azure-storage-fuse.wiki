# Windows Subsystem for Linux 2.0 (WSL)

## What is Windows Subsystem for Linux
The new WSL 2.0 is an exciting new feature from Windows. If you have Windows version higher that 2004 you most likely have WSL 2.0. It allows you to run a Linux instance inside your Windows. You will have access to all Linux features inside a "command prompt".

## Support Statement
Even though we love this addition, the blob fuse team has not been able to take this through its paces. We _**do not**_ support WSL 2.0 in production workloads. But we encourage the community to play with it and give us feedback. We will opportunistically make improvements to blobfuse to make WSL2.0 work better.

## Installing WSL 2.0 on Windows 
Steps to install: [Link](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

Please make sure you go through all the steps as any errors in setup may block blobfuse. 

## Installing and running BlobFuse
* [Installation](https://github.com/Azure/azure-storage-fuse/wiki/Blobfuse2-Installation)
* [Mounting with blobfuse](https://github.com/Azure/azure-storage-fuse/blob/main/README.md#usage)

## Things to note about WSL 2.0
* You can access data on your windows from WSL by navigating to /mnt/c/ 
* From windows if you want to access the mount its available like a network share as \\\\wsl$\\<wsl_os_name>
* Alternatively you can just run from your WSL prompt the following command
* By default syslog does not work in WSL. User has to manually start rsyslog service using "sudo service rsyslog start"
* Copy the logrotate and syslog files as mentioned in README and then start rsyslog service to filter blobfuse logs in /var/log/blobfuse.log
```
$ explorer.exe .
