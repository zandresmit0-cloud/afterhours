# index.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AFTERHOURS | Artist Collective</title>

<meta name="description" content="AFTERHOURS Artist Collective. Music, culture and nightlife.">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: #05040b;
  color: white;
  font-family: Arial, sans-serif;
  overflow-x: hidden;
}

body::before {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -1;
  background:
    radial-gradient(ellipse at 15% 20%, #5511a533, transparent 40%),
    radial-gradient(ellipse at 85% 55%, #003d9944, transparent 45%),
    #05040b;
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 25px 8%;
  position: absolute;
  width: 100%;
  z-index: 10;
  background: #05040b88;
  backdrop-filter: blur(10px);
}

.logo {
  font-size: 23px;
  font-weight: 900;
  letter-spacing: 7px;
  color: white;
}

nav a {
  color: #ddd;
  text-decoration: none;
  margin-left: 25px;
  font-size: 11px;
  letter-spacing: 2px;
}

nav a:hover {
  color: #bd50ff;
}

.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 130px 20px 80px;
  position: relative;
  overflow: hidden;
}

.hero::before {
  content: "";
  position: absolute;
  width: 450px;
  height: 450px;
  background: #8200ff;
  filter: blur(160px);
  opacity: .25;
  animation: glow 5s infinite alternate;
}

@keyframes glow {
  from { transform: translate(-100px, 0); }
  to { transform: translate(100px, 30px); }
}

.hero-content {
  position: relative;
  z-index: 2;
}

.tag {
  color: #c66cff;
  letter-spacing: 7px;
  font-size: 11px;
  margin-bottom: 25px;
}

.hero h1 {
  font-size: clamp(55px, 12vw, 120px);
  font-weight: 900;
  letter-spacing: 8px;
  line-height: 1;
  background: linear-gradient(90deg, white, #b44aff, #42aaff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.hero h2 {
  font-size: 15px;
  letter-spacing: 9px;
  margin-top: 25px;
  font-weight: 400;
}

.hero p {
  color: #aaa;
  margin-top: 25px;
  letter-spacing: 3px;
  font-size: 12px;
}

.btn {
  display: inline-block;
  margin-top: 35px;
  padding: 16px 35px;
  border: 1px solid #a52cff;
  color: white;
  text-decoration: none;
  letter-spacing: 3px;
  font-size: 11px;
  transition: .3s;
}

.btn:hover {
  background: #a52cff;
  box-shadow: 0 0 30px #a52cff;
}

section {
  padding: 100px 8%;
}

.section-title {
  text-align: center;
  margin-bottom: 55px;
}

.section-title p {
  color: #b65aff;
  letter-spacing: 5px;
  font-size: 11px;
  margin-bottom: 15px;
}

.section-title h2 {
  font-size: 38px;
  letter-spacing: 5px;
}

.artists {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.artist {
  min-height: 280px;
  padding: 35px 20px;
  text-align: center;
  background: linear-gradient(145deg, #191126, #080914);
  border: 1px solid #39234e;
  position: relative;
  overflow: hidden;
  transition: .4s;
}

.artist:hover {
  transform: translateY(-10px);
  border-color: #b44aff;
  box-shadow: 0 0 30px #8d24d533;
}

.artist-number {
  font-size: 65px;
  font-weight: 900;
  color: #ffffff12;
}

.artist h3 {
  font-size: 21px;
  letter-spacing: 4px;
  margin-top: 15px;
}

.artist p {
  color: #aaa;
  font-size: 11px;
  letter-spacing: 3px;
  margin-top: 15px;
}

.artist a {
  display: inline-block;
  margin-top: 25px;
  color: #c66cff;
  text-decoration: none;
  font-size: 11px;
  letter-spacing: 2px;
}

.music {
  background: #0b0913;
  text-align: center;
}

.music p {
  color: #aaa;
  margin-top: 20px;
  line-height: 1.8;
}

.music-links {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 35px;
}

.music-links a {
  padding: 15px 25px;
  border: 1px solid #65338d;
  text-decoration: none;
  color: white;
  font-size: 11px;
  letter-spacing: 2px;
  transition: .3s;
}

.music-links a:hover {
  background: #7d22bd;
}

.booking {
  text-align: center;
}

.booking p {
  color: #aaa;
  margin-top: 20px;
  line-height: 1.8;
}

.booking-links {
  margin-top: 35px;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
}

.booking-links a {
  text-decoration: none;
  color: white;
  border: 1px solid #a52cff;
  padding: 17px 25px;
  font-size: 12px;
  letter-spacing: 1px;
}

.booking-links a:hover {
  background: #8c22d0;
}

footer {
  padding: 40px 20px;
  text-align: center;
  border-top: 1px solid #261832;
  color: #777;
  font-size: 11px;
  letter-spacing: 3px;
  line-height: 2;
}

footer span {
  color: #bc50ff;
}

@media(max-width: 750px) {
  nav {
    flex-direction: column;
    gap: 20px;
  }

  nav a {
    margin: 0 7px;
    font-size: 9px;
  }

  .artists {
    grid-template-columns: 1fr;
  }

  section {
    padding: 75px 6%;
  }

  .section-title h2 {
    font-size: 29px;
  }
}
</style>
</head>

<body>

<nav>
  <div class="logo">AFTERHOURS</div>
  <div>
    <a href="#home">HOME</a>
    <a href="#artists">ARTISTS</a>
    <a href="#music">MUSIC</a>
    <a href="#booking">BOOKINGS</a>
  </div>
</nav>

<header class="hero" id="home">
  <div class="hero-content">
    <div class="tag">WELCOME TO THE EXPERIENCE</div>
    <h1>AFTERHOURS</h1>
    <h2>ARTIST COLLECTIVE</h2>
    <p>MUSIC • CULTURE • NIGHTLIFE</p>
    <a href="#artists" class="btn">DISCOVER THE ARTISTS</a>
  </div>
</header>

<section id="artists">
  <div class="section-title">
    <p>THE SOUND BEHIND THE NIGHT</p>
    <h2>OUR ARTISTS</h2>
  </div>

  <div class="artists">

    <div class="artist">
      <div class="artist-number">01</div>
      <h3>ARTIST ONE</h3>
      <p>AFTERHOURS COLLECTIVE</p>
      <a href="#music">DISCOVER MUSIC →</a>
    </div>

    <div class="artist">
      <div class="artist-number">02</div>
      <h3>ARTIST TWO</h3>
      <p>AFTERHOURS COLLECTIVE</p>
      <a href="#music">DISCOVER MUSIC →</a>
    </div>

    <div class="artist">
      <div class="artist-number">03</div>
      <h3>ARTIST THREE</h3>
      <p>AFTERHOURS COLLECTIVE</p>
      <a href="#music">DISCOVER MUSIC →</a>
    </div>

  </div>
</section>

<section class="music" id="music">
  <div class="section-title">
    <p>LISTEN EVERYWHERE</p>
    <h2>OUR MUSIC</h2>
  </div>

  <p>
    Discover the sound of AFTERHOURS.
    Follow our artists and experience the music.
  </p>

  <div class="music-links">
    <a href="https://open.spotify.com/" target="_blank">SPOTIFY ↗</a>
    <a href="https://music.apple.com/" target="_blank">APPLE MUSIC ↗</a>
    <a href="https://soundcloud.com/" target="_blank">SOUNDCLOUD ↗</a>
  </div>
</section>

<section class="booking" id="booking">
  <div class="section-title">
    <p>MAKE YOUR EVENT UNFORGETTABLE</p>
    <h2>BOOK AFTERHOURS</h2>
  </div>

  <p>
    Looking for artists for your next event?
    Get in touch with our booking team.
  </p>

  <div class="booking-links">
    <a href="https://wa.me/27655305548" target="_blank">
      WHATSAPP 1 ↗
    </a>

    <a href="https://wa.me/27640135346" target="_blank">
      WHATSAPP 2 ↗
    </a>
  </div>
</section>

<footer>
  <div>AFTERHOURS <span>ARTIST COLLECTIVE</span></div>
  <div>MUSIC • CULTURE • VIBES</div>
  <div>© 2026 AFTERHOURS. ALL RIGHTS RESERVED.</div>
</footer>

</body>
</html>
