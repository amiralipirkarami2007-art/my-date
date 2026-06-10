<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>یه سوال مهم ازت دارم ❤️</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;700&display=swap" rel="stylesheet">
<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Vazirmatn',sans-serif;
}
body{
height:100vh;
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#ff758c,#ff7eb3,#ffc3a0);
position:relative;
}
.container{
width:90%;
max-width:700px;
background:rgba(255,255,255,.15);
backdrop-filter:blur(15px);
padding:40px;
border-radius:30px;
text-align:center;
color:white;
box-shadow:0 20px 50px rgba(0,0,0,.2);
animation:fadeIn 1s ease;
}
h1{
font-size:2.5rem;
margin-bottom:20px;
}
p{
font-size:1.2rem;
line-height:2;
margin-bottom:30px;
}
.photo{
width:180px;
height:180px;
border-radius:50%;
overflow:hidden;
margin:0 auto 25px;
border:5px solid rgba(255,255,255,.5);
}
.photo img{
width:100%;
height:100%;
object-fit:cover;
}
.buttons{
display:flex;
justify-content:center;
gap:20px;
margin-top:20px;
position:relative;
}
button{
border:none;
padding:15px 35px;
font-size:1.1rem;
border-radius:50px;
cursor:pointer;
transition:.3s;
}
#yesBtn{
background:#00d26a;
color:white;
}
#yesBtn:hover{
transform:scale(1.1);
}
#noBtn{
background:#ff4d6d;
color:white;
position:relative;
}
.result{
display:none;
margin-top:30px;
font-size:1.5rem;
font-weight:bold;
animation:fadeIn .5s ease;
}
.heart{
position:absolute;
color:white;
animation:float 8s linear infinite;
pointer-events:none;
}
@keyframes float{
0%{
transform:translateY(100vh) scale(0.5);
opacity:0;
}
20%{opacity:1;}
100%{
transform:translateY(-100px) scale(1.5);
opacity:0;
}
}
@keyframes fadeIn{
from{
opacity:0;
transform:translateY(20px);
}
to{
opacity:1;
transform:translateY(0);
}
}
</style>
</head>
<body>
<audio autoplay loop>
<source src="music.mp3" type="audio/mpeg">
</audio>
<div class="container">
<div class="photo">
<img src="photo.jpg" alt="">
</div>
<h1>یه سوال مهم ازت دارم ❤️</h1>
<p>
از بین همه آدمای دنیا،
دوست دارم این جمعه ساعت ۷ عصر
یه قهوه مهمون من باشی ☕🌹
<br><br>
باهام میای قرار؟
</p>
<div class="buttons">
<button id="yesBtn">آره ❤️</button>
<button id="noBtn">نه 😅</button>
</div>
<div class="result" id="result">
عالیه! 😍❤️<br>
پس منتظر دیدنت هستم 🌹
</div>
</div>
<script>
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
const result = document.getElementById("result");
noBtn.addEventListener("mouseover",()=>{
const x = Math.random()*(window.innerWidth-150);
const y = Math.random()*(window.innerHeight-80);
noBtn.style.position="fixed";
noBtn.style.left=x+"px";
noBtn.style.top=y+"px";
});
yesBtn.addEventListener("click",()=>{
result.style.display="block";
for(let i=0;i<50;i++){
const heart=document.createElement("div");
heart.innerHTML="❤️";
heart.classList.add("heart");
heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(20+Math.random()*30)+"px";
document.body.appendChild(heart);
setTimeout(()=>{
heart.remove();
},8000);
}
});
function createHeart(){
const heart=document.createElement("div");
heart.innerHTML="❤️";
heart.classList.add("heart");
heart.style.left=Math.random()*100+"vw";
heart.style.fontSize=(15+Math.random()*25)+"px";
document.body.appendChild(heart);
setTimeout(()=>{
heart.remove();
},8000);
}
setInterval(createHeart,500);
</script>
</body>
</htm