# JavaScript Volume 1
## Overview
- Primarily works on client side (doesnt need a server to run)
- Designed as a scripting language (language used to communicate with an existing application) actually fully featured language
- Uses: 
Small enhancements (infinite scrolling ie Pinterest that loads content continually as you scroll)
Paralex Effects (, where background images move by the camera slower than foreground images, creating an illusion of depth in a 2D scene and adding to the immersion.)
Interactions
Games, 3d games 
Internet of things (used in context what they werent originally ie robots etc)
Used to create entire apps (angular js)

See parallax.js (cool visual background effects)

## Writing First Java
```js
alert("Hello World!"); //if not in quotation it will see it like a command, ; shows a complete command
confirm("I love ballbags!"); // reads commands as we add them, this confirm has a cancel
prompt("Do you want to learn about goblins?"); // this allows you to add message
// spaces add to the file size making it run slower
```

## Operators
operators performs calculations. Allows yo to use js with logic
COMMON OPERATORS
* `+`	Addition. Returns the sum of two numbers, if they are both numbers. When adding two values that are not numbers, it concatenates, or combines, the two values into a string.
* `-`	Subtraction. Returns the result of the first number, minus the second. Can also be used to indicate a negative value.
* `*`	Multiplication. Returns the result of two values multiplied together.
* `/`	Division. Returns the result of the first value divided by the second value.
* `%`	Modulo. Returns the remainder of the first value divided by the second.
* `--`	Subtracts one from a value.
* `++`	Adds one to a value.
* `>`	Checks to see if the first value is greater than the second value. Returns true or false.
* `<`	Checks to see if the first value is less than the second value. Returns true or false.

BIDMAS is in effect here too
`Maths.get` important when we combine it with other things that we fo in javascript

## The Web Console
Common way to view the results of an expression is through the console
Echo what we put in the parenthesis
Cosnole will also tell us what line it occures on whoch is really useful for debugging

```js
console.log("Hello World!");

console.warn("warning");// this just demonstrates what a warning would look like

console.error("error");// This is what an error on the console looks like
```
console.log is important to include so we can debug our code

## Primitive Data Types (basic buidling blocks)
There are several types of data used in JavaScript that serve as the basic building blocks of every program. These are called primitive data types and consist of the following types:

* String (sequence of characters inside quotation marks)
* Number 
* Boolean
* Null: a value that does not exist 
* Undefined: a value that it doesnt identify
* These data types are weird.

Any expression in JavaScript will return a value (e.g. 2 + 2 returns 4), and that value will have a type. For example, the result of 2 + 2 is 4 and 4's data type is a number. If you add 2 + "2", the result is "22", and "22" is a string.

A value's type, tells us what kind of "thing" it is.
JS treats different types of data differently

You can ask JS what type of data the result is using `typeof` command
```js
console.log(2+"2"); //will equal 22 in the console, number plus string. Called CONCATENATION. Its going to push them together into a string result
console.log("hello" + " world"); // need to add a space on second part 
onsole.log("hello" + " " + "World"); //adds the space, 3 seperate strings concatonated

console.log(10>2); // will show as true

console.log(typeof(10 < 2));// will show in the console as true
```


## Variables
Variables allow us to store a reference to a value to be referred to later or "remembered." When we create a new variable, we are declaring it, which means our code now recognizes it as a "thing." Variables are created using the `var` keyword. Variable names cannot start with a number, contain spaces, or use a word that is already reserved for something else. It also cannot use any punctuation expect "_" or "$".

a + b wont show as anything (undefined) 
so we need to use the variable key word

```js
var a = 2; //will show type of as number, no longer undefined
var b = 4; //now we can use these variables elsewhere
var total = a + b; 
  console.log(total)// will show 6

var myName = "Finn";
alert(myName);

var myName = "Finn";
console.log(typeof(myName));// to show data type in the console log of Finn
```
Naming variables:
- cant start with a number
- no spaces allowed
- No reserved words or keywords ie syntax in the code
- no punctuation except _ or $
- want our name to mean something (after coming back to it or sharing it, make it understandable)

