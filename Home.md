# PresenterJS

This project is an Assignment for the SP.TP.DYNAMIC WEB Course. 

This is a **pure javascript** , html , css project which is a page navigator that **allow user to navigate through given html pages** stored on local within a structure.All code is dveleped by Ferhat SAL - Boğaziçi University , MS. Software Engineering. 2018719219.

## Overall Description : 

Project has only one HTML Page : index.html. All the scripts are referenced here. 

Application starts with  the below  code in the main.js  : 

```js 
let app = new App();
```

- The structure given is in **courseStructure.js** file. 
- The files have to be in the pathes given in the structure. 
- The code is based on OOP
- **No third paty js, css included**
- Navigation is based on a **Stack data structure** , which is developed from scratch.


## Classes : 

- `App` :  the main logic 
- `Helper` provides some common functionalities for reuse , in order to make code more readable.
- `IFrameHelper` creates the Iframe and handles page loading.
- `Stack` : The pure js stack implemention.
- `Course` Creates and Provides the Concepts
- `Concept` Represents a concept as a double linked list Node 
- `TOC` :  Table Of Concept class , creates TOC UI and handles the events.
- `Test` :  Apply Test without a test framework. 

