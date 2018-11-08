JSONServer can be used:
* As a [Docker image](https://github.com/Dyalog/JSONServer/tree/master/Docker)
* As a Dyalog APL [Workspace](https://github.com/Dyalog/JSONServer/tree/master/Distribution)
## Table of Contents
* [Run from Dyalog](#run-jsonserver-from-dyalog)  
* [Docker](#docker-deployment)

## QuickStart
The easiest way to get JSONServer is to [clone this repo](https://github.com/Dyalog/JSONServer.git)  

### Run JSONServer from Dyalog
Open Dyalog.  
On Linux, Mac (RIDE): ```)load /path/to/JSONServer/directory/Distribution/JSONServer```  
On Windows: ```Options → Configure → Workspace → Browse and select JSONServer directory → Add → OK```  
```)load``` and select JSONServer from the Distribution folder inside the JSONServer folder from GitHub

### Docker Deployment
DOCKER DOES NOT CURRENTLY WORK
[Install Docker](https://docs.docker.com/v17.12/install/)  
Change directory ```cd``` into the Docker folder  
On Linux:  
```docker build -t jsonserver .```