## Using Variables

```js
var myfavouriteshittype = "grainy floaters";

alert("my favourite shit type is" + " " + myfavouriteshittype); //concatonation to the variable that we added, put as alert and on the console
console.log(myfavouriteshittype);
```

What if we want a variable to respond to a situation?
not just liites to setting variable to a static value like a string or a number or boolean.
can make it store response

```js
var myfavouriteshittype = prompt("What is your favourite shit type?");// prompt adds a dialogoue box where you can put an answer

alert("my favourite shit type is" + " " + myfavouriteshittype);
console.log(myfavouriteshittype); // the answer after you write 'grainy floaters' will say 'my favourite shit type is grainy floaters in the alert box
```

maybe we want a variable that stores a random number?
```js
var ballbagnumber = Math.random() *5;
alert(ballbagnumber); //last page will have a random number generated that is timed by 5
```

## Introduction to Control Flow (if/else)
Using `control flow` allows us to run code only under certain conditions. If/Else statements are one of the most common types of control flow. They allow us to run code only `if` a certain condition is first met, and we can tell our code to do something `else` if that condition is NOT met.
```js
var answer = prompt("what is the capital of norfolk");

if(answer === "Norwich"){  // need three = for a string equals
  alert("You are correct");
}
else{
  ("sorry," + " " + answer + " " + "is not correct.");
}
```

## Using Else/If (Multiple conditions)
FizzBuzz is a common coding exercise that is well known as a coding question asked in interviews that is designed to filter out candidates.

Let's try a modified version of FizzBuzz with If/Else and see if we can do it:

`Generate a random number between 0 and 5. If the result is divisible by 3 alert "fizz". If the number is divisible by 5, alert "buzz", otherwise print the number to the console.`

```js
var favouriteanimal = prompt("what is your favourite animal");

if(favouriteanimal === "Cat"){  
  alert("Cats can be arogant bastards");
}
else if (favouriteanimal === "dog"){ // this time second option with else if
  alert("Dogs are slaves");
}
else {
  alert("Well there you are then");
}
```
Random numbers create decimal number between 0 & 1
To round the number, use the syntax `round`
To get a number between 0-5 you'll need to x5

```js
var randomnumber = Math.round(Math.random() * 5 ); // generate random number and round that number to a whole number

console.log(randomnumber); 

if(randomnumber%3 === 0){  //remember the % (modulo) sign checks the remainder when dividing by a number. If equal to 0 then you know no whole number
 alert("gublin"); 
}
else if (randomnumber%5 === 0){
  alert("goobleblugglebuck");
}
else (
	console.log(randomnumber);
)
```

## The Plot Thickens:

Generate a random whole number between 0 and 15. If the result is divisible by 3 alert "gublin". If the number is divisible by 5, alert "goobleblugglebuck", otherwise print the number to the console.

If a number is divisible by 3 AND 5, alert "gublingogglepoo." If the random number is 0, it should not return fizz, buzz or fizzbuzz.

```js
//var randomnumber = Math.round(Math.random() * 5 ); // generate random number and round that number to a whole number
var randomNumber = 15; // use this to test

if(randomNumber%3 === 0 && randomNumber !=0){ //if you need to do two statements in one, you need a second if statement (see below)
  if(randomNumber%5 === 0){ // so if random number is divisible by 3 and 5 (ie 15)
    alert("gublingogglepoo")
  }
  else {
    alert("gublin")
  }
}
else if (randomNumber%5 === 0 && randomNumber !=0){
  alert("goobleblugglebuck")
}
else {
  console.log(randomNumber)
}
```

## Putting it all together
Let's create a text adventure game with JavaScript. Let's set a scenario in which we encounter a zombie, choose a weapon to fight the zombie with, and have a 50/50 chance of either defeating the zombie with our weapon, or getting bitten and losing the game.

ALWAYS REMEMBER BREAK IT DOWN SO YOU DONT GET OVERWHEMED
Also, keep variables in the same spot, its good practice

