# Marcel_137
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kartu Lebaran 2026 - Marcel</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Poppins', sans-serif;
}

body {
  height: 100vh;
  background: linear-gradient(135deg, #14532d, #052e16);
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  color: #fff;
}

/* PARTIKEL */
.particle {
  position: absolute;
  width: 4px;
  height: 4px;
  background: rgba(255,255,255,0.6);
  border-radius: 50%;
  animation: float 6s infinite ease-in-out;
}

@keyframes float {
  0% { transform: translateY(0); opacity: 0.3; }
  100% { transform: translateY(-90vh); opacity: 0; }
}

/* CARD */
.card {
  width: 360px;
  padding: 26px;
  background: rgba(255,255,255,0.08);
  backdrop-filter: blur(12px);
  border-radius: 22px;
  text-align: center;
  box-shadow: 0 0 35px rgba(0,0,0,0.6);
  animation: fadeUp 1.2s ease;
  z-index: 10;
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  font-size: 22px;
  margin-top: 10px;
}

.year {
  font-size: 13px;
  opacity: 0.85;
  margin-bottom: 14px;
}

.message {
  font-size: 14px;
  line-height: 1.7;
}

.from {
  margin-top: 16px;
  font-size: 13px;
  opacity: 0.9;
}

/* GIF */
.gif {
  width: 120px;
  margin: 10px auto;
  border-radius: 12px;
}

/* BUTTON */
.btn {
  margin-top: 12px;
  padding: 10px;
  width: 100%;
  border: none;
  border-radius: 20px;
  background: #22c55e;
  color: #052e16;
  font-weight: 600;
  cursor: pointer;
  transition: 0.3s;
}

.btn:hover {
  background: #4ade80;
  transform: scale(1.05);
}
</style>
</head>

<body>

<div class="card">
  <img class="gif" src="https://media.giphy.com/media/26BRuo6sLetdllPAQ/giphy.gif" alt="Lebaran">

  <h1>Selamat Hari Raya Idul Fitri</h1>
  <div class="year">Lebaran 2026 • 1447 H</div>

  <div class="message">
    Selamat merayakan Hari Raya Idul Fitri.
    Semoga hari yang penuh makna ini membawa
    kedamaian, kebahagiaan, dan kehangatan
    bersama orang-orang tercinta.
  </div>

  <div class="from">
    Salam hangat,<br>
    <b>Marcel</b>
  </div>

  <button class="btn" onclick="shareWA()">📲 Share ke WhatsApp</button>
  <button class="btn" onclick="copyLink()">🔗 Copy Link</button>
</div>

<script>
/* ===== USERNAME GITHUB ===== */
const USERNAME = "marcelpakpahan"; // GANTI USERNAME GITHUB KAMU
const REPO = "kartu-lebaran-2026";

/* LINK OTOMATIS */
const LINK_KARTU = `https://${USERNAME}.github.io/${REPO}/`;

/* PARTIKEL */
for (let i = 0; i < 40; i++) {
  const p = document.createElement("div");
  p.className = "particle";
  p.style.left = Math.random() * 100 + "vw";
  p.style.bottom = Math.random() * 100 + "vh";
  p.style.animationDuration = (4 + Math.random() * 4) + "s";
  document.body.appendChild(p);
}

/* SHARE WA */
function shareWA() {
  const text = encodeURIComponent(
    "Selamat Hari Raya Idul Fitri 🌙\n\n" +
    "Salam hangat dari Marcel 🤍\n\n" +
    LINK_KARTU
  );
  window.open(`https://wa.me/?text=${text}`, "_blank");
}

/* COPY LINK */
function copyLink() {
  navigator.clipboard.writeText(LINK_KARTU);
  alert("Link kartu berhasil disalin!\n\n" + LINK_KARTU);
}
</script>

</body>
</html>
