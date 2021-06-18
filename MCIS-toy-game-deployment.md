https://github.com/cloud-barista/cb-tumblebug/pull/609

Add script for deploying web game server

- Game server (MIT): https://github.com/Jerenaux/westward

How to use (1: Create MCIS, 2: Deploy Game)

- ./create-all.sh all 1 game6 ../testSetCombination.env 
- ./deploy-game-js.sh all 1 game6 ../testSetCombination.env 

How to access the Game server (access with your web browser)

- http://{{VM-Public-IP}}:8081


![Hnet-image (1)](https://user-images.githubusercontent.com/5966944/121786688-95c75d80-cbfc-11eb-8f57-995e774f844c.gif)


Note
- Tested with aws, gcp, alibaba, azure