<!DOCTYPE html>
<html lang="ht">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Banatte Franck Michael</title>
<style>
  :root{
    --bg:#f2f5fa; --ink:#0d1b3e; --muted:#4a5878; --blue:#1d3f9e; --red:#d21034; --line:#cfd8ea; --card:#ffffff;
  }
  @media (prefers-color-scheme: dark){
    :root{ --bg:#0b1226; --ink:#eef2fb; --muted:#a3b0cf; --blue:#7f9cf0; --red:#ff5a74; --line:#25314f; --card:#111b36; }
  }
  *{box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{margin:0;background:var(--bg);color:var(--ink);font-family:system-ui,sans-serif;line-height:1.65;font-size:17px}
  a{color:var(--blue)}
  .wrap{max-width:760px;margin:0 auto;padding:0 22px}

  nav{position:sticky;top:0;background:var(--bg);border-bottom:1px solid var(--line);z-index:5}
  nav .wrap{display:flex;gap:20px;overflow-x:auto;padding-top:12px;padding-bottom:12px}
  nav a{color:var(--ink);text-decoration:none;font-weight:600;font-size:15px;white-space:nowrap}

  header{padding:72px 0 56px}
  h1{font-weight:800;font-size:clamp(44px,12vw,92px);line-height:.98;margin:0 0 22px;letter-spacing:-.02em}
  .bar{height:10px;width:min(320px,70%);background:linear-gradient(90deg,var(--blue) 50%,var(--red) 50%);margin-bottom:22px}
  .lead{font-size:20px;color:var(--muted);max-width:34em;margin:0}

  section{padding:44px 0;border-top:1px solid var(--line)}
  h2{font-weight:800;font-size:30px;margin:0 0 18px}
  p{margin:0 0 14px;max-width:38em}

  .facts{display:grid;grid-template-columns:1fr;gap:12px;margin:0;padding:0;list-style:none}
  .facts li{background:var(--card);border:1px solid var(--line);border-left:6px solid var(--blue);padding:14px 16px}
  .facts li:nth-child(even){border-left-color:var(--red)}
  .facts b{display:block;font-size:15px;color:var(--muted);font-weight:600}

  .tags{display:flex;flex-wrap:wrap;gap:10px;padding:0;margin:0;list-style:none}
  .tags li{border:2px solid var(--ink);padding:6px 14px;font-weight:600}

  .contact a{display:inline-block;margin:0 14px 10px 0;font-weight:600}
  footer{padding:30px 0 50px;color:var(--muted);font-size:15px;border-top:1px solid var(--line)}
  .todo{background:rgba(210,16,52,.12);padding:0 4px}
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <a href="#sou-mwen">Sou mwen</a>
    <a href="#etid">Etid</a>
    <a href="#konpetans">Konpetans</a>
    <a href="#pwoje">Pwojè</a>
    <a href="#kontak">Kontak</a>
  </div>
</nav>

<header>
  <div class="wrap">
    <h1>Banatte Franck Michael</h1>
    <div class="bar"></div>
    <!-- MODIFYE: chanje fraz sa a -->
    <p class="lead">Etidyan nan BTI, Okay (Ayiti). Mwen ap aprann enfòmatik epi m ap bati sit sa a pou pataje tout enfòmasyon sou mwen.</p>
  </div>
</header>

<main class="wrap">

  <section id="sou-mwen">
    <h2>Sou mwen</h2>
    <p>Mwen rele Banatte Franck Michael. Mwen etidye nan BTI, yon inivèsite ki chita Okay, nan sid Ayiti.</p>
    <p><span class="todo">[Mw fèt nan grande sud nan commune camperrin,mw renmen editer video ,e kreye sit internet,Mw ta renmen vinn yon gwo informaticien.]</span></p>
    <ul class="facts">
      <li><b>Non konplè</b>Banatte Franck Michael</li>
      <li><b>Vil</b>Okay, Ayiti</li>
      <li><b>Lang</b>Kreyòl ayisyen, franse</li>
      <li><b>Dat nesans</b><span class="todo">[9 septembre 2006]</span></li>
    </ul>
  </section>

  <section id="etid">
    <h2>Etid</h2>
    <ul class="facts">
      <li><b>BTI, Okay</b>Mwen se yon etudiant . <span class="todo">[science infromatique 2026]</span></li>
      <li><b>Lekòl segondè</b><span class="todo">[CEBAC,mw fini 2025]</span></li>
    </ul>
  </section>

  <section id="konpetans">
    <h2>Konpetans</h2>
    <ul class="tags">
      <li>Enfòmatik de baz</li>
      <li>Kreyòl</li>
      <li>Franse</li>
      <li><span class="todo">[programmer]</span></li>
    </ul>
  </section>

  <section id="pwoje">
    <h2>Pwojè</h2>
    <ul class="facts">
      <li><b>Sit pèsonèl sa a</b>Premye sit entènèt mwen, ki rasanble enfòmasyon sou mwen.</li>
      <li><b><span class="todo">[Non yon lòt pwojè]</span></b><span class="todo">[Eksplike sa l ye an yon fraz]</span></li>
    </ul>
  </section>

  <section id="kontak" class="contact">
    <h2>Kontak</h2>
    <p>Ekri m oswa rele m:</p>
    <!-- MODIFYE: ranplase ak vrè nimewo ak adrès ou -->
    <a href="https://wa.me/50938749526">WhatsApp</a>
    <a href="mailto:banattefranck Michael8@gmail.com">Imèl</a>
    <a href="https://instagram.com/Mike_editz2">Instagram</a>
    <a href="https://facebook.com/non.ou">Facebook</a>
  </section>

</main>

<footer>
  <div class="wrap">© 2026 Banatte Franck Michael. Okay, Ayiti.</div>
</footer>

</body>
</html>