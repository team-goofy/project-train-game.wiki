## Diagram
<a href="https://github.com/team-goofy/project-train-game/blob/main/docs/system_architecture.uxf">
<img src="https://github.com/team-goofy/project-train-game/blob/main/docs/system_architecture_diagram.png" alt="System architecture diagram" width="100%">
<a/>


We have chosen a four-tier architecture because this suited our implementation and use case very well. Initially, we planned to use a three-tier architecture, but this was not possible with the application that we are building, this will be explained in the [Authentication Layer](https://github.com/team-goofy/project-train-game/wiki/System-Architecture#authentication-layer). Because we are using Angular in the client side, Spring Boot in the server side, Firestore and Cloud Storage services as the database/storage, and the Google/Firebase Authentication service as the Authentication manager, because of this clear separation, we can split our application into the following layers: 

## Presentation Layer
The presentation layer for this project makes use of the Angular framework. Firstly, the presentation layer is responsible for Authenticating the user by interacting with the Token Service API through HTTP requests. Secondly, the presentation layer is responsible for handling user interactions, and calling the application layer through HTTP requests in order to perform the appropriate business logic.

## Application Layer
The application layer for this project consists of the Spring Boot framework, as well as an SMTP server. Firstly, the application layer is responsible for handling HTTP requests sent by the presentation layer. Secondly, the application layer is responsible for verifying the user request identity by authorising the user through OAuth 2.0 by interacting with the Identity Toolkit API. Finally, the application layer is also responsible for retrieving information from an external REST API (NS API) through HTTP requests, as well as using Firebase SDKs to communicate to the Firestore and Storage APIs.  

## Data Layer
The data layer for this project consists of an external REST API (NS API), as well as a Firebase instance that features Cloud Firestore NoSQL DB and Cloud Storage. Firstly, the data layer is responsible for handling HTTP requests sent by the application layer to the external REST API (NS API). Secondly, the data layer is responsible for handling incoming requests made through the Firebase SDKs and performing the appropriate actions on the Firestore and Storage APIs.

## Authentication Layer
The authentication layer for this project consists of a Firebase application, which has a Token Service and Identity Toolkit API. Firstly, the authentication layer is responsible for exchanging and/or refreshing tokens in order to grant access to the application by using the Token Service API. Secondly, the authentication layer is responsible for verifying a user's identity by using the Identity Toolkit API.

Initially, we were not planning on using a separate authentication layer, we had to create this layer because Firebase does not offer server-side authentication, hence user authentication can only be done from the client side.