# Bluelockrivalsisagivskaiser1
Jogo de blue lock onde ness e kaiser enfretam kurona e isagi
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Blue Lock: Kaiser Impact</title>
    <style>
        /* RESET PARA TELA CHEIA */
        * { box-sizing: border-box; }
        body, html { 
            margin: 0; padding: 0; width: 100%; height: 100%; 
            overflow: hidden; background: #000; 
            font-family: 'Arial Black', sans-serif; touch-action: none;
        }

        /* BOTÃO DE ENTRAR EM TELA CHEIA */
        #fullscreen-btn {
            position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
            z-index: 100; padding: 20px 40px; background: #00f2ff;
            color: #000; border: none; border-radius: 50px; font-weight: bold;
            font-size: 18px; cursor: pointer; box-shadow: 0 0 20px #00f2ff;
        }

        #game-container { width: 100%; height: 100%; display: none; position: relative; }

        canvas { display: block; width: 100%; height: 100%; background: #051005; }
        
        /* HUD */
        #hud { 
            position: absolute; top: 10px; width: 100%; 
            display: flex; justify-content: center; gap: 20px; 
            z-index: 10; pointer-events: none; 
        }
        .score-box { background: rgba(0,0,0,0.8); padding: 5px 15px; border: 2px solid #00f2ff; color: white; border-radius: 5px; font-size: 12px; }
        .ego-container { width: 150px; height: 10px; background: #222; border: 1px solid #fff; margin-top: 5px; }
        #ego-fill { width: 0%; height: 100%; background: #00f2ff; box-shadow: 0 0 10px #00f2ff; }

        /* CONTROLES */
        .ctrl { position: absolute; z-index: 20; }
        #joy-bg { bottom: 30px; left: 30px; width: 100px; height: 100px; background: rgba(255,255,255,0.1); border-radius: 50%; border: 2px solid #00f2ff; }
        #joy-stick { position: absolute; width: 40px; height: 40px; background: #00f2ff; border-radius: 50%; left: 28px; top: 28px; }
        
        #btn-grid { bottom: 20px; right: 20px; display: grid; grid-template-columns: 70px 70px; gap: 10px; }
        .btn { width: 70px; height: 70px; background: rgba(0,0,0,0.8); border: 2px solid #00f2ff; border-radius: 50%; color: #00f2ff; display: flex; align-items: center; justify-content: center; font-size: 9px; font-weight: bold; text-align: center; }
        .btn-special { grid-column: span 2; width: 150px; height: 45px; border-radius: 20px; font-size: 12px; opacity: 0.2; }
        .ready { opacity: 1; background: rgba(0, 242, 255, 0.4); box-shadow: 0 0 20px #00f2ff; color: #fff; }
    </style>
</head>
<body>

<button id="fullscreen-btn">ENTRAR EM CAMPO</button>

<div id="game-container">
    <div id="hud">
        <div class="score-box">KAISER <span id="p-score">0</span></div>
        <div class="ego-container"><div id="ego-fill"></div></div>
        <div class="score-box">ISAGI <span id="e-score">0</span></div>
    </div>

    <canvas id="game"></canvas>

    <div class="ctrl" id="joy-bg"><div id="joy-stick"></div></div>
    <div class="ctrl" id="btn-grid">
        <div class="btn" id="btn-pass">PASSE</div>
        <div class="btn" id="btn-shoot">CHUTE</div>
        <div class="btn" id="btn-dash">DASH</div>
        <div class="btn" id="btn-steal">ROUBAR</div>
        <div class="btn btn-special" id="btn-impact">KAISER IMPACT</div>
    </div>
</div>

<script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
const stick = document.getElementById('joy-stick');
const fsBtn = document.getElementById('fullscreen-btn');
const container = document.getElementById('game-container');

// TELA CHEIA E REDIMENSIONAMENTO
fsBtn.onclick = () => {
    if (document.documentElement.requestFullscreen) {
        document.documentElement.requestFullscreen();
    }
    fsBtn.style.display = 'none';
    container.style.display = 'block';
    resize();
};

function resize() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
}
window.onresize = resize;

// ESTADO DO JOGO
const WORLD_W = 3500;
let cameraX = 0, scores = {p:0, e:0}, joy = {x:0, y:0};
let shake = 0; // Efeito de tremor

const kaiser = { x: 300, y: 200, ego: 0, speed: 6, name: "KAISER", color: "#D4AF37", msg: "" };
const ness = { x: 600, y: 300, speed: 6.2, name: "NESS", color: "#4B0082", msg: "" };
const isagi = { x: 3000, y: 200, speed: 5.8, name: "ISAGI", color: "#1a1a3a", msg: "" };
const kurona = { x: 2800, y: 400, speed: 7.5, name: "KURONA", color: "#f00" };
const ball = { x: 1750, y: 300, vx: 0, vy: 0, owner: null };

// JOYSTICK MOBILE
const joyBg = document.getElementById('joy-bg');
joyBg.ontouchmove = (e) => {
    e.preventDefault();
    let t = e.touches[0], r = joyBg.getBoundingClientRect();
    let dx = t.clientX - (r.left + 50), dy = t.clientY - (r.top + 50);
    let d = Math.min(Math.hypot(dx, dy), 40);
    let ang = Math.atan2(dy, dx);
    joy.x = Math.cos(ang) * (d/40); joy.y = Math.sin(ang) * (d/40);
    stick.style.transform = `translate(${Math.cos(ang)*d}px, ${Math.sin(ang)*d}px)`;
};
joyBg.ontouchend = () => { joy.x = 0; joy.y = 0; stick.style.transform = 'none'; };

// AÇÕES DOS BOTÕES
document.getElementById('btn-pass').ontouchstart = () => {
    if(ball.owner === kaiser) { 
        ball.owner = ness; kaiser.msg = "Toma Kay!"; 
        setTimeout(()=>kaiser.msg="", 1000); 
    }
};
document.getElementById('btn-shoot').ontouchstart = () => {
    if(ball.owner === kaiser) { ball.owner = null; ball.vx = 40; ball.vy = (Math.random()-0.5)*15; }
};
document.getElementById('btn-impact').ontouchstart = () => {
    if(ball.owner === kaiser && kaiser.ego >= 100) { 
        ball.owner = null; ball.vx = 90; kaiser.ego = 0; 
        shake = 30; // Ativa o tremor forte
    }
};
document.getElementById('btn-steal').ontouchstart = () => {
    if(Math.hypot(kaiser.x - ball.x, kaiser.y - ball.y) < 100) ball.owner = kaiser;
};
document.getElementById('btn-dash').ontouchstart = () => { if(kaiser.ego > 5) { kaiser.speed = 12; kaiser.ego -= 5; } };
document.getElementById('btn-dash').ontouchend = () => kaiser.speed = 6;

// LÓGICA
function move(ent, tx, ty, spd) {
    let dx = tx - ent.x, dy = ty - ent.y, d = Math.hypot(dx, dy);
    if (d > 5) { ent.x += (dx/d)*spd; ent.y += (dy/d)*spd; }
    ent.y = Math.max(50, Math.min(canvas.height - 50, ent.y));
}

function update() {
    kaiser.x += joy.x * kaiser.speed; kaiser.y += joy.y * kaiser.speed;
    kaiser.x = Math.max(50, Math.min(WORLD_W - 50, kaiser.x));

    // NESS: Busca a bola do Isagi e grita
    if (ball.owner === isagi) {
        move(ness, isagi.x, isagi.y, ness.speed + 1);
        ness.msg = "DEVOLVE FDP!";
        if(Math.hypot(ness.x - ball.x, ness.y - ball.y) < 50) { ball.owner = ness; ness.msg = "PEGUEI!"; }
    } else if (ball.owner === ness) {
        move(ness, kaiser.x, kaiser.y, ness.speed);
        if(Math.hypot(ness.x - kaiser.x, ness.y - kaiser.y) < 80) { 
            ball.owner = kaiser; ness.msg = "Toma José!"; 
            setTimeout(()=>ness.msg="", 1000);
        }
    } else {
        move(ness, ball.owner === kaiser ? kaiser.x + 120 : ball.x, ball.y, ness.speed);
    }

    // ISAGI & KURONA
    if (ball.owner === isagi) {
        move(isagi, 50, canvas.height/2, isagi.speed);
        if(isagi.x < 500) { ball.owner = null; ball.vx = -35; }
    } else {
        move(isagi, ball.x, ball.y, isagi.speed);
    }
    move(kurona, isagi.x - 120, isagi.y + 60, kurona.speed);

    // BOLA
    if (ball.owner) {
        ball.x = ball.owner.x + (ball.owner === kaiser || ball.owner === ness ? 35 : -35);
        ball.y = ball.owner.y + 20;
        if(ball.owner === kaiser) kaiser.ego = Math.min(100, kaiser.ego + 0.3);
    } else {
        ball.x += ball.vx; ball.vx *= 0.98;
        if(Math.hypot(isagi.x-ball.x, isagi.y-ball.y) < 45) ball.owner = isagi;
        if(Math.hypot(ness.x-ball.x, ness.y-ball.y) < 45) ball.owner = ness;
    }

    // CAMERA E PLACAR
    cameraX += (kaiser.x - canvas.width/2 - cameraX) * 0.1;
    cameraX = Math.max(0, Math.min(WORLD_W - canvas.width, cameraX));

    if(ball.x > WORLD_W - 60) { scores.p++; reset(); }
    if(ball.x < 60) { scores.e++; reset(); }

    if(shake > 0) shake *= 0.9; // Diminui o tremor gradualmente

    document.getElementById('ego-fill').style.width = kaiser.ego + '%';
    document.getElementById('btn-impact').className = kaiser.ego >= 100 ? "btn btn-special ready" : "btn btn-special";
    document.getElementById('p-score').innerText = scores.p;
    document.getElementById('e-score').innerText = scores.e;
}

function reset() {
    ball.x = WORLD_W/2; ball.vx = 0; ball.owner = null; kaiser.ego = 0;
    kaiser.x = 200; isagi.x = 3200;
}

function drawChar(e) {
    let x = e.x - cameraX;
    ctx.fillStyle = "#111"; ctx.fillRect(x - 20, e.y, 40, 50); // Uniforme
    ctx.fillStyle = e.color; ctx.fillRect(x - 20, e.y - 20, 40, 20); // Cabelo
    ctx.fillStyle = "#fff"; ctx.font = "bold 12px Arial"; ctx.fillText(e.name, x - 20, e.y - 25);
    if(e.msg) {
        ctx.fillStyle = "#fff"; ctx.fillRect(x - 30, e.y - 70, 100, 25);
        ctx.fillStyle = "#000"; ctx.fillText(e.msg, x - 25, e.y - 52);
    }
}

function draw() {
    ctx.save();
    if(shake > 1) ctx.translate(Math.random()*shake - shake/2, Math.random()*shake - shake/2);
    
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    // GRAMADO
    ctx.strokeStyle = "rgba(0, 242, 255, 0.1)";
    for(let i=0; i<WORLD_W; i+=250) ctx.strokeRect(i-cameraX, 0, 250, canvas.height);
    
    // GOLS
    ctx.fillStyle = "#00f2ff"; ctx.fillRect(WORLD_W-20-cameraX, canvas.height/2-100, 20, 200);
    ctx.fillStyle = "#f00"; ctx.fillRect(0-cameraX, canvas.height/2-100, 20, 200);
    
    [kaiser, ness, isagi, kurona].forEach(drawChar);
    ctx.fillStyle = "#fff"; ctx.beginPath(); ctx.arc(ball.x-cameraX, ball.y, 12, 0, Math.PI*2); ctx.fill();
    
    ctx.restore();
}

function loop() { update(); draw(); requestAnimationFrame(loop); }
loop();
</script>
</body>
</html>
