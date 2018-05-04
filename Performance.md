Note that the following test results are for demonstration only and will change based on the environment, and will only keep improving as the Storage service releases further improvements (happens very frequently). Tests were run on 5/4/2018.

## A baseline on DS14_V2 VM
### Using ramdisk as tmp directory

**Upload 1GB file**
`cp my1gbfile /blobmountpoint`

Test result: 1,000 Mbps

**Download 1GB file**
`cp /blobmountpoint/my1gbfile2 my1gbfile2`

Test result: 3,045 Mbps

**Upload 8 x 1GB files**
`blobcp my8files/ /blobmountpoint`

Test result: 1,456 Mbps

**Download 8 x 1GB files**
`blobcp /blobmountpoint/my8files/ .`

Test result: 4,681 Mbps

**Download 100KB images x 45,000 in a single thread**
`cp -R /blobmountpoint/100KBfiles .`

Test result: 85 images per second

**Download 100KB images x 45,000 in multiple threads**
`blobcp /blobmountpoint/100KBfiles .`

Test result: 288 images per second

### Notes on environment
* All tests run within an Azure region VM->Storage
* Tests run with blobfuse 1.0.1-RC-Preview on Ubuntu 16.04
* For auth, sharedkey is used
* Page cache is cleared before each test along with tmp directory
* All tests done once, on a cold account. Warming the account will yield better results.