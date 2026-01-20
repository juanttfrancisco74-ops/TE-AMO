<index.html>  
<html lang="es">  
<head>  
<meta charset="UTF-8">  
<title>Para Ti ❤️</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
* {  
  box-sizing: border-box;  
}  
  
body {  
  margin: 0;  
  height: 100vh;  
  background: radial-gradient(circle at top, #ff9a9e, #fad0c4);  
  display: flex;  
  justify-content: center;  
  align-items: center;  
  font-family: 'Arial', sans-serif;  
  overflow: hidden;  
}  
  
/* CONTENEDOR */  
.card {  
  background: rgba(255,255,255,0.95);  
  width: 90%;  
  max-width: 420px;  
  padding: 30px;  
  border-radius: 25px;  
  text-align: center;  
  box-shadow: 0 25px 50px rgba(0,0,0,0.25);  
  animation: aparecer 1.5s ease;  
}  
  
h1 {  
  color: #ff4d6d;  
  margin-bottom: 10px;  
}  
  
p {  
  display: none;  
  font-size: 17px;  
  color: #444;  
  margin: 12px 0;  
  animation: texto 1s ease;  
}  
  
button {  
  margin-top: 20px;  
  padding: 14px 28px;  
  border-radius: 40px;  
  border: none;  
  background: linear-gradient(45deg, #ff4d6d, #ff758f);  
  color: white;  
  font-size: 16px;  
  cursor: pointer;  
  transition: transform 0.2s;  
}  
  
button:hover {  
  transform: scale(1.08);  
}  
  
/* CORAZONES */  
.heart {  
  position: absolute;  
  color: rgba(255,255,255,0.8);  
  animation: flotar 6s linear infinite;  
}  
  
@keyframes flotar {  
  from { transform: translateY(0); opacity: 1; }  
  to { transform: translateY(-110vh); opacity: 0; }  
}  
  
/* ANIMACIONES */  
@keyframes aparecer {  
  from { opacity: 0; transform: scale(0.85); }  
  to { opacity: 1; transform: scale(1); }  
}  
  
@keyframes texto {  
  from { opacity: 0; transform: translateY(10px); }  
  to { opacity: 1; transform: translateY(0); }  
}  
  
/* MENSAJE FINAL */  
.final {  
  font-size: 18px;  
  font-weight: bold;  
  color: #ff4d6d;  
}  
</style>  
</head>  
  
<body>  
  
<audio id="music" loop>  
  <source src="https://cdn.pixabay.com/audio/2023/03/02/audio_8f4b36cc73.mp3" type="audio/mpeg">  
</audio>  
  
<div class="card">  
  <h1>💖 Tengo algo que decirte</h1>  
  
  <p class="msg">Desde el primer día… algo en ti me atrapó ✨</p>  
  <p class="msg">Sin buscarlo, te volviste especial 💭</p>  
  <p class="msg">Cada mensaje tuyo me calma 💌</p>  
  <p class="msg">Cada sonrisa tuya me enreda más 💕</p>  
  <p class="msg">Desde el 8 de diciembre lo sentí…</p>  
  <p class="msg">Y el 20 entendí que eras tú 🫶</p>  
  
  <p class="msg final">  
    Hoy cumplimos un mes y solo quiero que sepas que<br>  
    eres mi hechizo favorito ❤️  
  </p>  
  
  <button id="btn">Toca aquí ✨</button>  
</div>  
  
<script>  
const music = document.getElementById("music");  
const messages = document.querySelectorAll(".msg");  
const btn = document.getElementById("btn");  
let index = 0;  
let musicStarted = false;  
  
btn.addEventListener("click", () => {  
  if (!musicStarted) {  
    music.play();  
    musicStarted = true;  
  }  
  
  if (index < messages.length) {  
    messages[index].style.display = "block";  
    index++;  
  
    if (index === messages.length) {  
      btn.innerHTML = "❤️ Siempre tú ❤️";  
    }  
  }  
});  
  
// corazones infinitos  
setInterval(() => {  
  const heart = document.createElement("div");  
  heart.className = "heart";  
  heart.innerHTML = "❤️";  
  heart.style.left = Math.random() * 100 + "vw";  
  heart.style.fontSize = Math.random() * 25 + 15 + "px";  
  heart.style.animationDuration = (Math.random() * 3 + 4) + "s";  
  document.body.appendChild(heart);  
  
  setTimeout(() => heart.remove(), 7000);  
}, 400);  
</script>  
  
</body>  
</html>  
