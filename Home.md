Welcome to the Educational-2-jQuery wiki!

### In order to build a program there are few fundamental topics that we will briefly explain that will greatly improve the functionality of your programs:  

# If Statements

_If_ statements let you conditionally execute blocks of code.

Example:
```javascript
if (x == 1) {
  // if x equals 1, then do this
} else if (x < 3) {
  // if x does not equal 1, but is less than 3, do this
} else {
  // if all else fails, do this
}
```
We have some options as to what we put in the brackets for `if`, `else if` and `else`.

## Conditionals

**Assignment vs. Equality**  
`=` indicates a value is assigned to certain variable  
`==` is a conditional that tests for the equality between two variables or values

`>` is greater than  
`<` is less than  
`>=` is greater than or equal to  
`<=` is less than or equal to  
`!=` is does not equal  

## Combining conditionals

`&&` means **AND**  
* Both conditions must be met in order to `// do this`
Example:
```javascript
if (x == 3 && y == 5) {
  // do this
}
```
`||` means **OR**  
* At least one of the conditions must be met in order to `// do this`
Example:
```javascript
if (x == 3 || y == 5) {
  // do this
}
```
`!` means **NOT**  
* The condition must NOT be met in order to `// do this`
Example:
```javascript
if (!(y == 5)) {
  // do this
}
```

## Nesting If Statements

If statements can be nested within other `if`, `else if`, and `else` statements  
Example:
```javascript
if (m == 4) {
  // if m is equal to 4 and x can be anything, do this
  if (x == 6) {
    // if m is equal to 4 and x is equal to 6, do this
  }
}
```

# Loops

Loops allow you to run blocks of code while a condition is met

## While loop
Example:
```javascript
var x = 0;
while (x < 10) {
  console.log(x);
  x = x + 1;
}
```
This will log the values 0 through 9. On the 10th loop, the while loop will not execute because x will be equal to 10. The condition x < 10 would not be met.

## Do While loop
Example:
```javascript
var x = 0;
do {
  console.log(x);
  x = x + 1;
}
while (x < 0);
```
This will log the value 0. It executes the loop once before checking if the condition in the while loop is met. x < 0 wouldn't have been met in a while loop, but because we used a do while loop, the code gets execited at least once.

## For loop
Example:
```javascript
for (i = 0; i < 5; i++) {
    console.log(i);
}
```
i is initialized as 0, the for loop checks that i is less than 5 before executing, and i increments by 1 each time the loop is executed.  
The values 0 through 4 will be logged.

**Note:** There are other loops that exist.


<b>Functions</b>

A function perferoms a specific task.  
Function names follow the same conventions as variables.  
In Java Script, functions are defined by the `function` keyword followed by the name of the function and `()`  
For example: 
```javascript 
function calculateSum(number1, number2) {
  var sum = number1 + number 2;
  return sum;
}
var x = calculateSum(3,6);
```
`number1, number2` are called parameters to the function while the values it receives, `3, 6` are called arguments.  
The `return` statement indicates the end of the function.  
Functions usually compute a value which is returned to the "caller".  
In this case, `x` will have a value of 9.

Functions are a very useful tool in programming.They allow us to basically reuse a block of code to perform a specific task, but also allow us the felxibility to change the parameters around when calling them with arguments. This prevents us from having to rewrite the same code over and over again. 

We are also allowed to use function in equations, just like variables. For example, let's take the "calculateSum" function:
```javascript
var z = 5;
var y = calculateSum(3,6) + calculateSum(1,2) + 1 - y; 
```

Putting together these concepts we are able to build a simple yet fun program and build our very own Rock Paper Scissors game on the web using JavaScript! 
This code provides the basic logic and functionality of the game, and when combined with html, css, and the Jquery will end up looking like what  

Java Script Rock paper scissors game: 


```javascript

var userChoice = prompt("Do you choose rock, paper or scissors?");
var computerChoice = Math.random();
var x = .33
var y = .67
console.log(computerChoice);

if(computerChoice<= x)
{	
computerChoice = "rock"
}

else if(computerChoice > x  && computerChoice< y)
{
computerChoice = "paper"
}
else{
computerChoice = "scissors";
}
console.log("Computer: " + computerChoice);

var compare = function(choice1,choice2)

{

if(choice1 === choice2)
{
return "The result is a tie!";
}

else if(choice1 === "rock")
			{
				if (choice2 ==="scissors") 
				{return "rock wins";}
				else
				{return "paper wins";}
			}
else if(choice1==="paper")
			{	
				if(choice2==="rock")
				{return “paper wins”;}
				else
				{return "scissors win";}
			}
else if(choice1==="scissors")
			{	
				if(choice2==="paper")
				{return "scissors wins";}
				else
				{return "rock wins";}
			}


}


compare(userChoice,computerChoice);

```

Now that we have a basic understanding of html and css (from the last educational) and now JavaScript we can add JQuery, a JavaScript library designed to simplify the HTML client-side scripting. Its syntax makes its easier to navigate a document, create animations and handle events among other features. 

Events can be handled using JQuery Event Methods. Events are actions or occurrences recognized by the program, which can then be handled by the program. An example of an event is when the user clicks a button on the screen, and event handler is the part of the code that will react to this action.   
Event methods in JQuery trigger or attach a function to an event handler for the selected elements.  

List of Useful Methods:  

### List of Useful Methods

`$(selector).action ()` <br>
&nbsp; &nbsp; &nbsp; &nbsp;*`$` accesses JQuery* 
*`(selector)` used to find HTML elements*
*`.action()` applies action to the elements <br>*
`$(document).ready(function()`
*prevents any code from running before document has loaded <br>*
`.html` *used to set or return html content <br>*
&nbsp; &nbsp; &nbsp; &nbsp;`$(selector).html(content)` *sets content to the element chosen <br>*
`.on` *attatches event handlers to elements <br>*
`.removeClass` *gets rid of a class <br>*
`.attr` *get the value of an attribute <br>*
`.css` *sets or returns one or more style properties*

######Math Object
 &nbsp; &nbsp; `Math.floor()` *rounds a number down to the nearest integer* <br>
 &nbsp; &nbsp; `Math.random()` *returns a random number between 0 and 1*
