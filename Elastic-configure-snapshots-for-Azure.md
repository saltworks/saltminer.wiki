# How to add Azure Blob storage as a repository for Snapshot and restore.

Prerequisites
Create a Azure blob storage container
Azure blob storage account name
Azure blob storage default key
Instructions/Answer
Here's a step-by-step guide on how to add an Azure blob snapshot repository in Elasticsearch:

[Step 1]

ESS Deployments
Add your Azure storage account name and key to the Elasticsearch keystore using ESS Admin Console:
![image](https://github.com/user-attachments/assets/b8d3b1b2-45a2-444f-97b2-8187208a031a)

For ECE and ECK Deployments:
Add your Azure storage account name and key to the Elasticsearch keystore using the following commands:


`bin/elasticsearch-keystore add azure.client.default.account`

`bin/elasticsearch-keystore add azure.client.default.key`

Verify account name and key using following commands:

`bin/elasticsearch-keystore show azure.client.default.account`

`bin/elasticsearch-keystore show azure.client.default.key`

[Step 2]

Login to Kibana and navigate to Stack Management => Snapshot and Restore => Snapshots => Repositories => Register Repository
Give a Repository Name and Select "Azure", click Next

![image](https://github.com/user-attachments/assets/55736b14-7812-4a8a-8ee4-8f3c50a75eb7)


Enter repository settings:
Client / Container / Basepath - All values entered below are default values. Leaving the fields empty will have same result.
All other settings can be left to default or updated as required.
Only a cluster with write access can create snapshots in the repository. All other clusters connected to the repository should have the readonly parameter set to true.
AddRepSet1.png

[Step 3]
Verify Repository and confirm connection status:

![image](https://github.com/user-attachments/assets/5d09c659-7be9-4642-b027-0fb10de922fd)

References
[Setup Azure repository](https://www.elastic.co/guide/en/elasticsearch/reference/current/repository-azure.html)