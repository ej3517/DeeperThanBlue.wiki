# Code Guide

In this page, future developers can find a basic guide through our code. The goal is to help you find what you might be looking for and ways we might think it could be improved our implementation. 

To do this we will show which folders contain what part of the code and how they might be dependent on other scripts. 

## Main Repo Tree

 * Repo
   * Main Game

   * Multiplayer scripts

   * IBM Watson Api

   * Web App - Teacher Platform 
     * [IBM Cloud Foundry Files](#IBM Cloud Foundry Files)
     * Server
     * Configs 


## Web App 

### IBM Cloud Foundry Files
The IBM Cloud Foundry files hold the required information for the application to be pushed to the IBM Cloud Server. Future developers can find a great tutorial by IBM Cloud [here](https://cloud.ibm.com/docs/cloud-foundry/getting-started.html). 

The current Manifest.yml in TeacherPlat folder will need to be replaced such that: 

```yaml
---
applications:
 - name: AppName
   random-route: true
   memory: 256M
```
The maximum memory allowed for the Lite Cloud Foundry version is 256Mb - same size used in our application. 

### Setting up the Node.js Application

Our Web App was built with a Node.js server run with Cloud Foundry. When setting up a new server, several procedures need to be done such as - installing dependencies, building libraries such as the Tailwind CSS, etc... The original project was forked from an [IBM Tutorial](https://github.com/IBM-Cloud/get-started-node) and we highly recommend to fork their repo if you look to develop a similar app from scratch. 

Otherwise, when cloning our repo, you should make sure you have the ```npm``` command line installed and use the following commands:

1. ```npm install``` - it will install all the dependencies required to operate the server locally. 
2. ```npm build:css``` - it will build the Tailwind CSS library locally
3. To run the server on local host you will just need to run ```npm start```

If you followed the previous [tutorial](https://cloud.ibm.com/docs/cloud-foundry/getting-started.html) correctly and you don't aim to test your server with localhost, you can just push the application to the cloud server from IBM. 


### Cloudant setup 

<img src="https://github.com/ej3517/DeeperThanBlue/blob/master/Images/Cloudant.png" width="1000">


