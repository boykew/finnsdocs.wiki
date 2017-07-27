#JavaScript Volume 2
## Switch Statements
Switching Things Up

Another way of using control flow, or writing code in a non-linear fashion, is by using a switch statement. This is similar to how an if/else statement checks for multiple "if" conditions, and runs code only if those conditions have been met.
```js
switch(n) {
case example1: //if this is equal to our original condition then it will run the code
    console.log("This code will run if n === example1 is true.");
    break; // this tells us to break out of our switch statement
case example2:
    console.log("This code will run if n === example2 is true.");
    break;
case example3:
    console.log("This code will run if n === example3 is true.");
    break;
default:    // default runs if none of this is true
    console.log("Default will run if no cases are met.");
    break;
}
```

Really easy to forget a break line. If you forget it will run the next case as if it was true.

### Example of a personal switch case
```js
var sign = prompt("What is your star sign?").toLowerCase();  // Going to convert what we put in the text box (shown by parenthesis) and convert it to lower case
alert("lets tell your future!");

switch(sign) {
	case "scorpio":
  	alert("When you next fart, be wary!");
    break;
  case "virgo":
    alert("Your emotions will make you act in a pompous manner which will make you unpopular")
    break;
	case "gemini":
  	alert("Within the next month, you will give blood to help save the life of a man called Gerdrick Lambard");
    break;
  case "leo": 
    alert("Leave now! Don't look back. You are in grave danger of a serious faux pas which may cause the death of someone you kind of know!!")
    break;
  case "aquarius": 
    alert("you're going to be mocked horrifically  in front of the next girl you meet by one of your dearest friends")
    break; 
  case "taurus":
    alert("you will be horifically beaten in your next table tennis match")
    break;
  default:
    alert("Please enter a valid sign")
    break;		
}
```

## Loops
`Loops` are another form of control flow. They "loop" through a block of code until an original specified condition is no longer true.

`For loops` are an incredibly useful kind of loop. Always make sure your loop eventually evaluates to false or you will create what is called an `infinite loop` and crash the browser.

Really common
Anything in curly bracket is called a block

for(i = 0 ) //this creates a global variable

```js
     //prints numbers 1-10 to the console
                
                for(var i = 0; i < 11; i++){  //initial expression i (initialise) second, specify condition, third is an update to the initial value. If it doesn't eventually evaluate false then it will create an infinite loop
                  console.log(i);
                }
```
In the console it just goes 1 ,2 ,3, 4...10
Basically saying start at 0, up to 11, increment by 1 each time
Counting up to 10

### More practice with for loops
Print all numbers from 1 to 100 with three exceptions:

If the number is divisible by 3, print fizz
If the number is divisible by 5, print buzz
If the number is divisible by 3 AND 5, print fizzbuzz

```js
  //prints numbers 1-10 to the console
                
                for(var i = 0; i < 11; i++){
                  console.log(i);
                }
```

An inportant thing to remember is that the code is run from top down, so if you put two maths equations at the start it will run those both and then the last one 

```js
for(var i = 0; i <= 100; i++ ){
  if(i%3 === 0){ //first loop will check to see if its divisible by 3
    if(i%5 === 0){ // then it'll check if it's also divisible by 5, then it will log "fizzbuzz"
    	console.log("fizzbuzz");
  } 
    else {
    console.log("fizz"); // otherwise its going to log fizz
  }
  } 
  else if(i%5 === 0){ // if its divisible by 5, its not going to run the first condition (first full curly brackets) as its not true, until it reaches her
    console.log("buzz");
  }
  else {
  	console.log(i);
	}
}
```

## While loops
Another type of loop is the `do...while`. It executes once and continues as long as the specified condition is still true. Useful for when you don't know how many times you need your loop to run.

```js
//do...while loop
                var x = 1;
            
                do{ 
                   console.log("Hello!");
                   i++;
                }
                  while(x === 1);
                
                
                //while loop
                var x = 1;
                
                while(x === 2){
                   console.log("Hello!");
                 }
```
These following both do the same, logging to the console 0 - 10
```js

do {
  console.log(i);
  i++;
} while (i < 11); 


while(i < 11){
  console.log(i);
  i++;
}
```
So how are they different?
`do`:
We have initial variable, then `do` i +1 incrementally, whilst 0 < 11
Loop is going to always run once before checking the condition is found to be true

