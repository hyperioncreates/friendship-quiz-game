# friendship-quiz-game
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Friendship Quest</title>
  <style>
    body {
      margin: 0;
      font-family: 'Press Start 2P', monospace;
      background: #0f1220;
      color: #fff;
      overflow: hidden;
    }
    .screen {
      display: none;
      width: 100vw;
      height: 100vh;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      text-align: center;
      padding: 20px;
    }
    .active { display: flex; }

    button {
      padding: 12px 20px;
      background: #ffcc00;
      border: none;
      font-size: 14px;
      cursor: pointer;
      border-radius: 6px;
      margin-top: 15px;
    }

    input {
      padding: 10px;
      font-size: 14px;
      max-width: 200px;
      text-align: center;
    }

    .character {
      position: absolute;
      width: 40px;
      height: 40px;
      background: #00e5ff;
      border-radius: 50%;
      animation: float 4s infinite ease-in-out;
    }

    @keyframes float {
      0% { transform: translate(0, 0); }
      50% { transform: translate(30px, -20px); }
      100% { transform: translate(0, 0); }
    }

    .options button {
      display: block;
      width: 100%;
      max-width: 300px;
      margin: 10px auto;
    }

    .dragon {
      position: absolute;
      width: 60px;
      height: 60px;
      background: red;
      border-radius: 50%;
      top: 40%;
      left: 10%;
      animation: dragonMove 2s infinite alternate;
      cursor: pointer;
    }

    @keyframes dragonMove {
      from { left: 10%; }
      to { left: 70%; }
    }

    .dialog {
      background: rgba(0,0,0,0.8);
      padding: 15px;
      border-radius: 10px;
      margin-top: 20px;
    }
  </style>
</head>
<body>

<div class="character"></div>

<div id="welcome" class="screen active">
  <h2>Friendship Quest</h2>
  <button onclick="goToName()">Press here to continue</button>
</div>

<div id="nameScreen" class="screen">
  <h3>Enter your name</h3>
  <input id="playerName" maxlength="15" placeholder="Max 15 chars" />
  <button onclick="startGame()">Start</button>
</div>

<div id="game" class="screen">
  <h3 id="levelTitle"></h3>
  <p id="story"></p>
  <p id="question"></p>
  <div class="options" id="options"></div>
  <div id="dialog" class="dialog" style="display:none"></div>
</div>

<div id="boss" class="screen">
  <h3>Boss Fight!</h3>
  <p>Tap the dragon 6 times to proceed</p>
  <div id="dragon" class="dragon"></div>
</div>

<div id="end" class="screen">
  <h2>🎉 Congratulations 🎉</h2>
  <p id="score"></p>
  <button onclick="openReward()">Open Treasure Chest</button>
</div>

<script>
  let currentLevel = 0;
  let tries = 0;
  let points = 0;
  let dragonHits = 0;

  const bossLevels = [1, 4, 8]; // level index (2,5,9)

  const levels = [
    {
      story: "Every friendship begins with a hello.",
      question: "My best friend's favorite word is ____",
      options: ["Smile", "Pizza", "Bro"],
      answer: 2,
      info: "Sometimes small habits define friendships."
    },
    // 👉 Add / edit up to 10 levels here
  ];

  while (levels.length < 10) {
    levels.push({
      story: `Story part ${levels.length + 1}`,
      question: `Question ${levels.length + 1}?`,
      options: ["Option A", "Option B", "Option C"],
      answer: 0,
      info: "Custom info here"
    });
  }

  function goToName() {
    show('nameScreen');
  }

  function startGame() {
    const name = document.getElementById('playerName').value;
    if (!name) return alert('Enter name');
    show('game');
    loadLevel();
  }

  function loadLevel() {
    tries = 0;
    const lvl = levels[currentLevel];
    document.getElementById('levelTitle').innerText = `Level ${currentLevel + 1}`;
    document.getElementById('story').innerText = lvl.story;
    document.getElementById('question').innerText = lvl.question;
    const optDiv = document.getElementById('options');
    optDiv.innerHTML = '';

    lvl.options.forEach((opt, i) => {
      const btn = document.createElement('button');
      btn.innerText = opt;
      btn.onclick = () => checkAnswer(i);
      optDiv.appendChild(btn);
    });
  }

  function checkAnswer(i) {
    const lvl = levels[currentLevel];
    if (i === lvl.answer) {
      points += 5;
      document.getElementById('dialog').style.display = 'block';
      document.getElementById('dialog').innerText = lvl.info;
      setTimeout(nextLevel, 2000);
    } else {
      tries++;
      if (tries >= 3 && bossLevels.includes(currentLevel)) {
        startBoss();
      } else {
        alert('Wrong! Try again');
      }
    }
  }

  function nextLevel() {
    document.getElementById('dialog').style.display = 'none';
    currentLevel++;
    if (currentLevel >= levels.length) {
      endGame();
    } else {
      loadLevel();
    }
  }

  function startBoss() {
    show('boss');
    dragonHits = 0;
    document.getElementById('dragon').onclick = () => {
      dragonHits++;
      if (dragonHits >= 6) {
        show('game');
        nextLevel();
      }
    };
  }

  function endGame() {
    show('end');
    document.getElementById('score').innerText = `Total Points: ${points}`;
  }

  function openReward() {
    alert('Replace this with your reward image 🎁');
  }

  function show(id) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
  }
</script>

</body>
</html>
