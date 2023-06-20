## Sequence Diagram
As the Train Game needs to retrieve several pieces of data to let the user play the game, it is handy to get a visualised view of which interactions between objects need to be made and in which operations are handled within a specific order. That’s why we’ve designed several Sequence Diagrams to give a better overview of what happens when a user starts a game on the application.
### Storing the Auth Token
<a href="https://github.com/team-goofy/project-train-game/blob/main/docs/sequence_diagram_1.png">
<img align="left" src="https://github.com/team-goofy/project-train-game/blob/main/docs/sequence_diagram_1.png" alt="System architecture diagram" >
<a/>

In order to play the Train Game, the user needs to be logged in first. By submitting their login credentials into the Angular App, it will then try to log in to the user by checking the submitted login credentials in Firebase Authentication. 

If the credentials are correct, Firebase Authentication will then return an Auth Token to Angular which will also store it in the local storage. The Auth Token is necessary to call any of the available SpringBoot API routes while being correctly authenticated. 

After the Auth Token has been stored, the user is now logged in and a “Play”-button will be now visible on the homepage. 
<br>
<br>
<br>
### Calling a SpringBoot API-route
<a href="https://github.com/team-goofy/project-train-game/blob/main/docs/sequence_diagram_2.png">
<img align="right" src="https://github.com/team-goofy/project-train-game/blob/main/docs/sequence_diagram_2.png" alt="System architecture diagram" height="250">
<a/>

In SpringBoot, we’ve set up several API routes the Angular App can call to get a response in return. As a security measure, Angular can only call those API routes whenever the user is authorised (logged in) on the site. To check if the user’s authorised, Angular calls, with the Auth Token as Bearer, one of the SpringBoot’s API-routes and SpringBoot return that token back to Firebase Auth to introspect it.

If the Auth Token is valid according to Firebase Auth, it returns a true boolean to SpringBoot which then can do any operation the Angular has requested. Else, a false boolean gets returned, and SpringBoot prevents any operations Angular has requested and returns an unauthorised API response back.
<br>
<br>
<br>
### Requesting NS-API Data
<a href="https://github.com/team-goofy/project-train-game/blob/main/docs/sequence_diagram_3.png">
<img align="left" src="https://github.com/team-goofy/project-train-game/blob/main/docs/sequence_diagram_3.png" alt="System architecture diagram" >
<a/> Whenever the authorised user wants to play the Train Game, several data need to be retrieved in order to get an accurate and pleasant user experience. These data are all stored within the databases of NS and can be retrieved with their NS-API.

In this sub-chapter, we will go over a sequence where Angular wants to get the user’s nearest station based on their location. Angular will call SpringBoot’s nearest station API route with the stored Auth token and the user’s current location (latitude and longitude values) and Firebase Auth will handle the Auth Token validation operation (as explained in [Authentication Layer](https://github.com/team-goofy/project-train-game/wiki/System-Architecture/_edit#authentication-layer)).

If the token is valid, SpringBoot will then call NS-API’s nearest station API route with the lat/long values and the NS Auth Token that has been stored within SpringBoot itself. NS-API then returns the nearest station’s data back as API-response to SpringBoot, in which the necessary data will be filtered out and returned as API-Response to Angular.