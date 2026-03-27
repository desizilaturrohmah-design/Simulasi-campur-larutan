# Simulasi-campur-larutan
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Simulasi Campur Larutan</title>

  <style>
    body {
      font-family: Arial;
      text-align: center;
      background: linear-gradient(to right, #4facfe, #00f2fe);
      color: white;
    }

    h1 {
      margin-top: 20px;
    }

    .box {
      background: rgba(255,255,255,0.15);
      padding: 25px;
      border-radius: 20px;
      width: 320px;
      margin: auto;
      margin-top: 30px;
      box-shadow: 0 10px 20px rgba(0,0,0,0.2);
    }

    select, button {
      padding: 10px;
      margin: 10px;
      border-radius: 10px;
      border: none;
      font-size: 15px;
      width: 80%;
    }

    button {
      background: #ff7eb3;
      color: white;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background: #ff4f91;
      transform: scale(1.05);
    }

    .hasil {
      margin-top: 20px;
      padding: 15px;
      border-radius: 15px;
      font-size: 16px;
      transition: 0.5s;
    }
  </style>
</head>

<body>

<h1>🧪 Simulasi Campur Larutan</h1>
<p>Pilih dua larutan untuk melihat hasil reaksinya</p>

<div class="box">

  <h3>Larutan A</h3>
  <select id="A">
    <option value="asam">Asam (HCl)</option>
    <option value="basa">Basa (NaOH)</option>
    <option value="netral">Netral (Air)</option>
  </select>

  <h3>Larutan B</h3>
  <select id="B">
    <option value="asam">Asam (CH3COOH)</option>
    <option value="basa">Basa (NH3)</option>
    <option value="netral">Netral (Air)</option>
  </select>

  <button onclick="campur()">🔬 Campur Larutan</button>

  <div id="output" class="hasil"></div>

</div>

<script>
function campur() {
  let A = document.getElementById("A").value;
  let B = document.getElementById("B").value;
  let hasil = document.getElementById("output");

  if ((A === "asam" && B === "basa") || (A === "basa" && B === "asam")) {
    hasil.innerHTML = "⚖️ NETRAL (pH ≈ 7)<br>Indikator: Hijau<br>Terjadi reaksi netralisasi (asam + basa → garam + air)";
    hasil.style.background = "#2ecc71";
  } 
  else if (A === "asam" && B === "asam") {
    hasil.innerHTML = "🔴 ASAM (pH < 7)<br>Indikator: Merah<br>Larutan menjadi semakin asam";
    hasil.style.background = "#e74c3c";
  } 
  else if (A === "basa" && B === "basa") {
    hasil.innerHTML = "🔵 BASA (pH > 7)<br>Indikator: Biru<br>Larutan menjadi semakin basa";
    hasil.style.background = "#3498db";
  } 
  else {
    hasil.innerHTML = "💧 NETRAL (pH = 7)<br>Indikator: Hijau<br>Tidak ada perubahan signifikan";
    hasil.style.background = "#2ecc71";
  }
}
</script>

<hr>

<p><b>Dibuat oleh: Desi Zilatul Rohma</b></p>

</body>
</html>
