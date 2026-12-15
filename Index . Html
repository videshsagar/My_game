
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MY GAME ZONE</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial;background:#10172a;color:white;text-align:center}
header{padding:30px 12px;background:#172554}
h1{font-size:32px;margin:5px}
header p{color:#bfdbfe}
.container{padding:20px;max-width:850px;margin:auto}
.games{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.card{background:#1e293b;padding:22px;border-radius:18px}
.card h2{color:#93c5fd}
button{background:#2563eb;color:white;border:0;padding:12px 18px;border-radius:10px;font-size:16px;margin:6px;cursor:pointer}
button:hover{background:#1d4ed8}
#gameArea{background:#1e293b;padding:20px;margin-top:22px;border-radius:18px;min-height:130px}
input{padding:12px;border-radius:8px;width:110px;font-size:17px}
footer{padding:25px;color:#94a3b8}
</style>
</head>
<body>
<header>
<h1>🎮 MY GAME ZONE</h1>
<p>Play • Learn • Have Fun!</p>
</header>

<div class="container">
<h2>Choose Your Game</h2>

<div class="games">
<div class="card">
<h2>🥕 Vegetable Quiz</h2>
<p>Test your vegetable knowledge!</p>
<button onclick="vegetable()">Play Now</button>
</div>

<div class="card">
<h2>🔢 Number Game</h2>
<p>Guess the secret number!</p>
<button onclick="numberGame()">Play Now</button>
</div>

<div class="card">
<h2>🧮 Maths Game</h2>
<p>Answer a simple maths question!</p>
<button onclick="mathGame()">Play Now</button>
</div>

<div class="card">
<h2>✊ Rock Paper Scissors</h2>
<p>Play against the computer!</p>
<button onclick="rps()">Play Now</button>
</div>
</div>

<div id="gameArea">
<h2>Welcome!</h2>
<p>Choose a game above to start playing.</p>
</div>
</div>

<footer>© 2026 MY GAME ZONE</footer>

<script>
const area=document.getElementById("gameArea");

function vegetable(){
area.innerHTML=`
<h2>🥕 Vegetable Quiz</h2>
<p>Which vegetable is orange?</p>
<button onclick="checkVeg('Carrot')">Carrot</button>
<button onclick="checkVeg('Potato')">Potato</button>
<button onclick="checkVeg('Onion')">Onion</button>
<p id="answer"></p>`;
}
function checkVeg(a){
document.getElementById("answer").innerText=
a==="Carrot"?"Correct! 🎉":"Try Again!";
}

let secret;
function numberGame(){
secret=Math.floor(Math.random()*10)+1;
area.innerHTML=`
<h2>🔢 Guess the Number</h2>
<p>Guess a number between 1 and 10</p>
<input id="guess" type="number" min="1" max="10">
<button onclick="checkNumber()">Check</button>
<p id="answer"></p>`;
}
function checkNumber(){
let n=Number(document.getElementById("guess").value);
document.getElementById("answer").innerText=
n===secret?"You Won! 🎉":n<secret?"Try a bigger number!":"Try a smaller number!";
}

function mathGame(){
let a=Math.floor(Math.random()*10)+1;
let b=Math.floor(Math.random()*10)+1;
area.innerHTML=`
<h2>🧮 Maths Game</h2>
<p>${a} + ${b} = ?</p>
<input id="mathAnswer" type="number">
<button onclick="checkMath(${a+b})">Submit</button>
<p id="answer"></p>`;
}
function checkMath(correct){
let n=Number(document.getElementById("mathAnswer").value);
document.getElementById("answer").innerText=
n===correct?"Correct Answer! 🎉":"Try Again!";
}

function rps(){
area.innerHTML=`
<h2>✊ Rock Paper Scissors</h2>
<p>Choose your move!</p>
<button onclick="playRPS('Rock')">Rock</button>
<button onclick="playRPS('Paper')">Paper</button>
<button onclick="playRPS('Scissors')">Scissors</button>
<p id="answer"></p>`;
}
function playRPS(user){
let choices=["Rock","Paper","Scissors"];
let computer=choices[Math.floor(Math.random()*3)];
let result=user===computer?"It's a Tie!": 
(user==="Rock"&&computer==="Scissors")||
(user==="Paper"&&computer==="Rock")||
(user==="Scissors"&&computer==="Paper")?"You Win! 🎉":"Computer Wins!";
document.getElementById("answer").innerText=
"You: "+user+" | Computer: "+computer+" | "+result;
}
</script>
</body>
</html>

