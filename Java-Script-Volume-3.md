## Objects
An `object` is a collection of `properties`, which are described in the form of `key / value` pairs. We can use objects to model "things" using code.


Start by using a variable as we know varables can be used to store information
```js
var myFirstObject = {
                
                  //add necessary properties
                  exampleKey: exampleValue
};
                
```

So what if we want to describe our coffee, what if we want to *use them all together somewhere else in the code*. Could use an `array` (see below) but doesnt make sense, what if we want to pick out something that we like about our coffee. 

We have to reference an arrays position so not great. Also there;'s no way of identifying they belong together in an array.

```js
var coffeeFlavour = "espresso";
var coffeeTemperature = "piping hot";
var coffeeOunces = 100;
var coffeeMilk = true;
```

**How we model these is by creating `objects`**

Some pointers about objects:
* You start by storing an object in a variable
* To show something all goes together we create a code block {} same as an object
* We add every description of our object in whats called a property ie code block
* Note, assignment operators store something, an object is just describing so you use a **:** to describe
* to reference anything inside of the code block, you can use a dot reference
```js 
var myCoffee = {
    flavor: "espresso",
    temperature: "piping hot",
    ounces: 100,
    milk: true  //don't add a comma at the end
};

alert(myCoffee.ounces); //will show 100
```

## Method 

When an object has a property with a function as the value, it is referred to as a `method` of that object.

We've been using methods all along! For example, when we use `console.log()`, log is a method of the `console` object. When we use `Math.random()`, random() is a method of the `Math` object. While it is technically correct to say random and log are functions, when a function is associated only with a specific object using the term method is more specific since it implies association with an object, and not a global function.

```js
var myCoffee = {
  flavor: "espresso",
  temperature: "piping hot",
  ounces: 100,
  milk: true,
  
  reheat: function() {     // empy parenthesis becuase we're not excepting any arguments/parameters
    if(myCoffee.temperature === "cold"){
      myCoffee.temperature = "piping hot";
      alert("Your coffee has been reheated!");
    }
  }
    
}; 

myCoffee.temperature = "cold";

myCoffee.reheat();
```

*Primitive values* are the most basic unit like a `string` a `number` or a `bollean`
In a method you use a `function` instead of primitive value

note: use a single `=` if we want to assign a new value to something

.log is an engrained Method of the console object.
There are already objects and methods that have been built in the language so there's thing that we can use and we dont have to write it ourself. 

`Console` is an object
`Math` is an object
`.log` is a method
`.random` is a method 

You have to specify the object first.

**There's another way of accessing a property of an object** instead of a `.` notation
```js
myCoffee.temperature = "cold"; //instead , see below
myCoffee["temperature"] = "lukewarm"; //now code wont run as we've also put it as lukewarm (for above where the alert is)
```

An object is similar to an `array`. 
* They are seperated by a comma
* Object is a list of key value pairs
* So we can access a property of an object in a similar way to an array


Operators:
* `=` Assign a value to something
* `==` Something equal to something else, but could be different type ie 3 == "3"  `true`
* `===` Something equal to something else but strict ie 3 === "3"  `false`, 3 === 3 `true` 


## Object Literals and Object Construction

When we created our object myCoffee, we created it using what is called an `object literal`. When we create objects this way, we are both defining and creating a single object, referred to as an `instance` of an object.

`instance` is best understood as it relates to `class` in programming. "Classes" are used to define the properties and behavior of a category of things. E.g. A "Car" class might dictate that all cars be defined by their make, model, year, and mileage.

But you cant provide specifics about a particular car (for example, that 1978 Chevy Impala with 205,000 miles on it that your uncle Mickey drives) until you create an `instance` of a Car. It's the instance that **captures the detailed information about one particular Car**.

What if we want to create multiple instances of an object? We can create something called an `object constructor`, in which we use a function to create multiple instances of an object. Each instance `inherits` the properties and methods of its constructor.

```js
var myFirstObjectLiteral = {
                
                  //add necessary properties
                  exampleKey: exampleValue
                
                };
                
               function MyFirstConstructor(example) {
                
                  //add necessary properties
                  this.example = example;
                
                };
```
Creating an Object Literal based on Mark.
```js
var mark = {
  name: "Mark",
  tshirtColor:"navy blue"
};

var lisa = {
  name: "Lisa",
  tshirtColor: "red"
};
```
Here there's something in common between the `variables`. Name and tshirtColor.
`Object COnstructor` are templates for an object, like a function.

So this is based on a principle cally DRY, **do not repeat yourself**

So instead so we're not repeateing ourselves, we use an object constructor.

Rather than a comma seperated list like we would do in an object literal, there is a special keyword that refers to the object we're creating that refers to whatever we're ceating using our function. Called `this`. 

