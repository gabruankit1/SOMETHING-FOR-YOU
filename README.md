# SOMETHING-FOR-YOU
SOMETHING FROM (. SHARUKH KHAN , PIPLI NAAK)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Birthday 💖</title>

<style>
body {
  margin: 0;
  font-family: 'Comic Sans MS', cursive;
  background: linear-gradient(to bottom, #ffd6e8, #e6f0ff);
  text-align: center;
  overflow-x: hidden;
}

/* Floating Hearts */
.heart {
  position: fixed;
  bottom: -10px;
  font-size: 20px;
  animation: float 6s linear infinite;
  color: #ff80bf;
}

@keyframes float {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(-100vh); opacity: 0; }
}

h1 {
  color: #ff4da6;
  margin-top: 30px;
}

.card {
  background: white;
  margin: 20px auto;
  padding: 20px;
  border-radius: 20px;
  width: 85%;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

img {
  width: 200px;
  border-radius: 15px;
  margin: 10px 0;
}

button {
  background: #ff80bf;
  border: none;
  padding: 12px 20px;
  border-radius: 20px;
  color: white;
  cursor: pointer;
}

.hidden {
  display: none;
}
</style>
</head>

<body>

<h1>Happy Birthday 🎂💖</h1>

<div class="card">
  <p>Hey… Chotu Badmosh 😌🐱<br><br>
  Happy Birthday 💖🌷  
  You deserve all the happiness in the world 🌸
  </p>
</div>

<div class="card">
  <img src="IMG_20260407_053247.jpg">
</div>

<div class="card">
  <p>
  "Some friendships are not perfect, but they are real, and that’s what makes them beautiful." 🌸  
  </p>

  <p>
  "No matter what happens, true friends always find their way back to each other." 💫  
  </p>

  <p>
  "Thank you for being a part of my life and for all the smiles." 💖  
  </p>
</div>

<div class="card">
  <button onclick="showMsg()">Click for Surprise 💌</button>
  <p id="msg" class="hidden">
  I’m really sorry if I hurt you…  
  But I truly value our friendship 💖  
  </p>
</div>

<script>
function showMsg() {
  document.getElementById("msg").style.display = "block";
}

/* Hearts generator */
setInterval(() => {
  let heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = "💖";
  heart.style.left = Math.random() * 100 + "vw";
  heart.style.fontSize = (Math.random() * 20 + 10) + "px";
  document.body.appendChild(heart);

  setTimeout(() => {
    heart.remove();
  }, 6000);
}, 300);
</script>

</body>
</html>
