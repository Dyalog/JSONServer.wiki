JSONServer can be used:
* As a Dyalog APL [Workspace](https://github.com/Dyalog/JSONServer/tree/master/Distribution)
* In a [Docker container](https://github.com/Dyalog/JSONServer/tree/master/Docker)

## QuickStart
* You can download [JSONServer.dws](https://github.com/Dyalog/JSONServer/blob/master/Distribution/JSONServer.dws)
* You can also just [clone this repo](https://github.com/Dyalog/JSONServer.git) 
* Instructions for the Docker container are [here](https://github.com/Dyalog/JSONServer/tree/master/Docker)

### Run JSONServer from Dyalog from any platform
Replace [JSONServer] with the name of the folder where you've cloned/downloaded JSONServer
1. Start Dyalog APL.  
2. Load JSONServer
  * If you downloaded just the JSONServer.dws workspace \
```)load [JSONServer]/JSONServer```
  * If you cloned or downloaded the JSONServer repository \
```]load [JSONServer]/Source/JSONServer```  
3. Start JSONServer \
```JSONServer.Run Port CodeLocation``` \
where: \
Port is the port number that you want run on \
CodeLocation is the folder containing your JSONServer application code

For example, to run the Sample application, (you need to have cloned or downloaded the entire JSONServer repository and not just the workspace) \
```JSONServer.Run 8080 '[JSONServer]/Sample/'```