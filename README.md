# Mi-primer-juegoo
<!DOCTYPE html>
<html>
<head>
  <title>Mi primer juego</title>
</head>
<body style="text-align:center; font-family:Arial;">
  <h1>Mi primer juego 🎮</h1>
  <p>Puntos: <span id="puntos">0</span></p>
  <button onclick="sumar()">Tócame</button>

  <script>
    let puntos = 0;
    function sumar() {
      puntos++;
      document.getElementById("puntos").innerText = puntos;
    }
  </script>
</body>
</html>