`while` 
Its checking if the condition is true first
so if its immediately false it will bever get to the next part

so how differnt to a `for`
for is useful whilst you know how many times you need the loop to run

`do while` and `while` are useful if we dont know exactly how many times our loop needs to run

```js
var sad = confirm("Would you like to be cheered up?"); // confirm only has default as confirm and cancel, if you press ok, it returns true

//this is the same as saying while (sad === true)
while (sad) { // while sad = true. if false this will never run
  
  alert("What do you call a boomerang that doesn't come back? ... A stick!"); 
  var yes = confirm("Would you like to continue our session?"); 
  
  if (yes) { // if true will run following
    var response = prompt("Tell me about your troubles:", "Type your feelings here");
    
    if(response){
      alert("I am sorry you are feeling down about that. I know you can't see it, but I, the computer, will now give you a hug.  **hug**");
      sad = false; // while loop will stop
    } 
  } else {
    sad = false; // also exit out of our loop so it's not infinite
  } 
}

```
so lets say we're on a website. In this case it says, if user is logged in then true and shows content, otherwise it is false.

Practical use of a while loop.

```js
var userLoggedIn = false;

while(userLoggedIn){
   //display login info
}
```

## Functions
What if we wanted to do the same set of steps multiple times? It would be very tiring to type out the same thing over and over again, and it would make our code very messy. `Functions` allow us to associate a command with an action.

We need the following to create a function:

* `function` keyword
* A name for the function
* (Optional) Any necessary parameters, comma separated in parenthesis
* Code block to be executed when function is called

When you call a function, the information you pass to the function (the part in parenthesis) is called an `argument`.


```js
var name = "Jos";
console.log("Hi there " + name);

var name2 = "Gemma";
console.log("Hi there " + name2);
```
this is long winded, we make smarter, cleaner and shorter code using a `function`.

```js
function sayHello("name"){ // what you call the information inside these parenthesis is a PARAMETER
  console.log("Hi there " + name);
} 

sayHello("Jos"); //when you call a parameter its called a argument
sayHello("Gemma");
sayHello("Bill");
```

### Function Practice
Calculate the area of a square?
```js
function calculateArea(side) {
  console.log(side * side);
}

calculateArea(5);
calculateArea(41);
```

How about a rectangle?
```js
function calculateArea(sidePoo,sideWee) {
  console.log(sidePoo * sideWee);
}

calculateArea(10,40);
```

But not always going to use parameters (information inside the `function` parenthesis)

```js
function randomNumber() {// doesnt make sense to have a parameter for a random number so you'd leave it blank
	console.log(Math.random()); // (random number command)
}
	
randomNumber(); //now everytime you run this, we'll get a new random number. This shows how flexible and efficient a function is
```

## Arrays
What if we wanted to store a list of information? Well, we can! `Arrays` allow us to store a comma separated set of values. It can contain any combination of data types (numbers, booleans, strings, undefined, NaN).

Uses example:
* Contact List
* List of friends to reference later in our code

```js
   // this will create an array with three positions 
                
                var friends = ["Mark","Lisa","Denny"]; //this is the array
                console.log(friends);
```
[] straight brackets is to call an array, we need to add an assignment operator (=) sign to store the array

Each value (ie names in this case) is called a position
If we want to call a specific position
```js
var friends = ["Mark","Lisa","Denny"];
                console.log(friends[1]); //position 1, this will call "Lisa", array position starts at 0
```

How about adding additional information after our array?
```js
var friends = ["Bimbard", "Corbert", "George"]; 
friends[3] = "Gothendobber";

friends.push("Doreen"); //see below, this will push "Doreen" to the end of the array
```
This will put Gothendobber as the fourth friend within our array

We also have functions that do things specifically with Arrays.
Just like `console.log which has a function associated with the console we have commands for the arrays.

So if say you want to add a value to the array but dont know the position, you can use the `push` function.

### Array Practice (with functions and for loops)
Lets say we ave lots of friends. How do we greet all friends with syntax we have?
We want to automatically greet any added person onto ur friends

We can loop over an array which is very common

```js
var friends = ["Bimbard", "Corbert", "George", "Gothendobber", "Doreen"];

