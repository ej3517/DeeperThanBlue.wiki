# Code Guide

In this page, future developers can find a basic guide through our code. The goal is to help you find what you might be looking for and ways we might think it could be improved our implementation. 

To do this we will show which folders contain what part of the code and how they might be dependent on other scripts. 

## Main Repo Tree

 * Repo
   * Main Game

   * Multiplayer scripts

   * IBM Watson Api

   * Web App - Teacher Platform 
     * [IBM Cloud Foundry Files](#IBM-Cloud-Foundry-Files)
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

The reasoning to choose Cloudant was explained in the [homepage](https://github.com/ej3517/DeeperThanBlue/wiki). 

However, access to the database might be limited as the repo evolves. The only used Cloudant credential in the current repo has a Manager Access level, but it will be phased out as more secure measures to ensure users privacy are taken. 

If you wish to read data from the database, this will be allowed so far. To do it, just copy paste the following JSON key into a file in TeacherPlat folder called ```vcap-local.json```. This will give you reading rights from the database. Or you can create your own database from scratch and attach it to this project. 

```json
{
  "apikey": "l___d9Xyos-tvaiAGb3TFJ0F5E1VL3m7xJq0J3BSlkwv",
  "host": "5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix.cloudantnosqldb.appdomain.cloud",
  "iam_apikey_description": "Auto-generated for key e9c02af3-bc61-417d-83f6-95b349bc09a0",
  "iam_apikey_name": "ReaderForAll",
  "iam_role_crn": "crn:v1:bluemix:public:iam::::serviceRole:Reader",
  "iam_serviceid_crn": "crn:v1:bluemix:public:iam-identity::a/699a344dfe0b48689a9b287bbd4a14b6::serviceid:ServiceId-2e8fdaf4-2374-45b7-8977-c02bd6d91623",
  "password": "61ea763f4c23474b6328259df24ff74e6aa82ff15491aed83e9da9ab99a32585",
  "port": 443,
  "url": "https://5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix:61ea763f4c23474b6328259df24ff74e6aa82ff15491aed83e9da9ab99a32585@5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix.cloudantnosqldb.appdomain.cloud",
  "username": "5a395d49-fbe3-4d7d-a999-29a1463932f1-bluemix"
}
```
<img src="https://github.com/ej3517/DeeperThanBlue/blob/master/Images/Cloudant.png" width="1000">


