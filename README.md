# a-jamais-nous-deux
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#100713">
<title>À jamais nous deux ❤️</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Great+Vibes&family=Cormorant+Garamond:wght@400;500;600&family=Montserrat:wght@300;400;500&display=swap');

:root {
  --pink:#f5a9c4;
  --gold:#d9b77c;
  --dark:#100713;
  --light:#f9e7ee;
}

* {margin:0;padding:0;box-sizing:border-box;}

html {scroll-behavior:smooth;}

body {
  background:var(--dark);
  color:var(--light);
  font-family:'Cormorant Garamond',serif;
  overflow-x:hidden;
}

#particles {
  position:fixed;
  inset:0;
  pointer-events:none;
  z-index:0;
  overflow:hidden;
}

.particle {
  position:absolute;
  bottom:-30px;
  color:#f5a9c4;
  opacity:0;
  animation:floatUp linear infinite;
}

@keyframes floatUp {
  0% {transform:translateY(0) rotate(0);opacity:0;}
  15% {opacity:.65;}
  100% {transform:translateY(-110vh) rotate(360deg);opacity:0;}
}

section, header, footer {
  position:relative;
  z-index:1;
}

.hero {
  min-height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  padding:35px 20px;
  background:
    radial-gradient(ellipse at center,#532039 0%,#24101f 45%,#100713 85%);
}

.eyebrow {
  font-family:Montserrat,sans-serif;
  letter-spacing:5px;
  text-transform:uppercase;
  font-size:10px;
  color:var(--gold);
  margin-bottom:28px;
}

.hero h1 {
  font-family:'Great Vibes',cursive;
  font-size:clamp(65px,13vw,110px);
  font-weight:400;
  color:var(--pink);
  text-shadow:0 0 35px #f5a9c455;
}

.hero p {
  font-size:20px;
  letter-spacing:2px;
  margin-top:15px;
  color:#f4dce5;
}

.ornament {
  color:var(--gold);
  font-size:25px;
  margin:25px 0;
}

.primary {
  display:inline-block;
  background:linear-gradient(135deg,#d78ba9,#9d3e68);
  border:1px solid #f4c6d7;
  color:white;
  padding:16px 32px;
  border-radius:40px;
  font-family:Montserrat,sans-serif;
  font-size:11px;
  letter-spacing:2px;
  cursor:pointer;
  margin-top:35px;
  box-shadow:0 0 35px #e98baa44;
  transition:.4s;
}

.primary:hover {transform:scale(1.06);}

.scroll {
  position:absolute;
  bottom:25px;
  color:#d7a8b9;
  font-family:Montserrat,sans-serif;
  font-size:9px;
  letter-spacing:3px;
}

.container {
  max-width:850px;
  margin:auto;
  padding:90px 22px;
}

.section-label {
  color:var(--gold);
  font-family:Montserrat,sans-serif;
  font-size:10px;
  letter-spacing:4px;
  text-align:center;
  margin-bottom:20px;
}

h2 {
  font-family:'Great Vibes',cursive;
  color:var(--pink);
  text-align:center;
  font-size:55px;
  font-weight:400;
  margin-bottom:25px;
}

.intro {
  text-align:center;
  font-size:21px;
  line-height:1.9;
  color:#ead8df;
  max-width:650px;
  margin:auto;
}

.divider {
  width:90px;
  height:1px;
  background:var(--gold);
  margin:35px auto;
}

.counter-box {
  background:linear-gradient(145deg,#341729,#1b0e1a);
  border:1px solid #d9b77c55;
  padding:35px 15px;
  border-radius:20px;
  text-align:center;
  margin:30px auto;
  max-width:650px;
}

.counter-title {
  color:var(--gold);
  letter-spacing:3px;
  font-size:11px;
  font-family:Montserrat,sans-serif;
  margin-bottom:20px;
}

.counter {
  display:flex;
  justify-content:center;
  gap:15px;
  flex-wrap:wrap;
}

.counter div {min-width:65px;}

.counter strong {
  display:block;
  font-size:38px;
  color:var(--pink);
  font-weight:500;
}

.counter span {
  font-family:Montserrat,sans-serif;
  font-size:9px;
  letter-spacing:2px;
  color:#c9aab7;
}

.timeline {
  max-width:650px;
  margin:50px auto;
  border-left:1px solid var(--gold);
  padding-left:25px;
}

.event {
  position:relative;
  background:#ffffff08;
  border:1px solid #d9b77c33;
  padding:24px;
  border-radius:12px;
  margin-bottom:28px;
  transition:.3s;
}

.event:hover {
  transform:translateX(6px);
  background:#ffffff12;
}

.event:before {
  content:"";
  position:absolute;
  left:-32px;
  top:30px;
  width:12px;
  height:12px;
  background:var(--pink);
  border-radius:50%;
  box-shadow:0 0 15px var(--pink);
}

.event time {
  font-family:Montserrat,sans-serif;
  color:var(--gold);
  font-size:10px;
  letter-spacing:2px;
}

.event h3 {
  color:var(--pink);
  font-size:26px;
  margin:12px 0;
  font-weight:500;
}

.event p {
  color:#e6d2db;
  line-height:1.8;
  font-size:18px;
}

.envelope-area {
  text-align:center;
  padding:80px 20px;
  background:radial-gradient(ellipse,#351629,#100713);
}

.envelope {
  max-width:550px;
  margin:35px auto;
  padding:30px 20px;
  background:linear-gradient(145deg,#51233c,#281322);
  border:1px solid var(--gold);
  border-radius:15px;
  box-shadow:0 0 50px #e98baa22;
}

.envelope-icon {
  font-size:60px;
  display:block;
  margin-bottom:15px;
}

.envelope h3 {
  font-family:'Great Vibes',cursive;
  font-size:40px;
  color:var(--pink);
  font-weight:400;
}

.letter {
  display:none;
  margin-top:30px;
  padding:25px;
  background:#f9e7ee;
  color:#462336;
  border-radius:12px;
  text-align:left;
  line-height:2;
  font-size:19px;
  animation:reveal 1s ease;
}

.letter.open {display:block;}

@keyframes reveal {
  from {opacity:0;transform:translateY(20px);}
  to {opacity:1;transform:translateY(0);}
}

.secret-area {
  text-align:center;
  padding:80px 20px;
}

.secret-card {
  max-width:550px;
  margin:18px auto;
  background:#ffffff08;
  border:1px solid #d9b77c44;
  border-radius:15px;
  padding:25px;
}

.secret-card h3 {
  font-size:25px;
  color:var(--pink);
  margin-bottom:12px;
}

.secret-card p {
  font-size:17px;
  color:#ead8df;
  line-height:1.8;
}

.secret-message {
  display:none;
  margin-top:20px;
  color:var(--gold);
  font-size:19px;
  line-height:1.8;
}

.secret-message.show {display:block;}

.future {
  background:linear-gradient(150deg,#421d32,#160c18);
  padding:100px 25px;
  text-align:center;
}

.future h2 {font-size:65px;}

.future p {
  max-width:600px;
  margin:auto;
  font-size:21px;
  line-height:2;
  color:#f0dce5;
}

.signature {
  font-family:'Great Vibes',cursive;
  font-size:50px;
  color:var(--pink);
  margin-top:35px;
}

footer {
  text-align:center;
  padding:35px 15px;
  color:#b998a8;
  font-size:15px;
}

button {font-family:Montserrat,sans-serif;}

@media(max-width:500px) {
  .container {padding:65px 20px;}
  h2 {font-size:45px;}
  .hero h1 {font-size:70px;}
  .counter {gap:9px;}
  .counter strong {font-size:30px;}
}
</style>
</head>

<body>

<div id="particles"></div>

<header class="hero">

  <div class="eyebrow">Une histoire écrite à deux</div>

  <h1>À jamais nous deux</h1>

  <div class="ornament">✦ ♡ ✦</div>

  <p>Pour celle qui occupe une place unique dans mon cœur.</p>

  <button class="primary" onclick="enterStory()">
    DÉCOUVRIR MON PETIT SECRET ♡
  </button>

  <div class="scroll">FAIT AVEC AMOUR · JTK</div>

</header>

<main id="story" style="display:none">

<section class="container">

  <div class="section-label">CHAPITRE I · LE COMMENCEMENT</div>

  <h2>Notre petite éternité</h2>

  <p class="intro">
    Il y a des rencontres que l'on oublie,
    et il y a celles qui deviennent une partie
    de notre histoire.
    <br><br>
    La nôtre a commencé un certain jour de décembre.
    Depuis, nous écrivons quelque chose qui mérite
    d'être conservé.
  </p>

  <div class="divider">♡</div>

  <div class="counter-box">
    <div class="counter-title">DEPUIS NOTRE PREMIÈRE RENCONTRE</div>

    <div class="counter">
      <div><strong id="days">000</strong><span>JOURS</span></div>
      <div><strong id="hours">00</strong><span>HEURES</span></div>
      <div><strong id="minutes">00</strong><span>MINUTES</span></div>
      <div><strong id="seconds">00</strong><span>SECONDES</span></div>
    </div>
  </div>

</section>

<section class="container">

  <div class="section-label">CHAPITRE II · NOS SOUVENIRS</div>

  <h2>Les dates de notre histoire</h2>

  <div class="timeline">

    <div class="event">
      <time>01 DÉCEMBRE 2025 · 17H00</time>
      <h3>Notre rencontre ❤️</h3>
      <p>
        Le premier chapitre de notre histoire.
        Une rencontre qui allait devenir bien plus
        qu'un simple souvenir.
      </p>
    </div>

    <div class="event">
      <time>02 MARS 2026 · 15H00</time>
      <h3>Notre officialisation 💍</h3>
      <p>
        Le moment où nous avons donné un nom
        et une dimension nouvelle à notre relation.
      </p>
    </div>

    <div class="event">
      <time>23 MARS 2026 · 00H00</time>
      <h3>Notre premier contrat 🤝</h3>
      <p>
        Ce jour-là, nous nous sommes fait une promesse :
        aller jusqu'au mariage.
        Une promesse que je souhaite voir devenir
        notre réalité.
      </p>
    </div>

    <div class="event">
      <time>01 AOÛT 2026</time>
      <h3>Une nouvelle étape 🌹</h3>
      <p>
        La connaissance avec ma belle-mère,
        accompagné de mon frère MBJ.
        Un souvenir important dans l'évolution
        de notre histoire.
      </p>
    </div>

  </div>

</section>

<section class="envelope-area">

  <div class="section-label">CHAPITRE III · UNE LETTRE POUR TOI</div>

  <h2>Ouvre ton cœur...</h2>

  <p class="intro">
    J'ai quelque chose à te dire.
    Quelque chose que je ne veux pas laisser
    simplement dans mes pensées.
  </p>

  <div class="envelope">

    <span class="envelope-icon">💌</span>

    <h3>Une lettre rien que pour toi</h3>

    <p style="margin-top:15px;color:#eacbd7">
      À lire avec ton cœur...
    </p>

    <button class="primary" onclick="openLetter()">
      OUVRIR MA LETTRE
    </button>

    <div class="letter" id="letter">

      Ma chérie,

      <br><br>

      Je prends un instant pour te parler avec le cœur.

      Je ne sais pas si tu réalises toujours la place
      que tu occupes dans ma vie. Mais je veux que tu
      saches que notre histoire représente quelque
      chose de précieux pour moi.

      <br><br>

      Je ne veux pas simplement collectionner les jours
      avec toi. Je veux leur donner un sens.
      Je veux que nous apprenions à nous comprendre,
      à nous respecter, à nous soutenir et à grandir
      ensemble.

      <br><br>

      Je sais que nous ne sommes pas parfaits.
      Nous avons nos caractères, nos différences,
      nos moments de bonheur et parfois nos difficultés.
      Mais je crois qu'un amour véritable doit aussi
      savoir évoluer.

      <br><br>

      Je veux être fier de la femme qui marche à mes côtés
      et je veux que tu sois fière de l'homme que je
      deviens.

      <br><br>

      Notre premier contrat n'était pas une simple phrase.
      C'était une promesse : aller jusqu'au mariage.
      Et lorsque je pense à notre avenir, c'est toujours
      cette destination que j'ai dans le cœur.

      <br><br>

      Merci d'avoir écrit ces chapitres avec moi.

      <br><br>

      Je t'aime, mon amour. ❤️

      <br><br>

      <strong>Ton homme, JTK 👑</strong>

    </div>

  </div>

</section>

<section class="secret-area">

  <div class="section-label">CHAPITRE IV · TES PETITS SECRETS</div>

  <h2>Quelques mots pour toi</h2>

  <p class="intro">
    Il y a des choses que je veux que tu n'oublies jamais.
  </p>

  <div class="secret-card">
    <h3>♡ Si tu doutes de nous...</h3>
    <p>Ouvre ce petit message.</p>
    <button class="primary" onclick="toggleSecret('s1')">
      DÉCOUVRIR
    </button>
    <div class="secret-message" id="s1">
      Rappelle-toi notre promesse du 23 mars.
      Nous avons choisi de construire quelque chose.
      Ne laissons jamais les difficultés nous faire
      oublier ce qui nous a réunis. ❤️
    </div>
  </div>

  <div class="secret-card">
    <h3>♡ Si tu te demandes ce que je veux...</h3>
    <p>J'ai une réponse pour toi.</p>
    <button class="primary" onclick="toggleSecret('s2')">
      DÉCOUVRIR
    </button>
    <div class="secret-message" id="s2">
      Je veux des projets, des réussites, des souvenirs,
      une maison remplie de bonheur et surtout
      un avenir que nous aurons construit ensemble.
    </div>
  </div>

  <div class="secret-card">
    <h3>♡ Si tu veux connaître mon plus grand souhait...</h3>
    <p>Voici ma réponse.</p>
    <button class="primary" onclick="toggleSecret('s3')">
      DÉCOUVRIR
    </button>
    <div class="secret-message" id="s3">
      Te regarder un jour devant l'autel,
      te prendre la main et savoir que toutes
      ces étapes nous ont conduits jusqu'à ce moment.
      💍
    </div>
  </div>

</section>

<section class="future">

  <div class="section-label">CHAPITRE V · NOTRE DESTINATION</div>

  <h2>Et si on écrivait la suite ?</h2>

  <p>
    Nous avons commencé par une rencontre.
    <br>
    Nous avons continué avec des engagements.
    <br>
    Nous avons construit des souvenirs.
    <br><br>

    Mais je crois que nos plus belles pages
    ne sont pas encore écrites.

    <br><br>

    Je ne veux pas seulement être un souvenir
    dans ta vie.
    Je veux être ton présent, ton partenaire
    et celui avec qui tu bâtiras ton avenir.

    <br><br>

    Un jour, nous regarderons derrière nous
    et nous sourirons en voyant tout le chemin parcouru.

    <br><br>

    D'ici là, continuons d'écrire notre histoire.
  </p>

  <div class="ornament">✦ ♡ ✦</div>

  <div class="signature">Ton JTK, pour toujours.</div>

  <div style="font-size:40px;margin-top:30px">💍 ❤️</div>

</section>

</main>

<footer>
  <div class="ornament">♡</div>
  UNE HISTOIRE · DEUX CŒURS · UN AVENIR

  <br><br>

  Créé spécialement pour toi par JTK.

  <br>
  <span style="color:#d9b77c">© 2026 · Notre histoire</span>
</footer>

<script>

// PARTICULES ROMANTIQUES
const particleBox = document.getElementById('particles');

for(let i=0;i<25;i++){
  const p=document.createElement('span');
  p.className='particle';
  p.textContent=['♡','♥','✦','❤'][Math.floor(Math.random()*4)];
  p.style.left=Math.random()*100+'%';
  p.style.fontSize=(10+Math.random()*17)+'px';
  p.style.animationDuration=(8+Math.random()*12)+'s';
  p.style.animationDelay=(Math.random()*12)+'s';
  particleBox.appendChild(p);
}

// OUVERTURE DU SITE
function enterStory(){
  const story=document.getElementById('story');
  story.style.display='block';

  setTimeout(()=>{
    story.scrollIntoView({behavior:'smooth'});
  },100);
}

// COMPTEUR DEPUIS LE 1ER DÉCEMBRE 2025 À 17H
function updateCounter(){

  const start=new Date(2025,11,1,17,0,0);
  const now=new Date();
  let diff=now-start;

  if(diff<0) diff=0;

  const days=Math.floor(diff/86400000);
  const hours=Math.floor((diff/3600000)%24);
  const minutes=Math.floor((diff/60000)%60);
  const seconds=Math.floor((diff/1000)%60);

  document.getElementById('days').textContent=days;
  document.getElementById('hours').textContent=String(hours).padStart(2,'0');
  document.getElementById('minutes').textContent=String(minutes).padStart(2,'0');
  document.getElementById('seconds').textContent=String(seconds).padStart(2,'0');
}

updateCounter();
setInterval(updateCounter,1000);

// OUVERTURE DE LA LETTRE
function openLetter(){
  const letter=document.getElementById('letter');
  letter.classList.toggle('open');
}

// PETITS MESSAGES SECRETS
function toggleSecret(id){
  document.getElementById(id).classList.toggle('show');
}

</script>

</body>
</html>