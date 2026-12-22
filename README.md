# hahaha

<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GALACTIC STRIKE</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="game">
  <h1>🚀 GALACTIC STRIKE</h1>
  <div class="hud">
    <span>SCORE: <b id="score">0</b></span>
    <span>HP: <b id="hp">100</b></span>
    <span>STAGE: <b id="stage">1</b></span>
  </div>
  <canvas id="game" width="800" height="700"></canvas>
  <div class="buttons">
    <button id="start">START</button>
    <button id="pause">PAUSE</button>
  </div>
  <div class="mobile">
    <button id="left">◀</button>
    <button id="fire">🔥 FIRE</button>
    <button id="right">▶</button>
  </div>
  <p>← → 移動　SPACE 攻撃　SHIFT シールド</p>
  <p id="message">STARTを押してゲーム開始！</p>
</div>
<script src="game.js"></script>
</body>
</html>
