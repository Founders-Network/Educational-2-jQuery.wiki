## **Welcome to the Educational-2-jQuery wiki!**

### Before we get started, there are a few fundamental topics that we will briefly explain that will greatly improve the functionality of your programs:  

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

Now lets put everything together and turn the Rock Paper Scissors game above into a pretty and fun game on the web!  

From the game-use-this-one.html:  

Remember this html from the last educational?  

```html    
<!DOCTYPE html>
<html lang="en-US">
<head>
	<meta charset="UTF-8">
	<title>Rock Paper Scissors</title>
	<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css">
	<style>
		*, *::after, *::before {
			box-sizing: border-box;
		}
		
		body {
			background-color: #eee;
			font-family: Helvetica;
			text-align: center;
			transition: background-color 0.6s;
			font-size: 0.8em;
		}
		
		h1 {
			font-size: 6em;
		}
		
		.hands {
			margin: 0 auto;
			width: 75%;
		}
		
		.user-hand, .computer-hand {
			display: inline-block;
			font-size: 18em;
			width: 50%;
		}
		
		.user-score, .user-name, .computer-score, .computer-name {
			font-size: 0.3em;
			margin: 0;
		}
		
		.user-name, .computer-name {
			font-size: 0.15em;
			font-weight: bold;
			margin: 0;
		}
		
		.controls button {
			background: none;
			border: 0.05em solid black;
			border-radius: 0.15em;
			color: black;
			font-size: 5em;
			margin: 0.5em 0.25em 0 0.25em;
			width: 2em;
		}
		
		.controls button:active {
			opacity: 0.5;
		}
		
           /////////////////////////////////////////////////////////////////////////////
           //  here we animating html elements, an animation lets an element gradually 
           //  change from one style to another. You can change as many CSS properties as 
           //  you want and as many times as you want. In order to use the CSS animations, 
           //  you must first specify some keyframes for the animations. Keyframes hold what
           //  styles the element will have at certain times.
           /////////////////////////////////////////////////////////////////////////////  
  
		@-webkit-keyframes bounce {
		  0%, 20%, 50%, 80%, 100% {
		    -webkit-transform: translateY(0);
		    transform: translateY(0);
		  }
		  40% {
		    -webkit-transform: translateY(-30px);
		    transform: translateY(-30px);
		  }
		  60% {
		    -webkit-transform: translateY(-15px);
		    transform: translateY(-15px);
		  }
		}
		@keyframes bounce {
		  0%, 20%, 50%, 80%, 100% {
		    -moz-transform: translateY(0);
		    -ms-transform: translateY(0);
		    -webkit-transform: translateY(0);
		    transform: translateY(0);
		  }
		  40% {
		    -moz-transform: translateY(-30px);
		    -ms-transform: translateY(-30px);
		    -webkit-transform: translateY(-30px);
		    transform: translateY(-30px);
		  }
		  60% {
		    -moz-transform: translateY(-15px);
		    -ms-transform: translateY(-15px);
		    -webkit-transform: translateY(-15px);
		    transform: translateY(-15px);
		  }
		}
		
		.bounce {
			-webkit-animation: bounce 1.5s 3;
					animation: bounce 1.5s 3;
		}
	</style>
</head>
<body>
	<h1>Rock Paper Scissors!</h1>
	<div class="hands">
		<div class="user-hand">
			<p class="user-name">User</p>
			<p class="user-score">0</p>
			<i class="fa fa-hand-rock-o"></i>
		</div><div class="computer-hand">
			<p class="computer-name">Computer</p>
			<p class="computer-score">0</p>
			<i class="fa fa-hand-paper-o"></i>
		</div>
	</div>
	<div class="controls">
		<button type="button" value="rock"><i class="fa fa-hand-rock-o"></i></button>
		<button type="button" value="paper"><i class="fa fa-hand-paper-o"></i></button>
		<button type="button" value="scissors"><i class="fa fa-hand-scissors-o"></i></button>
	</div>
	<script src="http://code.jquery.com/jquery-1.11.3.min.js"></script>
	<script>
            $(document).ready(function(){ })

        //A page can't be manipulated safely until the document is "ready."  
        //JQuery detects this state of readiness for you.   
        //So the event handlers and JQuery doe should be place inside {}.

		//////////////////////////////////////////////////////////////
		// NOW IT'S YOUR TURN!! THIS IS WHERE YOU WILL BE USING JavaScript AND JQuery TO IMPLEMENT THE 
        // FUNCTIONALITY AND MAKE IT A FUN AND PRETTY GAME!
        // Ask the user for their name and change the .user-name
		// paragraph to reflect it. If they don't enter a name, keep
		// asking until they do.
		//////////////////////////////////////////////////////////////
		
		//////////////////////////////////////////////////////////////
		// Add a click event for the buttons in the .controls div
		// 
		// When the user clicks a button:
		// - clear the previous game
		// - get the user's choice
		// - make a random computer choice
		// - change the hand icons to reflect the choices
		// - compute the winner
		// - increment the win count for either the user or computer
		// - make the winner bounce
		// - make the background color of the page change depending on
		//   who won
		// 
		//////////////////////////////////////////////////////////////
		
		function makeComputerChoice() {
			// picks a random number between 1 and 3 (inclusive)
			var choice = Math.floor((Math.random() * 3) + 1);
			
			//////////////////////////////////////////////////////////////
			// Use IF STATEMENTS to RETURN the computer choice 
			// ("rock", "paper", or "scissors") based on the random number
			//////////////////////////////////////////////////////////////
		}
		
		function comparePlayers(user, computer) {
			// user and computer are a string ("rock", "paper", or "scissors")
			
			//////////////////////////////////////////////////////////////
			// Use IF STATEMENTS to RETURN the winner
			// ("Tie", "User", or "Computer") based on user and computer
			//////////////////////////////////////////////////////////////
		}
      
	</script>
</body>
</html>

```