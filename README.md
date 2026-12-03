
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101a36">
<title>XV años de Astrid Nicolle</title>

<!-- Tipografías elegantes y cursivas -->
<link href="https://fonts.googleapis.com/css2?family=Allura&family=Cormorant+Garamond:ital,wght@0,400;0,500;1,400;1,500&display=swap" rel="stylesheet">

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: 'Cormorant Garamond', serif;
  color: white;
  text-align: center;
  background: radial-gradient(
    ellipse at top,
    #31436b,
    #182646 55%,
    #0b1228
  );
  overflow-x: hidden;
}

.card {
  width: 92%;
  max-width: 700px;
  margin: 35px auto;
  padding: 45px 22px;
  border: 1px solid #dce3ef;
  border-radius: 22px;
  background: #ffffff12;
  box-shadow: 0 15px 50px #0007;
  position: relative;
  z-index: 1;
}

.kicker {
  letter-spacing: 4px;
  font: 12px Arial, sans-serif;
  color: #dce3ef;
}

h1 {
  font-family: 'Allura', cursive;
  font-size: clamp(58px, 12vw, 90px);
  font-weight: normal;
  margin: 15px 0 5px;
  line-height: 1.1;
  color: #ffffff;
  text-shadow: 0 3px 18px #0006;
}

.subtitle {
  font-family: 'Cormorant Garamond', serif;
  font-size: 23px;
  font-style: italic;
  color: #e0e7f2;
}

.line {
  width: 110px;
  height: 1px;
  background: #dce3ef;
  margin: 25px auto;
}

.intro {
  font-family: 'Cormorant Garamond', serif;
  font-style: italic;
  font-size: 23px;
  line-height: 1.6;
}

.date {
  font-family: 'Allura', cursive;
  font-size: 48px;
  margin: 20px 0 10px;
}

.details {
  display: none;
  margin-top: 30px;
}

.details.show {
  display: block;
  animation: appear .7s ease;
}

.event {
  padding: 20px;
  margin: 15px 0;
  border: 1px solid #dce3ef66;
  border-radius: 15px;
  background: #07112788;
}

.event h2 {
  font-family: 'Cormorant Garamond', serif;
  font-style: italic;
  font-size: 27px;
  font-weight: normal;
}

.event p {
  font-family: 'Cormorant Garamond', serif;
  font-size: 19px;
  line-height: 1.6;
  color: #e5eaf3;
}

.btn {
  display: inline-block;
  padding: 13px 22px;
  margin: 10px 5px;
  border-radius: 30px;
  border: 1px solid #dce3ef;
  background: linear-gradient(135deg, #eef2f8, #aebbd0);
  color: #17213a;
  text-decoration: none;
  font: bold 13px Arial, sans-serif;
  cursor: pointer;
  transition: transform .2s, box-shadow .2s;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 22px #0005;
}

.btn.secondary {
  background: transparent;
  color: white;
}

.note {
  font-family: 'Cormorant Garamond', serif;
  font-size: 20px;
  font-style: italic;
  line-height: 1.7;
  color: #e3e9f4;
}

.footer {
  margin-top: 28px;
  color: #bfcadd;
  font: 12px Arial, sans-serif;
  letter-spacing: 2px;
}

/* Flores cayendo */
.petal {
  position: fixed;
  top: -10%;
  color: #e7edf8;
  opacity: .7;
  pointer-events: none;
  animation: fall 15s linear infinite;
  z-index: 0;
}

.p1 { left: 10%; animation-delay: -3s; }
.p2 { left: 30%; animation-delay: -8s; }
.p3 { left: 55%; animation-delay: -5s; }
.p4 { left: 75%; animation-delay: -11s; }
.p5 { left: 90%; animation-delay: -2s; }

@keyframes fall {
  to {
    transform: translateY(115vh) rotate(360deg);
  }
}

/* Destellos plateados */
.sparkle {
  position: fixed;
  color: white;
  animation: shine 3s infinite;
  pointer-events: none;
}

.s1 { top: 15%; left: 12%; }
.s2 { top: 35%; right: 10%; animation-delay: 1s; }
.s3 { bottom: 15%; left: 8%; animation-delay: 2s; }

@keyframes shine {
  0%, 100% {
    opacity: .15;
    transform: scale(.7);
  }
  50% {
    opacity: 1;
    transform: scale(1.4);
  }
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation: none !important;
  }
}
</style>
</head>

<body>

<!-- Flores -->
<div class="petal p1">✿</div>
<div class="petal p2">❀</div>
<div class="petal p3">✧</div>
<div class="petal p4">✿</div>
<div class="petal p5">❀</div>

<!-- Destellos -->
<div class="sparkle s1">✧</div>
<div class="sparkle s2">✦</div>
<div class="sparkle s3">✧</div>

<main class="card">

  <div class="kicker">UNA NOCHE PARA RECORDAR</div>

  <div class="line"></div>

  <div class="subtitle">
    Con la bendición de Dios y el amor de mis padres
  </div>

  <h1>Astrid Nicolle</h1>

  <div class="subtitle">Toledo Cruz</div>

  <div class="line"></div>

  <p class="intro">
    Tengo el honor de invitarte a celebrar conmigo
    una noche muy especial: mis
  </p>

  <div class="date">XV años</div>

  <div class="subtitle">
    Sábado 19 de diciembre de 2026
  </div>

  <p class="note">
    Mis padres<br>
    <strong>Balbino Toledo y Margoth Cruz</strong>
  </p>

  <button class="btn" id="openBtn" onclick="toggleDetails()">
    Abrir invitación ✨
  </button>

  <div class="details" id="details">

    <div class="event">
      <h2>⛪ Ceremonia religiosa</h2>
      <p><strong>5:00 p. m.</strong></p>
      <p>Parroquia Santa Lucía de Juayúa</p>

      <a class="btn secondary"
      href="https://www.google.com/maps/search/?api=1&query=Parroquia+Santa+Lucia+Juayua+El+Salvador"
      target="_blank" rel="noopener">
        Ver ubicación de la iglesia
      </a>
    </div>

    <div class="event">
      <h2>✧ Recepción</h2>
      <p>Después de la ceremonia religiosa</p>
      <p><strong>Casa Comunal de Juayúa</strong></p>

      <a class="btn secondary"
      href="https://maps.app.goo.gl/N6LYXBUkLYK4ocKw7?g_st=ic"
      target="_blank" rel="noopener">
        Ver ubicación de la fiesta
      </a>
    </div>

    <div class="event">
      <h2>Detalles especiales</h2>
      <p>
        Invitación válida para <strong>2 personas</strong>.
      </p>
      <p>🎁 Regalo de sobre</p>
      <p>Será una alegría contar con tu presencia.</p>
    </div>

    <a class="btn"
    href="https://wa.me/50370388336?text=Hola%2C%20confirmo%20mi%20asistencia%20a%20los%20XV%20a%C3%B1os%20de%20Astrid%20Nicolle%20Toledo%20Cruz.%20Muchas%20gracias%20por%20la%20invitaci%C3%B3n."
    target="_blank" rel="noopener">
      Confirmar asistencia por WhatsApp
    </a>

  </div>

  <div class="footer">
    CON CARIÑO, ASTRID NICOLLE
  </div>

</main>

<script>
function toggleDetails() {
  const details = document.getElementById("details");
  const btn = document.getElementById("openBtn");

  details.classList.toggle("show");

  if (details.classList.contains("show")) {
    btn.textContent = "Cerrar invitación";
  } else {
    btn.textContent = "Abrir invitación ✨";
  }
}
</script>

</body>
</html>
