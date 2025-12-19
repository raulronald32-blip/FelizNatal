
```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Feliz Natal!</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      background: url('https://i.imgur.com/8zK8Y6x.jpg') no-repeat center center fixed;
      background-size: cover;
      overflow: hidden;
      font-family: 'Arial', sans-serif;
      color: white;
      text-align: center;
}

    #chest {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      cursor: pointer;
      z-index: 2;
}

    #chest img {
      width: 200px;
}

    #chest span {
      position: absolute;
      top: 45%;
      left: 50%;
      transform: translate(-50%, -50%);
      font-size: 20px;
      font-weight: bold;
      color: red;
      background-color: white;
      padding: 5px 10px;
      border-radius: 10px;
}

    #message {
      display: none;
      position: absolute;
      top: 60%;
      left: 50%;
      transform: translate(-50%, -50%);
      font-size: 24px;
      background-color: rgba(0,0,0,0.6);
      padding: 20px;
      border-radius: 15px;
      max-width: 80%;
}

    canvas {
      position: fixed;
      top: 0;
      left: 0;
      z-index: 1;
      pointer-events: none;
}
  </style>
</head>
<body>
  <div id="chest" onclick="startFireworks()">
    <img src="https://i.imgur.com/1z5XgkF.png" alt="Baú de Natal" />
    <span>Click aqui</span>
  </div>

  <canvas id="fireworks"></canvas>

  <div id="message">
    Raul Ronald está lhe desejando um <strong>Feliz Natal</strong> e que te abençoe. <br/>
    Me desculpe pelas vezes que lhe tratei mal e que falhei em nossa amizade pois sou humano e não perfeito. <br/>
    Próximo ano desejo recomeçar tudo com o pé direito, tchau.!!!
  </div>

  <script src="https://cdn.jsdelivr.net/npm/fireworks-js@2.10.0/dist/index.umd.js"></script>
  <script>
    const chest = document.getElementById('chest');
    const message = document.getElementById('message');
    const canvas = document.getElementById('fireworks');

    const fireworks = new Fireworks.default(canvas, {
      rocketsPoint: 50,
      hue: { min: 0, max: 360},
      delay: { min: 15, max: 30},
      speed: 2,
      acceleration: 1.05,
      friction: 0.95,
      gravity: 1.5,
      particles: 100,
      trace: 3,
      explosion: 5,
      autoresize: true,
});

    function startFireworks() {
      chest.style.display = 'none';
      fireworks.start();
      setTimeout(() => {
        fireworks.stop();
        message.style.display = 'block';
}, 5000);
}
  </script>
</body>
</html>
```

 
