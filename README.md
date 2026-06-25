<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Labubu Land ✨</title>
<link href="[fonts.googleapis.com](https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;700;800&family=Quicksand:wght@400;500;600&display=swap)" rel="stylesheet">
<style>
  :root{
    --rosa:#ff6fae;
    --rosa-escuro:#e64f93;
    --creme:#fff7fb;
    --lilas:#c9a7ff;
    --azul:#a7e8ff;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  body{
    font-family:'Quicksand',sans-serif;
    color:#4a3a44;
    background:linear-gradient(135deg,#ffe1ef,#fff2c9,#e3f6ff,#f0e1ff);
    background-size:400% 400%;
    animation:bg 18s ease infinite;
    overflow-x:hidden;
  }
  @keyframes bg{0%{background-position:0 50%}50%{background-position:100% 50%}100%{background-position:0 50%}}

  h1,h2,h3,.logo{font-family:'Baloo 2',cursive;}

  /* HEADER */
  header{
    position:sticky;top:0;z-index:50;
    display:flex;justify-content:space-between;align-items:center;
    padding:18px 6%;
    background:rgba(255,255,255,.55);
    backdrop-filter:blur(14px);
    box-shadow:0 4px 20px rgba(255,111,174,.15);
  }
  .logo{font-size:26px;color:var(--rosa);display:flex;align-items:center;gap:8px;}
  nav a{
    text-decoration:none;color:#5a4a52;font-weight:600;
    margin-left:22px;position:relative;transition:.3s;
  }
  nav a::after{content:"";position:absolute;left:0;bottom:-4px;width:0;height:3px;background:var(--rosa);border-radius:3px;transition:.3s;}
  nav a:hover{color:var(--rosa);}
  nav a:hover::after{width:100%;}

  /* HERO */
  .hero{
    min-height:92vh;display:flex;align-items:center;justify-content:center;
    text-align:center;padding:80px 20px;position:relative;
  }
  .hero-card{
    max-width:760px;background:rgba(255,255,255,.6);
    padding:60px 50px;border-radius:40px;
    box-shadow:0 20px 60px rgba(230,79,147,.2);
    border:2px solid rgba(255,255,255,.8);
    animation:float 5s ease-in-out infinite;
  }
  @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-12px)}}
  .hero .blob{font-size:90px;animation:wiggle 3s ease-in-out infinite;display:inline-block;}
  @keyframes wiggle{0%,100%{transform:rotate(-6deg)}50%{transform:rotate(6deg)}}
  .hero h1{font-size:clamp(38px,6vw,62px);color:var(--rosa-escuro);margin:10px 0 18px;}
  .hero p{font-size:19px;line-height:1.7;margin-bottom:30px;color:#6a5a62;}

  .btn{
    border:none;cursor:pointer;font-family:'Baloo 2';font-size:17px;
    background:linear-gradient(135deg,var(--rosa),var(--lilas));
    color:#fff;padding:15px 34px;border-radius:999px;
    box-shadow:0 10px 24px rgba(230,79,147,.35);transition:.3s;
  }
  .btn:hover{transform:translateY(-4px) scale(1.04);box-shadow:0 16px 30px rgba(230,79,147,.45);}

  /* SECTIONS */
  section.block{padding:80px 6%;max-width:1200px;margin:auto;}
  .title{text-align:center;font-size:clamp(30px,4vw,42px);color:var(--rosa-escuro);margin-bottom:12px;}
  .subtitle{text-align:center;color:#8a7a82;margin-bottom:46px;font-size:17px;}

  /* CARDS */
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:26px;}
  .card{
    background:rgba(255,255,255,.7);border-radius:28px;padding:34px 26px;text-align:center;
    border:2px solid rgba(255,255,255,.8);
    box-shadow:0 12px 30px rgba(201,167,255,.18);transition:.35s;
  }
  .card:hover{transform:translateY(-10px) rotate(-1deg);box-shadow:0 22px 40px rgba(230,79,147,.25);}
  .card .emoji{font-size:56px;margin-bottom:14px;display:inline-block;transition:.35s;}
  .card:hover .emoji{transform:scale(1.2) rotate(8deg);}
  .card h3{font-size:23px;margin-bottom:10px;color:var(--rosa-escuro);}
  .card p{color:#6a5a62;line-height:1.6;}

  /* COUNTER */
  .stats{display:flex;flex-wrap:wrap;justify-content:center;gap:40px;margin-top:20px;}
  .stat{background:rgba(255,255,255,.65);border-radius:26px;padding:28px 40px;text-align:center;box-shadow:0 12px 28px rgba(167,232,255,.25);}
  .stat .num{font-family:'Baloo 2';font-size:46px;color:var(--rosa);}
  .stat .lbl{color:#7a6a72;font-weight:600;margin-top:4px;}

  /* GALLERY */
  .gallery-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:20px;}
  .photo{
    aspect-ratio:1;border-radius:26px;display:flex;align-items:center;justify-content:center;
    font-size:64px;cursor:pointer;transition:.35s;
    background:linear-gradient(135deg,rgba(255,255,255,.8),rgba(255,225,239,.8));
    box-shadow:0 12px 26px rgba(230,79,147,.15);
  }
  .photo:hover{transform:scale(1.08) rotate(3deg);}

  /* NEWSLETTER */
  .news{background:rgba(255,255,255,.6);border-radius:36px;padding:54px 40px;text-align:center;box-shadow:0 16px 40px rgba(201,167,255,.2);}
  .news form{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;margin-top:24px;}
  .news input{padding:14px 22px;border-radius:999px;border:2px solid #ffd0e6;font-family:'Quicksand';font-size:16px;outline:none;min-width:260px;}
  .news input:focus{border-color:var(--rosa);}

  footer{text-align:center;padding:40px 20px;color:#7a6a72;font-weight:600;}

  /* POPUP */
  .popup{
    position:fixed;right:20px;bottom:20px;z-index:99;
    background:#fff;padding:18px 24px;border-radius:20px;
    box-shadow:0 14px 36px rgba(0,0,0,.18);
    font-weight:600;color:var(--rosa-escuro);
    transform:translateY(120%);transition:.4s;
  }
  .popup.show{transform:translateY(0);}

  /* floating sparkles */
  .sparkle{position:fixed;pointer-events:none;font-size:20px;animation:fall linear forwards;z-index:1;}
  @keyframes fall{to{transform:translateY(110vh) rotate(360deg);opacity:0;}}
</style>
</head>
<body>

<header>
  <div class="logo">🐰 Labubu Land</div>
  <nav>
    <a href="#inicio">Início</a>
    <a href="#colecao">Coleção</a>
    <a href="#galeria">Galeria</a>
    <a href="#fanclub">Fã-clube</a>
  </nav>
</header>

<section class="hero" id="inicio">
  <div class="hero-card">
    <span class="blob">🐰</span>
    <h1>Bem-vindo ao Labubu Land</h1>
    <p>Um cantinho fofo, colorido e cheio de magia para os fãs apaixonados pelos Labubus. Descubra coleções, explore a galeria e entre nesse universo encantador! ✨</p>
    <button class="btn" onclick="celebrar()">Quero entrar! 💖</button>
  </div>
</section>

<section class="block" id="colecao">
  <h2 class="title">Coleções Fofas</h2>
  <p class="subtitle">Cada Labubu tem sua própria personalidade travessa 🌈</p>
  <div class="grid">
    <div class="card"><span class="emoji">🧸</span><h3>Clássico</h3><p>O Labubu original, com aquele sorriso travesso que conquistou o mundo.</p></div>
    <div class="card"><span class="emoji">🌈</span><h3>Arco-íris</h3><p>Versões vibrantes e coloridas para alegrar qualquer prateleira.</p></div>
    <div class="card"><span class="emoji">✨</span><h3>Edição Especial</h3><p>Modelos raros e exclusivos para os colecionadores de verdade.</p></div>
    <div class="card"><span class="emoji">🎀</span><h3>Fofura Suprema</h3><p>Os mais delicados, com lacinhos e detalhes super charmosos.</p></div>
  </div>

  <div class="stats">
    <div class="stat"><div class="num" data-target="120">0</div><div class="lbl">Modelos</div></div>
    <div class="stat"><div class="num" data-target="48">0</div><div class="lbl">Edições raras</div></div>
    <div class="stat"><div class="num" data-target="9999">0</div><div class="lbl">Fãs felizes</div></div>
  </div>
</section>

<section class="block" id="galeria">
  <h2 class="title">Galeria Mágica</h2>
  <p class="subtitle">Passe o mouse e veja a fofura ganhar vida 💫</p>
  <div class="gallery-grid">
    <div class="photo">🐰</div><div class="photo">💖</div><div class="photo">🌟</div>
    <div class="photo">🎀</div><div class="photo">🌸</div><div class="photo">🍓</div>
    <div class="photo">🌈</div><div class="photo">✨</div>
  </div>
</section>

<section class="block" id="fanclub">
  <div class="news">
    <h2 class="title">Entre no Fã-Clube 💌</h2>
    <p class="subtitle">Receba novidades, lançamentos e muita fofura no seu e-mail!</p>
    <form onsubmit="inscrever(event)">
      <input type="email" placeholder="seu@email.com" required>
      <button class="btn" type="submit">Inscrever ✨</button>
    </form>
  </div>
</section>

<footer>Feito com 💖 para os fãs de Labubu • Labubu Land ©</footer>

<div class="popup" id="popup">Bem-vindo ao universo mágico do Labubu! ✨</div>

<script>
  // Popup
  function showPopup(msg){
    const p=document.getElementById('popup');
    p.textContent=msg;p.classList.add('show');
    clearTimeout(window._pt);
    window._pt=setTimeout(()=>p.classList.remove('show'),2800);
  }
  function celebrar(){ showPopup('Você entrou no Labubu Land! 💖'); rainSparkles(); }
  function inscrever(e){ e.preventDefault(); e.target.reset(); showPopup('Inscrição feita! Bem-vindo ao fã-clube 🎀'); }

  // Sparkles
  function rainSparkles(){
    const emojis=['✨','💖','🌟','🎀','🌸'];
    for(let i=0;i<24;i++){
      const s=document.createElement('div');
      s.className='sparkle';
      s.textContent=emojis[Math.floor(Math.random()*emojis.length)];
      s.style.left=Math.random()*100+'vw';
      s.style.top='-30px';
      s.style.fontSize=(14+Math.random()*22)+'px';
      s.style.animationDuration=(2+Math.random()*2.5)+'s';
      document.body.appendChild(s);
      setTimeout(()=>s.remove(),4500);
    }
  }

  // Animated counters (when scrolled into view)
  const nums=document.querySelectorAll('.num');
  const obs=new IntersectionObserver((entries)=>{
    entries.forEach(en=>{
      if(en.isIntersecting){
        const el=en.target,target=+el.dataset.target;
        let cur=0,step=Math.ceil(target/60);
        const t=setInterval(()=>{
          cur+=step;
          if(cur>=target){cur=target;clearInterval(t);}
          el.textContent=cur.toLocaleString('pt-BR');
        },25);
        obs.unobserve(el);
      }
    });
  },{threshold:.5});
  nums.forEach(n=>obs.observe(n));

  // Gallery click sparkle
  document.querySelectorAll('.photo').forEach(p=>{
    p.addEventListener('click',()=>{ showPopup('Que fofura! '+p.textContent); rainSparkles(); });
  });
</script>
</body>
</html>