*Best practice to name with a Capital Letter object constructor or a function that creates object*
```js
function Friend(name, tshirtColor) { // they are parameters so you have to include them in the parenthesis
  this.name = name;
  this.tshirtColor = tshirtColor;
}

var denny = new Friend("Denny", "green");
var lia = new Friend("Lisa", "red");
```

So here we create our function. Everytime we call a `new` Friend (function name). It will be associated with a name and a tshirtColor making sure we're using `this` keyword.

By creating the constructor we reduce the repetition so we dont need to write:
```js
denny.name = "Denny";
denny.tshirtColor = "green";
```
Instead we can now use it whenever we want for example:
```js
  alert(denny.name); //will alert 'Denny'
```


Just a note on arguments and parameters as a reminder

**Arguments vs Parameters**

Parameters are used to define a function. They're called formal parameters or formal arguments
function poo(param1, param2) { 
  ...
}

Arguments are used to invoke a function. Actual paratmeters or actual arguments.
poo(3, 7);

## Object Oriented Programming
JavaScript uses `objects` as a way of passing around and sharing code and functionality. When we create variables, functions, and objects, they are properties of the `global object`.

The `window` is the `global object` when the host environment is the web. When we write a function that isn't associated with an object, it becomes a method of the global object. E.g. if we write a function called sayHello(), we can also use the method window.sayHello().

Procudural vs Object Oriented

Procedural
1. Do this
2. do this next
3. and then this
4. and so on
5. and the next line
6. top to bottom

Object Oriented
create objects and the objects themselves pass code back and forth whenever needed.
Code moves back and forth between

Take a "thing" an `object` (ie a cat)

Describe the thing through its characteristics or `properties`
fluffiness:true
laziness:true
size:large
color:black

Describe its actions as `methods`

### Two main ways of creating objects
#### Object Literal
* define and create an object at the same time
* or create an instance of an object

#### Object Constructor
* define a template for a n object 
* or an object prototype
*from the prototypem we can create as many instances of our object as needed (ie like robots with different characterisitcs of the same thing ie color, height, weight)*

### Three Main Catergories of objects:
#### Host Objects
Defined by the environment in which the code is run
ie a web browser is a host environment. Objects defined by the browser include
* Document
* Window
* Element
* Event
* Node
* Comment
* Console
*Downside: if the code is run n a different environment in which the object is undefined, then the code will break because its only defined within that environment*

#### Core Objects
Objects that have been defined and built into the JavaScript language itself:
* Math
* Object
* String
* Boolean
* Array
* Date
* Number
*Come with their own sets of properties and methods for us to use as needed*

#### Objects defined by the coder
All other objects are defined by the coder as needed.
Or if your using a JavaScript library, such as **JQuery** or **Angular JS**. 
Also get objects defined by these code bases as well


## Global and Local Scope

Last lesson we learned that when we write code in a browser it becomes a part of the `global` window object. Almost all the code we have written up until this point has been global. When something is global it means all code can access, change, and use it. This means we have to be very careful about creating anything that is global in `scope` so we don't accidentally do something we didn't intend.

When we create a variable inside of a function it can't be accessed from code outside of the function. Why? Because it's scope is `local` to that function, meaning it is invisible to any other code other than the code inside of that function.


So you remember that you can use `this` to refer to the instances of the objects that you'll be creating. So what happens if you want to alter `this` keyword outside of a `constructor`?

```js
function Friend(name) {
  this.name = name;
}

alert(this);
```
it will return [object Window]. so its returning an object called window.
Code is being added as a property to a global object. Global object depends on the host environment. As its a browser, its actually the browser window itself.
```js
function sayHello(){
  alert("Hello");
}

sayHello(); //Invoking the function it will say hello
```
Since we're writing code and the code becomes properties of the global window object, we can also use this as a method of the window object.  ie
```js
//same function as above
window.sayHello(); //Invoking the function it will say hello
```

Remember JavaScript revolves around objects and uses the concept of objects to model real life objects. 

```js
window.close(); 
```
will close the window
But importantly it encompasses the entire window, in the window environment


```js
function alert() {
  console.log("Hello");

}

alert(); 
```
So here you may expect it to show another alert box, but actually the console is showing "Hello".
That is becuase we've accidentally overwritten the existing function `alert` with the functionality that's been added to the function instead. 

So when you're writing code in a `global` scope you have to be really careful about what your overwriting whats already there. 

```js
var example = 2;
var example = "example";

alert(examle); 
```

it will show "example"
the code is overwritten on the global scale further down the chain. 

## Local and Global Scope
### Understanding Scope

By understanding code's `scope`, we know when that code affects only one part of our code, or the entire codebase. If we create things that are `global` in scope, we are giving any code the supreme power to control our code. So we want to protect our code by being very careful when creating things that are global in scope. This is especially important if you plan on using JavaScript libraries like jQuery.

