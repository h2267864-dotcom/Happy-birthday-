# Happy-birthday-
Happy birthday haya
Haya Birthday Story 🎉 body { margin: 0; overflow: hidden; font-family: 'Segoe UI', sans-serif; background: radial-gradient(circle at top, #0f0f1a, #000); color: white; } 

canvas { position: absolute; top: 0; left: 0; z-index: 0; }

.story-frame { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); width: 300px; height: 550px; border-radius: 25px; overflow: hidden; background: linear-gradient(180deg, rgba(0,0,0,0.4), rgba(0,0,0,0.9)); box-shadow: 0 0 40px rgba(255,255,255,0.1); z-index: 2; }

.content { text-align: center; padding: 30px 15px; }

h1 { font-size: 1.8em; animation: fadeIn 2s ease, glow 2s infinite alternate; }

p { font-size: 1em; opacity: 0; animation: fadeIn 3s forwards; animation-delay: 1s; }

@keyframes fadeIn { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

@keyframes glow { from { text-shadow: 0 0 10px #fff; } to { text-shadow: 0 0 25px #ff4da6, 0 0 40px #ff66cc; } }

.cake { font-size: 3em; margin-top: 20px; cursor: pointer; transition: transform 0.5s; }

.cake.cut { transform: scale(1.3) rotate(10deg); }

.button { margin-top: 20px; padding: 10px 20px; border-radius: 20px; border: none; background: linear-gradient(45deg, #ff4da6, #ff66cc); color: white; cursor: pointer; }

Happy Birthday Haya 🎂 

You are truly special 💖

Tap the cake 🎂

🎂

Surprise 🎁 

const canvas = document.getElementById("fireworks"); const ctx = canvas.getContext("2d"); canvas.width = window.innerWidth; canvas.height = window.innerHeight; let particles = []; function createFirework(x, y) { for (let i = 0; i { p.x += Math.cos(p.angle) * p.speed; p.y += Math.sin(p.angle) * p.speed; p.life--; ctx.beginPath(); ctx.arc(p.x, p.y, 2, 0, Math.PI * 2); ctx.fillStyle = "hsl(" + Math.random() * 360 + ",100%,60%)"; ctx.fill(); if (p.life { createFirework(Math.random() * canvas.width, Math.random() * canvas.height / 2); }, i * 300); } } canvas.addEventListener("click", (e) => { createFirework(e.clientX, e.clientY); }); function cutCake(el) { el.classList.add("cut"); launchFireworks(); } animate(); 
