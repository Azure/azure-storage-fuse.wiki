What is BlobFuse?
=================

**BlobFuse**is an open-source virtual file system driver that enables seamless integrationof Azure Blob Storage with Linux environments. It allows users to mount Azure storageaccount containers as a file system, making blob data accessible throughstandard Linux file operations. BlobFuse translates these operations into AzureBlob REST API calls, allowing your applications to leverage the scalability anddurability of Azure Blob Storage.

BlobFuse provides several caching mechanisms (file,metadata, attribute caching) to enhance performance and minimize networktraffic charges. Users can configure cache location, size, and retentionpolicies for optimal performance.

Note: BlobFuse refers to BlobFuse v2 as we are retiringBlobFuse v1 by September 2026.

Key Use cases:
--------------

**Modeltraining and checkpointing for AI and ML -** Azure BlobFuse boosts AI/MLworkflows by providing fast access to multi-petabyte datasets in Azure BlobStorage with caching. It allows compute nodes (VMs, containers, AKS pods) toefficiently load training data and save model checkpoints. Preloading data withBlobfuse2 ensures quick access before training starts, helping optimise GPUusage. BlobFuse have been validated with distributed ML frameworks like **PyTorchand Ray** for greater workflow portability.

**High-PerformanceComputing (HPC) -** Enables rapid, scalable access toAzure Blob Storage in HPC settings, supporting efficient data processing acrossdomains such as:

* Autonomous driving workloads (ADAS)using **Azure Kubernetes services** (**AKS)**, leveraging BlobFuse forlarge-scale simulation and model training data.

* Hydrofoil simulations, where BlobFusemanages computational files and results for streamlined engineering analysis.

* Genomics sequencing, benefiting fromBlobFuse’s ability to handle large datasets and accelerate data sharing.

* Gaming simulations, relying on quickdata access with BlobFuse to boost parallel processing and scale complexscenarios.

**Cloud-Native Workload Integration -** BlobFuse is usedas a persistent storage layer for containers and stateful workloads inKubernetes using the CSI driver. It allows applications to share large files,model weights, or logs using Azure Blob Storage’s scalable capacity, and iswell suited for ReadWriteMany or ReadOnlyMany access modes in shared clusterscenarios.

**Big Data Analytics/AI training datapre-processing -** Enhancesanalytics workload by integrating with tools like Hadoop and Spark forefficient data storage and retrieval. BlobFuse is also useful forpre-processing data on blobs for AI data cleaning, validating andpre-processing.

**Databackup and Archiving -** BlobFuse streamlines the backup andarchiving of large datasets by allowing direct storage in Azure Blob Storage.It supports major backup tasks, such as RMAN database and enterprise systembackups, and provides secure, scalable storage for surveillance video, reducingmanual data management.