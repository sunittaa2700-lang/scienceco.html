<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Science Pro App</title>
<script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gradient-to-br from-purple-100 to-blue-100 min-h-screen font-sans">

<div class="max-w-4xl mx-auto p-4">
  <div class="bg-white p-4 rounded-2xl shadow flex justify-between">
    <h1 class="text-2xl font-bold">🚀 Science Pro App</h1>
    <span id="timer" class="text-red-500 font-bold">⏱️ 20</span>
  </div>

  <div class="mt-4 bg-white p-4 rounded-2xl shadow">
    <p>Score: <span id="score">0</span></p>
    <p>Level: <span id="level">Easy</span></p>
    <p>Rank: <span id="rank">Beginner</span></p>
  </div>

  <div class="mt-4 bg-white p-4 rounded-2xl shadow">
    <h2 class="text-xl">🎮 Challenge Mode</h2>
    <select id="difficulty" class="mt-2 p-2 border rounded">
      <option value="easy">Easy</option>
      <option value="medium">Medium</option>
      <option value="hard">Hard</option>
    </select>
    <button onclick="startGame()" class="ml-2 bg-green-500 text-white px-3 py-2 rounded">Start</button>

    <p id="question" class="mt-4"></p>
    <div id="options" class="mt-2 space-y-2"></div>
  </div>
</div>

<script>
const quizData = [
  { q:"Basic unit of life?", options:["Cell","Atom","Organ","Tissue"], answer:"Cell" },
  { q:"Force means?", options:["Push/Pull","Energy","Heat","Speed"], answer:"Push/Pull" },
  { q:"Friction does?", options:["Oppose motion","Help motion","Energy","Heat"], answer:"Oppose motion" },
  { q:"Fuel gives?", options:["Energy","Water","Air","Light"], answer:"Energy" }
];

let score=0, current=0, time=20, timer;

function startGame(){
  score=0; current=0;
  let diff=document.getElementById("difficulty").value;

  if(diff==="easy") time=30;
  if(diff==="medium") time=20;
  if(diff==="hard") time=10;

  document.getElementById("score").innerText=score;
  startTimer();
  loadQuestion();
}

function startTimer(){
  clearInterval(timer);
  timer=setInterval(()=>{
    time--;
    document.getElementById("timer").innerText="⏱️ "+time;
    if(time<=0){
      clearInterval(timer);
      playSound('end');
      alert("Game Over! Score: "+score);
    }
  },1000);
}

function loadQuestion(){
  let q=quizData[current];
  document.getElementById("question").innerText=q.q;
  let optDiv=document.getElementById("options");
  optDiv.innerHTML="";

  q.options.forEach(opt=>{
    let btn=document.createElement("button");
    btn.innerText=opt;
    btn.className="block w-full bg-gray-200 p-2 rounded";
    btn.onclick=()=>checkAnswer(opt);
    optDiv.appendChild(btn);
  });
}

function checkAnswer(ans){
  if(ans===quizData[current].answer){
    score++;
    playSound('correct');
  } else {
    playSound('wrong');
  }
  document.getElementById("score").innerText=score;
  updateRank();
  nextQuestion();
}

function nextQuestion(){
  current=(current+1)%quizData.length;
  loadQuestion();
}

function updateRank(){
  let rank="Beginner";
  if(score>=2) rank="Pro";
  if(score>=4) rank="Master";
  document.getElementById("rank").innerText=rank;
}

function playSound(type){
  let audio;
  if(type==='correct') audio=new Audio('https://www.soundjay.com/buttons/sounds/button-3.mp3');
  if(type==='wrong') audio=new Audio('https://www.soundjay.com/buttons/sounds/button-10.mp3');
  if(type==='end') audio=new Audio('https://www.soundjay.com/misc/sounds/fail-buzzer-02.mp3');
  audio.play();
}
</script>

</body>
</html>
