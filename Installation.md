JSONServer can be used:
* As a [Docker image](https://github.com/Dyalog/JSONServer/tree/master/Docker)
* As a Dyalog APL [Workspace](https://github.com/Dyalog/JSONServer/tree/master/Distribution)

## QuickStart
The easiest way to get JSONServer is to [clone this repo](https://github.com/Dyalog/JSONServer.git)  

### Run JSONServer from Dyalog
Open Dyalog.  
##### On Linux, Mac (RIDE):  
```]load Source/JSONServer```  
##### On Windows:  
```APL Options → Configure → SALT → Browser → Choose JSONServer folder → OK → Add → OK```
```APL ]load Source/JSONServer```

### Docker Deployment
DOCKER DOES NOT CURRENTLY WORK  
[Install Docker](https://docs.docker.com/v17.12/install/)  
Change directory ```cd``` into the Docker folder  
On Linux:  
```docker build -t jsonserver .```
