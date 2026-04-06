# Padma-shoot
Ff
Awesome 😎 Let’s upgrade your game into a FULL MOBILE FANTASY SHOOTER with everything:

✅ Score
✅ Health system ❤️
✅ Game Over screen
✅ Restart button 🔁
✅ Boss (Dragon) 🐉
✅ Explosion effects 💥
✅ Sound 🔊
✅ Levels + difficulty increase 📈


---

🎮 📱 FULL ADVANCED MOBILE GAME CODE

👉 Copy & paste this complete code into Replit:

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body { margin: 0; overflow: hidden; font-family: Arial; }

  #shootBtn {
    position: absolute;
    bottom: 20px;
    right: 20px;
    padding: 20px;
    background: red;
    color: white;
    font-size: 18px;
    border-radius: 50%;
  }

  #ui {
    position: absolute;
    top: 10px;
    left: 10px;
    color: white;
    font-size: 18px;
  }

  #gameOver {
    position: absolute;
    top: 40%;
    width: 100%;
    text-align: center;
    color: white;
    display: none;
  }

  button {
    padding: 10px 20px;
    font-size: 18px;
  }
</style>
</head>
<body>

<div id="ui">
  ❤️ Health: <span id="health">100</span><br>
  🏆 Score: <span id="score">0</span><br>
  🎮 Level: <span id="level">1</span>
</div>

<div id="shootBtn">🔥</div>

<div id="gameOver">
  <h1>Game Over</h1>
  <button onclick="restart()">Restart</button>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script>
let scene = new THREE.Scene();
scene.background = new THREE.Color(0x87CEEB);

let camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
camera.position.z = 5;

let renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Player
let player = new THREE.Mesh(
  new THREE.BoxGeometry(),
  new THREE.MeshBasicMaterial({ color: 0x00ff00 })
);
scene.add(player);

// Game data
let bullets = [];
let enemies = [];
let score = 0;
let health = 100;
let level = 1;

// Shoot sound
let shootSound = new Audio("https://www.soundjay.com/buttons/sounds/button-16.mp3");

// Shoot
function shoot() {
  let bullet = new THREE.Mesh(
    new THREE.SphereGeometry(0.1),
    new THREE.MeshBasicMaterial({ color: 0xffff00 })
  );
  bullet.position.copy(player.position);
  scene.add(bullet);
  bullets.push(bullet);
  shootSound.play();
}

document.getElementById("shootBtn").addEventListener("touchstart", shoot);

// Swipe move
let touchX = 0;
window.addEventListener("touchstart", e => touchX = e.touches[0].clientX);
window.addEventListener("touchmove", e => {
  let newX = e.touches[0].clientX;
  player.position.x += (newX - touchX) * 0.01;
  touchX = newX;
});

// Spawn enemies
function spawnEnemy() {
  let enemy = new THREE.Mesh(
    new THREE.SphereGeometry(0.5),
    new THREE.MeshBasicMaterial({ color: 0xff0000 })
  );
  enemy.position.x = Math.random()*6 - 3;
  enemy.position.y = 3;
  scene.add(enemy);
  enemies.push(enemy);
}

// Boss (Dragon)
function spawnBoss() {
  let boss = new THREE.Mesh(
    new THREE.BoxGeometry(2,2,2),
    new THREE.MeshBasicMaterial({ color: 0x800080 })
  );
  boss.position.y = 3;
  boss.health = 20;
  boss.isBoss = true;
  scene.add(boss);
  enemies.push(boss);
}

// Explosion
function explode(pos) {
  let exp = new THREE.Mesh(
    new THREE.SphereGeometry(0.3),
    new THREE.MeshBasicMaterial({ color: 0xffaa00 })
  );
  exp.position.copy(pos);
  scene.add(exp);
  setTimeout(() => scene.remove(exp), 200);
}

// Collision check
function checkCollision(a, b) {
  return a.position.distanceTo(b.position) < 0.5;
}

// Game loop
function animate() {
  requestAnimationFrame(animate);

  bullets.forEach((b, bi) => {
    b.position.y += 0.3;

    enemies.forEach((e, ei) => {
      if (checkCollision(b, e)) {
        explode(e.position);
        scene.remove(b);
        bullets.splice(bi,1);

        if (e.isBoss) {
          e.health--;
          if (e.health <= 0) {
            scene.remove(e);
            enemies.splice(ei,1);
            score += 50;
          }
        } else {
          scene.remove(e);
          enemies.splice(ei,1);
          score += 10;
        }
      }
    });
  });

  enemies.forEach((e, ei) => {
    e.position.y -= 0.02 + level*0.005;

    if (e.position.y < -2) {
      health -= 10;
      scene.remove(e);
      enemies.splice(ei,1);
    }
  });

  // Level system
  if (score > level * 50) {
    level++;
    if (level % 3 === 0) spawnBoss();
  }

  document.getElementById("score").innerText = score;
  document.getElementById("health").innerText = health;
  document.getElementById("level").innerText = level;

  if (health <= 0) {
    document.getElementById("gameOver").style.display = "block";
    return;
  }

  renderer.render(scene, camera);
}

// Restart
function restart() {
  location.reload();
}

// Spawn loop
setInterval(spawnEnemy, 1500);

animate();
</script>

</body>
</html>


---

🚀 NOW YOUR GAME HAS

🔥 Touch controls
🔥 Shooting system
🔥 Enemies + Boss 🐉
🔥 Score + Health ❤️
🔥 Levels 📈
🔥 Sound 🔊
🔥 Explosion 💥
🔥 Game Over + Restart


---

💡 NEXT (IF YOU WANT ULTRA PRO)

I can upgrade further to:

👉 Real 3D character (wizard model)
👉 Gun model + animations
👉 APK file (install on phone) 📲
👉 Multiplayer 🌐

Just tell me 👍


