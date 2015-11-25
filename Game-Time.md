Now lets put everything together and turn the Rock Paper Scissors game above into a pretty and fun game on the web!  

From the game-use-this-one.html:  



```html  
<!-- Remember this html from the last educational? -->     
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

 /* Here we are animating html elements, an animation lets an element gradually */  
 /* change from one style to another. You can change as many CSS properties as */
 /* you want and as many times as you want. In order to use the CSS animations, */ 
 /* you must first specify some keyframes for the animations. Keyframes hold */
 /* what styles the element will have at certain times. */
		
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
	
// NOW IT'S YOUR TURN!! THIS IS WHERE YOU WILL BE USING JavaScript AND JQuery TO IMPLEMENT THE FUNCTIONALITY AND 
// MAKE IT A FUN AND PRETTY GAME!

         $(document).ready(function(){ 
//A page can't be manipulated safely until the document is "ready."  
//JQuery detects this state of readiness for you.   
//So the event handlers and JQuery doe should be place inside {}.
// create a name variable  

          var name;

// Ask the user for their name and change the .user-name, try creating a loop that lops while the username is empty // first. 

do{
        name = prompt("What's your name?");
			}while(name == "");

  }while(name == "");

$('.user-name').html(name);

//Add a click event for the buttons in the .controls div

$('.controls button').on('click',function(){}

//clear the previous game  

$('.user-hand, .computer-hand').removeClass('bounce')

//create two variables, a userChoice and computerChoice one.  

var userChoice = $(this).attr('value');
var computerChoice = makeComputerChoice();  

//change the hand icons for the user and the computer  
  
$('.user-hand i').removeAttr('class').addClass('fa fa-hand-' + userChoice + '-o');
$('.computer-hand i').removeAttr('class').addClass('fa fa-hand-' + computerChoice + '-o');  

// create winner variable that will store the result of the comparePlayers function.  

var winner = comparePlayers(userChoice, computerChoice);  

// using an if statement, increment the user's score if they win, or the computer's score if it wins. 
// and add styles to winning hand and the change the background color.
// If it is a tie then change the background color as well. 
if (winner == "User") {
					var oldUserScore = parseInt($('.user-score').html());
					$('.user-score').html(oldUserScore + 1);
					// adding styles
					$('.user-hand').addClass('bounce');
					$('body').css('background-color', '#A7F9AE');
				} else if (winner == "Computer") {
					// increment computer score
					var oldComputerScore = parseInt($('.computer-score').html());
					$('.computer-score').html(oldComputerScore + 1);
					// adding styles
					$('.computer-hand').addClass('bounce');
					$('body').css('background-color', '#F9B7A7');
				} else {
                                       // If it is a tie then change the background color as well. 
					$('body').css('background-color', '#F9F1A7');
				}
			});
		});
  
// create a function that randomly generates the computers choice in the game. 
              function makeComputerChoice() {
// picks a random number between 1 and 3 (inclusive)
			var choice = Math.floor((Math.random() * 3) + 1);
			
// Use if and else if statements to return the computer choice ("rock", "paper", or 
// "scissors")based on the random number computed
			
		}  

//create a function that compares the choice of the user to that of the computer which returns the winner
//you are essentially programming the logic of the game, based on the rules. 

		function comparePlayers(user, computer) {
// keep in mind user and computer are string ("rock", "paper", or "scissors") variables. Use if, else if and else  // statements (hint: remember the nested statements we learnt earlier!) to return the winner, or "tie" if it is a  // tie. 
			
		}
      
	</script>
</body>
</html>

```