### Local Scope

JavaScript uses `function scope`, meaning every time we create a new function the scope changes. Any code inside that function is `local` to that function. Code that is local in scope is not accessible to outside code.

```js
var example = "value";

alert(example); 
```
*Will alert 'value'*

So lets add to a function and see if it has access to the global variable.
```js
var example = "value";

function alertExample2() {
  alert(example);
}

alertExample2(); //invoke it
```
*Will alert 'value' **the same result** 

So global values area accessable inside a function and anywhere within the code.
Which is why you have to be careful when your writing code in the global scope.

So another example to reiterate the point.
```js
var example = "value";

function alertExample2() {
  alert(example);
  var Example3  = "bum";
}

alertExample2();

alertExample3();
```
**Here it will only say "value" and nothing else will happen.**
So when you create `variables` inside a function, your creating a `local variable`.
In JS, new scopes are created everytime a function is created. All code inside a function is invisible outside of the function.

However if you don't declare `var` in a function. It goes to the global scale. 

## Understanding Scope pt 2
```js
var three ="3"

function alertNumber() {
    var one = "1";
    alert(one);

    function alertAnotherNumber() {
    var two = "2";
    alert(two);
    alert(three);
    alert(one); // code inside an inner function does have access to the code in the outer function, making it global to the sub function
}

alertAnotherNumber();
alert(two); //this wont work

}

alertNumber(); //this will show "1" (the top function)
```
**The code will show 1,2,3,1 leaving the last "2" out**


Every time you create a new function as an object inside another function, then it is only local to that function and can't be accessed outside of that function. If you created a new function inside of that function, you'd be creating a new scope as well. 

The top variable (three) is global so it is accessable from anywhere in the code.

## Common Conventions & Using JSLint

Up until this point we haven't been too strict when thinking about things like indentation or the amount of space between the code we type -- e.g. whether we type a function like `var function () { ... }` or `var function(){ ... }`. As it turns out, this and other small details are very important — especially when other people will be reading and working with your code.

One way to help write code in a standard way is to use a linting tool like `JSLint`. It is easy to use — it is built into Brackets already! It will give you a lot of errors. Try not to focus on fixing every error at first unless your code isn't working. For now try to focus on any inconsistency in formatting. The neater your code is the easier it becomes to read! While whitespace takes up more memory and makes your code slower, there are tools to minify, or remove formatting so code is as compact as possible, which you can use before it goes into production.

_Linting tools look for sloppy mistakes and helps maintain consistency. Making sure it's running using a universally accepted standard._

**LINTING TOOLS IN GENERAL for all laguages**

#### Tabs vs Spaces
Tabs are 4 spaces. One side may not be better, but once you choose one stick with it. 2 And 4 spaces are generally the recomended standard. 

To change settings, gor to file>preferences>settings>commonly used   editor.tabSize

```js
alert("Hello World!"); // shows as a problem that it is not defined. If you use it as a method of your environment instead then the problem will go away. 
// instead show  
window.alert("Hello World!"); 
```

### White Space
A lot of the problems that come up will be about **white space** which increases the load time.

If you click on the problem it will take you to where it is in the code.
If you go to **view** on vs code and click on **toggle render whitespace** it will show all the white space in your code. 

### Use Strict
Will show Expecteed `use strict`. 


### Before and After

#### Before
```js
alert("Hello World!");

function lameJoke(){ 
  randomNumber = Math.round(Math.random() * 2); //needs to be defined
   if(randomNumber === 1){
    alert("How many tickles does it take to make an octopus laugh? Ten tickles.");
  } else if (randomNumber === 2) {
     alert("Why did the scarecrow win an award? Because he was outstanding in his field.");
  } else {
    alert("Why did the chicken cross the road? To get to the other side!");
    
  }
}

lameJoke();  
```

#### After
```js
var window: Window

window.alert("Hello World!");

function lameJoke() {
    "use strict";
    var randomNumber = Math.round(Math.random() * 2);
    if (randomNumber === 1) {// space between if and statement and between parenthesis and brackets
   window.alert("How many tickles does it take to make an octopus laugh? Ten tickles.");
    } else if (randomNumber === 2) {
     window.alert("Why did the scarecrow win an award? Because he was outstanding in his field.");
    } else {
    window.alert("Why did the chicken cross the road? To get to the other side!");
    }
}

lameJoke();

```


