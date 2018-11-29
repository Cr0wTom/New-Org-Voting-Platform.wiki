To execute the network for testing purposes there is a process that must be followed. With **bold** letters, the exact commands to be executed are presented in the following instructions:

> If this is the first time of execution the prerequisites must be installed by executing **./prereqs-ubuntu.sh** in an ubuntu machine.
1. The folder of the repo has to be placed in the fabric-samples folder and the **voting.go** file has to be place in the folder _fabric-samples/chaincode/voting_.
2. To install all the required files of NodeJs we execute **npm install**
3. To start the network entities required for the platform, we execute **./startFabric.sh**
4. To create an admin identity for the network, we execute** node enrollAdmin.js**
5. To create a second entity that will create transactions in the network, we execute **node registerUser.js**
6. To start the NodeJS server that the Web platform needs in order to communicate with the fabric network, we execute **node app.js** and we leave it running in the background.
7. We now open the index.html with a browser and navigate through the different available options of the platform. The .js files described in the Platform characteristics section can be also used using the node command in order to perform transactions and platform specific tasks with a terminal window.
