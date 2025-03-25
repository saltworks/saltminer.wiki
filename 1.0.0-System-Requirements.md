# Overview

SaltMiner consists of two main components:
* SaltMiner which is run from a Docker container running on Linux
* Elastic Search which can be provide via a cloud provider or run locally.  Elastic Search consists of three main components.
  * Elastic - The core data store for SaltMiner
  * Kibana - Provides many of the GUI elements for SaltMiner and can be greatly customized to meet our users needs.
  * Fleet - Used to monitor SaltMiner and can be used to monitor many other services in an AppSec environment.

## SaltMiner
SaltMiner runs as a Docker container on most Linux systems.  The following specification will be sufficient for an average SaltMiner implementation but can be increased for larger environments with greater data processing needs.
* 2 modern CPU cores
* 16 GB RAM
* 250 GB free disk space

SaltMiner can be run on a Virtual Machine or on a physical server.

## Elastic Search

### License

SaltMiner Community can use either the SaaS based Elastic Standard license or the on-premise Elastic Basic license.

SaltMiner Enterprise can use Elastic running under any license.  At the time of this document most Enterprise features of SaltMiner will require either the Platinum or Enterprise versions of Elastic Search so these version are suggested for SaltMiner Enterprise.

### Elastic Search Options
SaltMiner can run with any configuration of Elastic Search however the following should be considered when setting up Elastic.
* Nodes: Elastic Search can spread it's processing load across multiple nodes which both improves performance and disaster recovery(DR).  For a small non-critical instance of SaltMiner can work with a single node instance of Elastic Search however this does not give full redundancy for the data storage.  While this risk may be offset with daily backups it is generally suggested to have three nodes in a production environment.
* Zones: Elastic Search can run in multiple zones giving greater DR as data will be replicated across multiple physical data centers.  Where DDR is important a multi-zone configuration is suggested.
* Memory: Memory allocation can be monitored and adjusted over time to meet our customers needs so we suggest starting with 4GB of RAM for small implementations and 8GB in larger environments and adjust this as the Fleet monitoring show what the normal and peak usages of memory are.