function greetFriends () {
  for(var i = 0; i < friends.length; i++ ){
    console.log("oh hi " + friends[i]);
  }    
 }

greetFriends(); // here we call in the function

```
Here on the `for` loop, we start by initialising (start at position 0 ie Bimbard)
For the condition, we're taking the variable then saying whilst i is < the name of our array. Then using a function called `length`

So starting from Mark, this is going to increase up the list by 1 as long as i is less than the length of the array (ie 6). 

So while i is < 6 continue to increment i
so the length (i) is equal to 5 by the end


Clarify on the `for` loop

 
```js 
for(var i = 0; i < friends.length; i++ ){
  console.log("oh hi " + friends[i]);
``` 

So that piece of code will continue to loop starting by saying i = 0, which is less than 6 (friends length) so pass 0 through the code {}. 0 is represented in the `var` array as Bimbard. So console log will show "oh hi Bimbard".

Then add 1.

i = 1 which is less than 6 so pass 1 through the code {}, add 1
i = 2 which is ... ....

## Plan Then Create (Lets do a zombie game)

/*  PLANNING A PROJECT:
-----------------------------------------------
1. What do you want to make?:
-----------------------------------------------

I want to create a zombie text adventure game where the player 
starts with a random scenario. They search for a weapon and fight a zombie.
The player has a 33% chance of getting bitten and losing, or killing the zombie and winning.

-----------------------------------------------
2. What steps do you think are necessary?
-----------------------------------------------

Beginning:
1. Write scenarios
2. Store a list of possible scenarios
3. Alert a random scenario from the list of possible scenarios 

Weapon:
1. Create a list of weapons 
2. Save the list of weapons
3. Alert which weapon the player finds

-----------------------------------------------
3. What syntax or coding patterns might you use?
-----------------------------------------------

Arrays for lists
Need multiple random numbers so a randomNumber function

-----------------------------------------------
Remember: There are many ways to create things with code! The most important part is to write it and get it working.  If you can't get something to work, try making it simpler.  
After, look for ways you might improve your code! 
*/

### Beginning
The scenarios and stroed possible canrios can both be done in the same code. Creating a variable and storing scenrios as an array. 

Here there is three different scenarios in an array.
ps you always need to create a function before putting it in the code

```js


var beginningScenarios = ["You wake up in a hospital.  It is eerily quiet.  You tiptoe to the door and peek out.", "You are standing in an open field west of a white house with a boarded front door. There is a small mailbox here.", "Desperate times call for desperate measures.  You see a small convenience store up ahead and decide to loot it for goods." ];

function randomNumber(range) { //range is our parameter
 return Math.round( Math.random() * range ); // this is multiplying it by the range that we're using
}

alert( beginningScenarios[ randomNumber( 
beginningScenarios.length -1 ) ] ); // in the parenthesis we're passing it our argument  .length is a property

```
This is going to aler and look in our array. It's going to generate a random number that has a range that is whatever the length of the array is -1. So that'll mean it will return eaither a 0, 1, or 2.

Then it will pass that syntax to our scenario.

We need the return function as we have told our code to generate a random number but we havent told the code what to do with it. So we could store it in a variable or we could use the return keyword, which will tell our function to return a value.

**Definitions**
*`=` is an assignement operator
*`arguments`: real values passed to (and recieved by) the function
*`functions`: code designed to perform a particular task. Invoked when something calls it. The code executed is in the {}
*`parameters` (names listed in the function definition, inside the parenthesis)


NEXT PART: same as before
```js
var weaponList = ["shovel", "crossbow", "baseball bat", "rubber chicken"];

var weapon = weaponList[ randomNumber( weaponList.length - 1) ];
alert("Being that it is the zombie apocalypse, you decide to search for a weapon first. After surveying your surroundings you notice and grab a " + weapon + ".");
```


NEXT PART
```js
alert("Suddenly a zombie bursts through the door!  You ready your " + weapon + " and advance towards the zombie.");

var survival =  randomNumber(2);

if(survival === 0 ){
  alert("The zombie bites you.  You lose!!!");
} else if ( survival > 0 ){
  alert("You kill the zombie with your" + " " + weapon + ". You win!");
}