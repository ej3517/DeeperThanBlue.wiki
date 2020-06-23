# Code Guide

In this page, future developers can find a basic guide through our code. The goal is to help you find what you might be looking for and ways we might think it could be improved our implementation. 

To do this we will show which folders contain what part of the code and how they might be dependent on other scripts. 

## Main Repo Tree

> * Repo
> > * Main Game

> > * Multiplayer scripts

> > * IBM Watson Api

> > * Web App - Teacher Platform 
> > > * IBM Cloud Foundry Files
> > > * Server
> > > * Configs 


## Web App 

### [IBM Cloud Foundry Files](#IBM Cloud Foundry Files)
The IBM Cloud Foundry files hold the required information for the application to be pushed to the IBM Cloud Server. Future developers can find a great tutorial by IBM Cloud [here](https://cloud.ibm.com/docs/cloud-foundry/getting-started.html). 

The current Manifest.yml in TeacherPlat folder will need to be replaced such that: 

'''.yml
---
applications:
 - name: AppName
   random-route: true
   memory: 256M
''' 
The maximum memory allowed for the Lite Cloud Foundry version is 256Mb - same size used in our application. 

