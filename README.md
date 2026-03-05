# Callbreak-app
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Call Break Pro</title>

<style>

body{
font-family:Arial;
background:#0f172a;
color:white;
margin:0;
padding:0;
}

header{
background:#1e293b;
padding:15px;
text-align:center;
font-size:22px;
font-weight:bold;
}

.container{
padding:15px;
}

.players{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:10px;
margin-bottom:15px;
}

.players input{
padding:10px;
border-radius:8px;
border:none;
}

button{
padding:12px;
border:none;
border-radius:10px;
background:#22c55e;
color:white;
font-size:16px;
margin-top:10px;
}

button.secondary{
background:#3b82f6;
}

table{
width:100%;
border-collapse:collapse;
margin-top:15px;
background:#1e293b;
}

th,td{
padding:8px;
border:1px solid #334155;
text-align:center;
}

input.score{
width:45px;
padding:4px;
border-radius:5px;
border:none;
text-align:center;
}

.total{
font-weight:bold;
color:#facc15;
}

.history{
margin-top:20px;
background:#1e293b;
padding:10px;
border-radius:10px;
}

</style>

</head>

<body>

<header>Call Break Pro</header>

<div class="container">

<div id="setup">

<h3>Enter Players (2–8)</h3>

<div class="players">
<input id="p1" placeholder="Player 1">
<input id="p2" placeholder="Player 2">
<input id="p3" placeholder="Player 3">
<input id="p4" placeholder="Player 4">
<input id="p5" placeholder="Player 5">
<input id="p6" placeholder="Player 6">
<input id="p7" placeholder="Player 7">
<input id="p8" placeholder="Player 8">
</div>

<button onclick="startGame()">Start Game</button>

</div>

<div id="game" style="display:none">

<button onclick="addRound()">Add Round</button>

<table id="scoreTable"></table>

<div class="history">
<h3>Round History</h3>
<div id="historyList"></div>
</div>

</div>

</div>

<script>

let players=[]
let totals=[]
let round=0

function startGame(){

players=[]
totals=[]

for(let i=1;i<=8;i++){

let name=document.getElementById("p"+i).value

if(name.trim()!=""){
players.push(name)
totals.push(0)
}

}

if(players.length<2){

alert("Minimum 2 players needed")

return

}

document.getElementById("setup").style.display="none"
document.getElementById("game").style.display="block"

drawTable()

}

function drawTable(){

let table=document.getElementById("scoreTable")

let header="<tr><th>Round</th>"

players.forEach(p=>{
header+="<th>"+p+"</th>"
})

header+="</tr>"

let totalRow="<tr><td class='total'>Total</td>"

totals.forEach((t,i)=>{
totalRow+="<td class='total' id='t"+i+"'>0</td>"
})

totalRow+="</tr>"

table.innerHTML=header+totalRow

}

function addRound(){

round++

let table=document.getElementById("scoreTable")

let row=table.insertRow(table.rows.length-1)

let html="<td>"+round+"</td>"

players.forEach((p,i)=>{

html+=`
<td>
<input class="score" placeholder="B">
<input class="score" placeholder="W">
</td>
`

})

row.innerHTML=html

row.querySelectorAll("input").forEach(input=>{
input.addEventListener("change",updateScore)
})

}

function updateScore(){

totals=totals.map(()=>0)

let table=document.getElementById("scoreTable")

let history=""

for(let r=1;r<table.rows.length-1;r++){

let cells=table.rows[r].cells

history+="Round "+r+": "

for(let p=0;p<players.length;p++){

let inputs=cells[p+1].querySelectorAll("input")

let bid=Number(inputs[0].value)||0
let win=Number(inputs[1].value)||0

let score=0

if(win>=bid){
score=bid+(win-bid)*0.1
}else{
score=-bid
}

totals[p]+=score

history+=players[p]+" "+score.toFixed(1)+" | "

}

history+="<br>"

}

totals.forEach((t,i)=>{
document.getElementById("t"+i).innerText=t.toFixed(1)
})

document.getElementById("historyList").innerHTML=history

}

</script>

</body>
</html>
