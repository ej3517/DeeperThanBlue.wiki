# Website and Backend decision making 

The website for this application served the important purpose of providing a platform for the teachers to submit new material which will be accessed by the students in the game and offer feedback on their performance and participation. 
The most pressing decisions focused on:

1.	The hosting of the server and which platform would suit it better. 
2.	The front-end development and CSS framework 
3.	The database to use and its advantages on the mission intended
4. 	The backend programming language 

## Hosting 

The hosting of the website was decided to be done with IBM Cloud Foundry. The main reasoning is that high growth applications will require dynamic servers which can allocate more cpu power as the application grows in popularity. 
In addition to this, IBM Cloud Foundry is built to work with Node.Js, an asynchronous event driven runtime which is widely used to build scalable network applications. 

Lastly, the IBM Cloud platform offers a great number of resources such as data analytics and databases which integrate easily with IBM Cloud Foundry and make the hosting of a fully application much easier. 

## Tailwind CSS vs Bootstrap 

Another decision considered the front-end framework to use for the website. The natural solution seemed to be Bootstrap as it has been the most popular and widely used framework in the previous years. 

However, Tailwind CSS is a much lighter framework which its modular CSS attributes can be more easily added to the html script. This meant that time could be saved on the front end and more features could be added to the functionality of the website. 

## Database
The database was a big decision to make. In our application, the complexity of data is fairly simple and our priorities were:
1.	Easy migration properties; 
2.	Easy CRUD methods which facilitate the integration into the Unity game. 
3.	Ability to change data structure efficiently and without a large implementation cost. 
4.	Availability of libraries in JavaScript to interface the DB with Node.Js. 

This meant that a SQL database was not required as the structure of data is fairly simple - mainly creating different documents for -> Teachers, students, questions, modules. And we opted to use a document oriented database. 
Document oriented databases are not only simpler than traditional SQL, but they also commonly store JSON files which are widely used in a lot of different languages. This meant whichever data we stored could be changed as the application grows and functionalities are not defined yet. 

This decision proved right and useful when a different method for score counting was implemented later on the project which was greatly facilitated by the database architecture used. 
The main database which at first seemed to follow our requirements was MongoDB. A widely popular NoSQL document oriented database. In addition to the architecture, MongoDB has a lot of support online and can be incorporated as an IBM Cloud resource. 

Nevertheless, our team decided to choose Cloudant. Cloudant has a similar NoSQL document oriented architecture as MongoDB. In addition to this, it was built with the open-source Apache CouchDB. This means that it is a particularly reliable database which uses replication throughout different database centres to ensure data will not be lost or corrupted. 

Another great feature of Cloudant is its REST HTTP API. This means Cloudant can be used as a serverless database, processing data CRUD requests directly at the database location. This facilitated the game development as new highscores and queries from the player would not require any server request. One can visualise the application structure in the image below. 

<img src="https://github.com/ej3517/DeeperThanBlue/tree/master/Images/appstruct.png" width="500">

## Backend programming language - Node.js 

Another decision taken was the language and asynchronous event driven runtime chosen to program the server. 

The final decision was to program the server on JavaScript with the Node.js runtime. JavaScript is a very powerful language with a large online community and fast execution. In addition to this, Cloudant, the database chosen for our application, has a JavaScript library which meant it was easier to integrate in our server. 

Lastly, JavaScript was also used in the front-end where we used EJS - embedded JavaScript - to add functionality and dynamic to the HTML front-end. Programming both the front-end and back-end in the same programming language was essential to speed up the development stage of our application. 

 
