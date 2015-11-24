Welcome to the Educational-2-jQuery wiki!

# If Statements

If statements let you conditionally execute blocks of code.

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

<b>Functions</b>


A function perferoms a specific task.  
Function names follow the same conventions as variables.  
Functions are defined by the `function` keyword followed by the name of the function and `()`  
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

Functions allow us to basically reuse a block of code to perform a specific task, but also allow us the felxibility to change the parameters around when calling them with arguments. This prevents us from having to rewrite the same code over and over again. 

We are also allowed to use function in equations, just like variables. For example, let's take the "calculateSum" function:
```javascript
var z = 5;
var y = calculateSum(3,6) + calculateSum(1,2) + 1 - y; 
```

Java Script Rock paper scissors game.  
Refer to this game to create your own in the google chrome developer console!  


```javascript

var userChoice = prompt("Do you choose rock, paper or scissors?");
var computerChoice = Math.random();
console.log(computerChoice);

if(computerChoice<=.33)
{	
computerChoice = "rock"
}

else if(computerChoice >.33  && computerChoice<.67)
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
