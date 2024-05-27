## Deploy FPS Game Xonotic server to MC-Infra

What is Xonotic.
https://xonotic.org/


### How to use with a script (example)
```bash
./create-all.sh -n shson2 -f ../testSet01.env
./deploy-fps-game.sh -n shson2 -f ../testSet01.env
```
```
shson@dev:~/go/src/github.com/cloud-barista/cb-tumblebug/src/testclient/scripts/sequentialFullTest$ ./deploy-fps-game.sh -n shson2 -f ../testSet01.env 
####################################################################
## Deploy-Xonotic-FPS-Game-to-mcis 
####################################################################

MASTERIP: 13.213.58.171

Installing Xonotic to MCIS...

...

[DATE: 22/12/2021 03:50:48] [ElapsedTime: 100s (1m:40s)] [Command: ./deploy-fps-game.sh all 1 shson2 ../testSet01.env]

[MCIS Xonotic: complete] Access to
 13.213.58.171:26000

```

### How to use with CB-MapUI (example)

![image](https://user-images.githubusercontent.com/5966944/162889388-e48fcbcf-489a-430f-9e7a-2a9c71da9aba.png)

### How to play game (client)

To access the game server,
- download Xonotic game client : https://dl.unvanquished.net/share/xonotic/release/xonotic-0.8.6.zip
- execute xonotic.exe
- select Multiplayer Game
- input Address for the dedicated server with port number (ex: 13.213.58.171:26000)
![image](https://user-images.githubusercontent.com/5966944/146984188-c46f822c-4613-4e6c-9b01-21dd78692f9d.png)


- enjoy the game with your friends !!
![image](https://user-images.githubusercontent.com/5966944/146983925-fa78bef6-fa5a-4ce2-b580-ffb75e26275b.png)


## Support Xonotic server configuration

-  Params can be configured: serverName, serverPort, numBot

Example.
```
wget https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/scripts/usecases/xonotic/startServer.sh; 
chmod +x ~/startServer.sh; 
sudo ~/startServer.sh cloud-barista-VM01 30000
```


