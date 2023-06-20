For the front end, we’ve had the choice of three different frameworks to implement within the application: React, Vue.js and Angular. Ultimately, we’ve decided to go with the latter one to develop the front end of the application. Reasons for the pick were due to Angular being better suited for developing large-scalable applications, having full support for the parts of the front-end (ex. HTTP libraries, routing, auth), and being built in TypeScript making documentation and support much easier and richer. Another reason is that all of the 4 team members have already gained some experience with it, which makes the development of the application and implementation of the right components/functionalities it needs more convenient.

If we had to choose a possible alternative for the front-end, we would’ve gone for Vue.js as the application’s front-end framework as it has, compared to Angular, an easier learning curve (pure JavaScript), is more lightweight with its 33.5 kb size (minified & gzipped) compared to Angular’s 563 kb (minified & compressed) and thus faster in performance. But due to Vue.js having limited resources (ex. Plugins and tools), a higher risk of flexibility and a lack of sufficient experience over the whole team compared to Angular, we ultimately decided not to use it for our application.

<a href="https://github.com/team-goofy/project-train-game/blob/main/docs/architectural_choices_1.png">
<img align="right" src="https://github.com/team-goofy/project-train-game/blob/main/docs/architectural_choices_1.png" alt="Architectural Choice 1" >
<a/> 
For our Angular application, we have chosen to use a feature module architecture. A feature module helps us organize code relevant to a specific feature. This helps apply clear boundaries for features. With feature modules, we can keep code related to a specific functionality or feature separate from other codes.
<br>
<br>
One of the benefits of feature modules is that you can import other modules into the feature module, and those imported modules will only be applied to that specific feature module. Like for example, importing Angular Material component modules, will only be imported for that feature, instead of for all of the features in your application which might not use the imported component.

<a href="https://github.com/team-goofy/project-train-game/blob/main/docs/architectural_choices_2.png">
<img align="left" src="https://github.com/team-goofy/project-train-game/blob/main/docs/architectural_choices_2.png" alt="Architectural Choice 2" >
<a/> 
Another huge benefit that our feature module architecture offers is managing the size of the root module. In Angular, the root module is the starting point of the application, this module is loaded when the application is initially started. By default, Angular modules are eagerly loaded. This means that as soon as the application loads, so do all the NgModules, whether they are immediately necessary or not. Resulting in larger initial bundle size.
<br>
<br>
With our feature module architecture, we are able to lazy load modules within our application. Lazy loading helps keep initial bundle sizes smaller, by loading modules only when necessary, which in turn helps decrease load times The positive impact of our architecture implementation can be seen in the initial bundle sizes, with lazy loading our application has a 25% size decrease (6.40 MB v.s. 4.83 MB)
