# Akanksha-sorry
<!DOCTYPE html>
<html>
<head>
<title>Kartik ❤️ Akanksha</title>

<style>

body{
margin:0;
font-family:Arial, sans-serif;
background:linear-gradient(135deg,#ff758c,#ff7eb3);
height:100vh;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
overflow:hidden;
}

.container{
background:white;
padding:40px;
border-radius:15px;
width:80%;
max-width:650px;
box-shadow:0 10px 25px rgba(0,0,0,0.2);
z-index:2;
}

h1{
color:#ff4d6d;
}

button{
padding:12px 20px;
margin:10px;
border:none;
border-radius:8px;
font-size:16px;
cursor:pointer;
background:#ff4d6d;
color:white;
}

button:hover{
background:#e63950;
}

.heart{
position:absolute;
color:red;
font-size:20px;
animation:float 6s linear infinite;
}

@keyframes float{
0%{transform:translateY(100vh);}
100%{transform:translateY(-10vh);}
}

</style>
</head>

<body>

<div class="container">

<h1>Kartik ❤️ Akanksha</h1>

<p id="story"></p>

<div id="choices" style="display:none;">

<button onclick="angry()">Still Angry 😤</button>
<button onclick="forgive()">Forgive Kartik ❤️</button>
<button onclick="smile()">Smile 😊</button>

</div>

<button onclick="playMusic()">Play Music 🎵</button>

</div>

<audio id="music">
<source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3">
</audio>

<script>

let text = `Hi Akanksha...

This is a small website made by Kartik.

One day Kartik made a stupid mistake.
He said: "I can't talk anymore with you."

But the truth is...
He never really wanted to stop talking to you.

Because talking to you
was the best part of his day. ❤️

So now the ending depends on you...`;

let i = 0;

function typeWriter(){
if(i < text.length){
document.getElementById("story").innerHTML += text.charAt(i);
i++;
setTimeout(typeWriter,40);
}else{
document.getElementById("choices").style.display="block";
}
}

typeWriter();

function angry(){
document.getElementById("story").innerHTML =
"Akanksha is still angry 😔<br><br>Kartik understands. He really made a mistake. But he still hopes you'll forgive him someday.";
}

function forgive(){
document.getElementById("story").innerHTML =
"Akanksha forgave Kartik ❤️<br><br>Kartik promises he will never say something like that again. Talking to you means a lot to him.";
}

function smile(){
document.getElementById("story").innerHTML =
"Akanksha smiled 😊<br><br>That means Kartik's biggest mistake turned into the best moment.";
}

function playMusic(){
document.getElementById("music").play();
}

function createHeart(){
let heart=document.createElement("div");
heart.classList.add("heart");
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(Math.random()*20+10)+"px";
document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},6000);
}

setInterval(createHeart,500);

</script>

</body>
</html>
