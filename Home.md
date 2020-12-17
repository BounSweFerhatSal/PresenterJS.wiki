# PresenterJS

This project is an Assignment for the SP.TP.DYNAMIC WEB Course. 

This is a **pure javascript** , html , css project which is a page navigator that **allow user to navigate through given html pages** stored on local within a structure.All code is dveleped by Ferhat SAL - Boğaziçi University , MS. Software Engineering. 2018719219.

## Overall Description : 

Project has only one HTML Page : index.html. All the scripts are referenced here. 

Application starts with  the below  code in the main.js  : 

```js 
let app = new App();
```

This line is creating an instance of the App class in APP.js , and the App class starts the logic in it's constructor.

The main logic can be explained as : 

### 1. Create the Course Object : 

The `Course` object first calls the `course` function which is given in the `courseStructure.js` in order to obtain the **name of the concepts** functions and their order. Then **it calls the corresponding concept function** for each concept to obtain the pages of the concepts. To call the concept function specified in the course functions returned object , I'm using `eval` after removing the '*' char from function name. For example for given function name as a string : '*conceptB' , I use `eval('concept' + '()')` statement. The real code implementation from the app is below : 

```js 
        //call concept function and gather pages:
        let conseptData = eval(fnc.substring(1) + "()");
```    

After gathering concept data , the Course object creates a new `Concept` object which is implemented in the `Concept.js`. The course can be though as a `double linked list` and the concept object can be thought as a `double linked list node`. Then course object add all pages to that `Concept` object calling `addpages`. The crucial thing here if there is another concept reference instead of a normal page in the pages data , I call the `addpages` function recursively in order to add the pages of the sub concept rather then concepts its self as page mistakenly.  

### 2. Create the TOC object 

The `TOC`object is implemented in  `Toc.js` is simply creates nested Unordered Lists UL html elements in the side bar of the app using the Course object created in the previous step. It **assigns the click events of each page to a call back function** , which is used in `App` object. All page elements have `data-concept` and `data-page` in order to specify which page of which concept it will show when it clicked.

### 3. Create the Navigation Stack 

The `Stack` class is  implemented in `Stack.js`. Logic follows with creating a stack in order to hold 'review levels'. When user passes to a new concept, app pushes that concept in to the stack and marks it as `currentConcept`. if the stack has only one concept , that means user is at root level , in other words it did not in a 'review' level. If there are more then once concepts in stack the top level element of stack is considered as the current level in our logic. The initialization of this stack in code is below : 

```js 
//create Navigation Stack :
    this.navStack = new Stack();

    //set current concept and push it stack
    this.currentConcept = this.courseObj.concepts[0];
    this.navStack.push(this.currentConcept);
```

### 4. Show the first page 

The last level of initializing the App object is simply showing the current concept's first page.

### 5. Handle Navigation Button Clicks 

next , prev 

### Handle TOC page clicks 


### Handling Back Button Click

 

 