```js
alert("Kalmangar is truly a Zambet infested town, but where infestion is, great rewards are also to be had. Word from Shady Grons is that a store in quandrant 5b has a shelf full of fruit winders which sell for 6 Eurgars per 2. sure enough you find them, but munching on a detached leg (probably belonging to a Gustof Boy) is a Zambet who leaps at you as you begin piling your new found loot.");
var weapon = prompt("You search around for a weapon to clobber the sod, but all you see is a hardened chorizo stick, a can and a fallen down shelf. What do you choose?");
var randomNumber = Math.round(Math.random());

alert("you attack the Zambet with the" + " " + weapon);

if(randomNumber === 0){
  alert("The Zambet lobs the boys leg at you making you startled, in your confusion he leaps and starts ripping off your ears and biting your eye lids")
} else if (randomNumber === 1){
  alert("You pick up the" + " " + weapon + " " + "and clobber the Zambet, knocking him to the floor")
}
```

## Recap
Using everything we have learned so far, create your own text adventure game. Or, build on the zombie adventure game we created in our last lesson. Maybe you want to customize the ending based on the weapon choice, or continue the story. Choose from the following to build your game:

```js
Strings
Numbers
Variables
If/Else
Math.round()
Math.random()
prompt()
alert()
confirm()
Operators like ===, !=, &&, >, <, +, -, *, /
```


## My Product
```js
alert("Kalmangar is truly a Zambet infested town, but where infestion is, great rewards are also to be had. Word from Shady Grons is that a store in quandrant 5b has a shelf full of fruit winders which sell for 6 Eurgars per 2. sure enough you find them, but munching on a detached leg (probably belonging to a Gustof Boy) is a Zambet who leaps at you as you begin piling your new found loot.");
var weapon = prompt("You search around for a weapon to clobber the sod, but all you see is a 1) chorizo stick, 2) a can and 3) a shelf. What do you choose?");
var randomNumber = Math.round(Math.random()*5);

alert("you attack the Zambet with the" + " " + weapon);

if(weapon === "chorizo stick"){
  if(randomNumber <= 4){
  	alert("the" + " " + weapon + " " + "hits him in the cheek and falls harmlessly to the ground. The Zambet lobs the boys leg at you making you startled, in your confusion he leaps and starts ripping off your ears and biting your eye lids");
	}

 else if(weapon === "chorizo stick"){
   if(randomNumber === 5){
        alert("the" + " " + weapon + " " + "smacks him in the eye blinding him");
        prompt("You kill the Zambet and pack away the loot of fruit winders, bringing a cocky smile at your success. Upon leaving the building you hear a sound to your right. What do you do? 1) Hide 2) Run 3) Act normal");
	}
 }
}


if(weapon === "a can"){
  if(randomNumber >= 4){
  alert("the" + " " + weapon + " "  + "hits him in the cheek and falls harmlessly to the ground. The Zambet lobs the boys leg at you making you startled, in your confusion he leaps and starts ripping off your ears and biting your eye lids");
	} 
else if (weapon === "a can"){
  	if(randomNumber <= 3){
  	alert("the" + " " + weapon + " "  + "smacks him in the head knocking him out");
    	prompt("You kill the Zambet and pack away the loot of fruit winders, bringing a cocky smile at your success. Upon leaving the building you hear a sound to your right. What do you do? 1) Hide 2) Run 3) Act normal");
    }       
	}
}
if(weapon === "a shelf"){
  if(randomNumber === 5){
  alert("the smash the zambet with" + " " + weapon + " "  + "but it just grazes his ear. The Zambet lobs the boys leg at you making you startled, in your confusion he leaps and starts ripping off your ears and biting your eye lids");
	} 
else if (weapon === "a shelf"){
  	if(randomNumber <= 4){
  	alert("the swing the" + " " + weapon + " "  + "and smash his head in");
    	prompt("You kill the Zambet and pack away the loot of fruit winders, bringing a cocky smile at your success. Upon leaving the building you hear a sound to your right. What do you do? 1) Hide 2) Run 3) Act normal");
   }       
	}
}
```