## The Game (with comments)
```js
/*

Steps/Project Plan:
-Set the stage/Intro
-Name Your Character
-Choose a class
-Scenario + Options
-Class check vs option requirements
-Outcome

*/

// Initalize, or declare, a variable that will store the outcome of the game (win or lose)
var outcome;

// Alert the introduction
window.alert("One day you wake up and the world as you know has ended.  The dead come to life and prey on the living. There is no hope, no cure, only survival.  Welcome to the zombie apocalypse.");

// Store an array of possible beginning scenarios
var beginningScenarios = ["You wake up in a hospital.  It is eerily quiet.  You tiptoe to the door and peek out.", "You are standing in an open field west of a white house with a boarded front door. There is a small mailbox here.", "Desperate times call for desperate measures.  You see a small convenience store up ahead and decide to loot it for goods." ];

// Random number function that generates a whole number between 0 and range
function randomNumber(range) {
  "use strict";
  if (typeof range === "number") {
    return Math.round(Math.random() * range);
  }
}

// Alert a random scenario from the beginningScenarios array
window.alert(beginningScenarios[randomNumber(beginningScenarios.length - 1)]);

// Create a character object
var character = {
  health: 5,
  strength: 0,
  stealth: 0,
  
  // Ask the player to choose a name for the character
  name: window.prompt("What is your name?"),
  
  // Ask the player to choose a class for the character
  characterClass: window.prompt("These times test the strengths of our character. What were you before the war? (Choose from: soldier, doctor, or politician)").toLowerCase()
  
};

// Check to see if player has entered a name...if not, give them another chance
if (!character.name) {
  character.name = window.prompt("I don't know what to call you if you don't enter a name. If you don't answer I will be forced to name you myself...Last chance. What is your name?");
  
  // If a name still has not been entered, assign a name to the character
  if (!character.name) {
    window.alert("Well I did try to warn you. Gunther Piddles it is then.");
    character.name = "Gunther Piddles";
  }
}

// If the character is a soldier, change the strength property from 0 to 5
if (character.characterClass === "soldier") {
  character.strength = 5;
}
// If the character is a politician, change the stealth property from 0 to 5
if (character.characterClass === "politician") {
  character.stealth = 5;
}
// If the character is a doctor, change the health property from 5 to 7
if (character.characterClass === "doctor") {
  character.health = 7;
}

// Alert the zombie encounter scenario, and store the player's chosen response in the choice variable
var choice = window.prompt("The brave adventurer and former " + character.characterClass + " " + character.name + " enters a store for some loot.  You notice a zombie slowly shuffling around amongst the destruction. What action shall you take? Attack, or attempt to sneak by the zombie? ").toLowerCase();

// Check to see if the player's choice was attack
if (choice === "attack") {
  
  // If so, check to see if the character's strength is 5
  if (character.strength === 5) {
    
    // If the strength is 5, alert the result
    window.alert("Using only your bare hands, you slay that zombie! Success! You loot the store for goods and find an axe, a pack of batteries, and three cans of Beanie Weenies.");
    
    // Set outcome variable to win
    outcome = "win";
    
    // Increase stats if success
    character.strength++;
    
    // If the character's strength is less than 5, alert a different scenario
  } else if (character.strength <= 5) {
    window.alert("You fearlessly charge the zombie with all your strength.  Using your mighty powers you crush thy foe as if it were a sheet of paper you needed to shred.");
    window.alert("Just kidding. You are immediately bitten by the zombie and die. But not all is lost -- if time spent together makes one friends, then you and the zombie become best friends, and live together for eternity. The end.");
    
    // Set outcome variable to lose
    outcome = "lose";
  }
}

// Check to see if the player's choice was to sneak by the zombie
if (choice === "sneak" || choice === "sneak by the zombie") {
  
  //If the character's stealth is 5, they sneakby the zombie
  if (character.stealth === 5) {
    window.alert("You sneak by the zombie, you clever bastard.");
    
    // Set outcome variable to win
    outcome = "win";
  }
  
  //Check to see if the character's stealth is less than 5
  if (character.stealth < 5) {
    
    // If stealth is less than 5, the zombie is alerted but the player can still win if their strength is high enough
    window.alert("You try to slip by the zombie, but you accidentally stumble over a can of Beanie Weenies, alerting the zombie of your existence. It slowly turns its head and shuffles towards you.");
    
    // Check to see if strength is 5
    if (character.strength === 5) {
      window.alert("Although you have alerted the zombie to your presence you are able to crush its skull with your bare hands.");
      
      // Set outcome variable to win
      outcome = "win";
      
    // If stealth and strength are less than 5, the player loses
    } else {
      window.alert("Weaponless and weak the zombie chomps down on an arm as you flail wildly in its general direction.");
      
      // Set outcome variable to lose
      outcome = "lose";
    }
  }
}

// Check to see if outcome is win or lose, and alert the appropriate result
if (outcome === "lose") {
  window.alert("You lose!");
} else if (outcome === "win") {
  window.alert("You win!");
}
```