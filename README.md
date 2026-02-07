# U-love-me-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Proposal Day Saee ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
/* ===== base ===== */
body{
  margin:0;
  font-family:'Poppins',sans-serif;
  background:linear-gradient(135deg,#ffe6eb,#fff);
  overflow:hidden;
  color:#5a1a2f;
}
.container{
  min-height:100vh;
  display:flex;
  align-items:center;
  justify-content:center;
  padding:20px;
  position:relative;
}
.card{
  background:rgba(255,255,255,0.95);
  padding:35px 30px;
  border-radius:22px;
  text-align:center;
  max-width:380px;
  box-shadow:0 15px 35px rgba(0,0,0,0.15);
  animation:pop 1s ease;
  z-index:2;
}
h1{
  font-family:'Playfair Display',serif;
  color:#b1123f;
}
.ring{
  font-size:60px;
  animation:float 2.5s infinite ease-in-out;
}
p{
  font-size:15px;
  line-height:1.6;
}

/* ===== buttons ===== */
.buttons{
  margin-top:20px;
  position:relative; /* needed for NO button moving */
  height:48px; /* enough space for buttons */
}
button{
  padding:12px 24px;
  border-radius:30px;
  border:none;
  font-size:16px;
  cursor:pointer;
  margin:8px;
  position:relative;
}
.yes{
  background:linear-gradient(135deg,#ff4d6d,#e6005c);
  color:white;
}
.no{
  background:#ddd;
  color:#333;
}
#message{
  display:none;
  margin-top:15px;
  color:#e6005c;
  font-weight:600;
}

/* ===== floating hearts & petals ===== */
.heart, .petal{
  position:absolute;
  animation:floatUp linear infinite;
  opacity:0.8;
}
.heart{
  font-size:18px;
}
.petal{
  font-size:18px; /* sunflower size */
}
@keyframes float{
  0%,100%{transform:translateY(0);}
  50%{transform:translateY(-12px);}
}
@keyframes pop{
  from{transform:scale(0.85);opacity:0;}
  to{transform:scale(1);opacity:1;}
}
@keyframes floatUp{
  from{transform:translateY(110vh);}
  to{transform:translateY(-10vh);}
}
</style>
</head>

<body>

<!-- ===== music ===== -->
<audio autoplay loop>
  <!-- Put Ishq Wala Love file named exactly as below -->
  <source src="ishq-wala-love.mp3" type="audio/mpeg">
  <!-- If browser blocks autoplay, user can play manually -->
</audio>

<div class="container">
  <div class="card">

    <div class="ring">💍</div>

    <h1>Happy Proposal Day, Saee ❤️</h1>

    <p>
      Saee, from the moment you walked into my life,<br>
      everything felt brighter, warmer,<br>
      and more meaningful 💕
    </p>

    <p>
      You are my calm, my happiness,<br>
      and my favorite person forever 🥰
    </p>

    <p>
      So today, with all my heart…
    </p>

    <div class="buttons">
      <button class="yes" onclick="yesClick()">YES 💖</button>
      <button class="no" id="noBtn" onmouseover="moveNo()" onclick="noClick()">NO 🙈</button>
    </div>

    <div id="message">
      You just made me the happiest person alive 😭❤️<br>
      I promise to love you, respect you,<br>
      and choose you every single day 💍
    </div>

  </div>
</div>

<script>
/* ===== YES / NO behavior ===== */
function yesClick(){
  document.getElementById("message").style.display="block";
}

function noClick(){
  alert("Hehe 😜 Try again, Saee ❤️");
}

/* NO button runs away */
function moveNo(){
  const btn = document.getElementById("noBtn");
  const parent = btn.parentElement;
  const parentRect = parent.getBoundingClientRect();
  const btnRect = btn.getBoundingClientRect();

  // compute random top & left within parent boundaries
  const maxLeft = parentRect.width - btnRect.width;
  const maxTop = parentRect.height - btnRect.height;

  const randomLeft = Math.random() * maxLeft;
  const randomTop = Math.random() * maxTop;

  btn.style.position = 'absolute';
  btn.style.left = randomLeft + 'px';
  btn.style.top = randomTop + 'px';
}

/* ===== floating hearts ===== */
for(let i=0;i<20;i++){
  let h=document.createElement("div");
  h.className="heart";
  h.innerHTML="❤️";
  h.style.left=Math.random()*100+"vw";
  h.style.animationDuration=(4+Math.random()*3)+"s";
  document.body.appendChild(h);
}

/* ===== floating sunflower petals ===== */
/* Sunflower emoji 🌻 used to symbolize bright, happy love. */
for(let i=0;i<25;i++){
  let p=document.createElement("div");
  p.className="petal";
  p.innerHTML="🌻";
  p.style.left=Math.random()*100+"vw";
  p.style.animationDuration=(5+Math.random()*4)+"s";
  document.body.appendChild(p);
}
</script>

</body>
</html>
