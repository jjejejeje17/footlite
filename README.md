# footlite<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>FootElite - Maillots de Foot</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      scroll-behavior:smooth;
    }

    body{
      font-family:'Poppins',sans-serif;
      background:#0f172a;
      color:white;
      overflow-x:hidden;
    }

    a{
      text-decoration:none;
      color:white;
    }

    /* HEADER */

    header{
      position:fixed;
      top:0;
      width:100%;
      padding:20px 8%;
      display:flex;
      justify-content:space-between;
      align-items:center;
      background:rgba(15,23,42,0.9);
      backdrop-filter:blur(10px);
      z-index:1000;
      border-bottom:1px solid rgba(255,255,255,0.08);
    }

    .logo{
      font-size:28px;
      font-weight:700;
      color:#38bdf8;
    }

    nav{
      display:flex;
      gap:30px;
    }

    nav a{
      transition:0.3s;
      font-weight:500;
    }

    nav a:hover{
      color:#38bdf8;
    }

    .btn{
      background:#38bdf8;
      color:#0f172a;
      padding:12px 22px;
      border-radius:12px;
      font-weight:600;
      transition:0.3s;
    }

    .btn:hover{
      transform:translateY(-3px);
      background:#0ea5e9;
    }

    /* HERO */

    .hero{
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:space-between;
      padding:140px 8% 80px;
      gap:50px;
      background:
      radial-gradient(circle at top left,#1e293b 0%,#0f172a 60%);
    }

    .hero-text{
      max-width:600px;
    }

    .hero-text h1{
      font-size:68px;
      line-height:1.1;
      margin-bottom:20px;
    }

    .hero-text h1 span{
      color:#38bdf8;
    }

    .hero-text p{
      color:#cbd5e1;
      margin-bottom:35px;
      line-height:1.8;
      font-size:18px;
    }

    .hero-image img{
      width:520px;
      max-width:100%;
      filter:drop-shadow(0 20px 40px rgba(0,0,0,0.5));
      animation:float 4s ease-in-out infinite;
    }

    @keyframes float{
      0%{transform:translateY(0);}
      50%{transform:translateY(-15px);}
      100%{transform:translateY(0);}
    }

    /* SECTION */

    section{
      padding:90px 8%;
    }

    .section-title{
      text-align:center;
      margin-bottom:60px;
    }

    .section-title h2{
      font-size:42px;
      margin-bottom:15px;
    }

    .section-title p{
      color:#94a3b8;
    }

    /* PRODUCTS */

    .products{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
      gap:30px;
    }

    .card{
      background:#1e293b;
      border-radius:24px;
      overflow:hidden;
      transition:0.4s;
      border:1px solid rgba(255,255,255,0.06);
    }

    .card:hover{
      transform:translateY(-10px);
      box-shadow:0 15px 40px rgba(0,0,0,0.4);
    }

    .card img{
      width:100%;
      height:320px;
      object-fit:cover;
    }

    .card-content{
      padding:25px;
    }

    .card-content h3{
      margin-bottom:10px;
      font-size:22px;
    }

    .price{
      color:#38bdf8;
      font-size:24px;
      font-weight:700;
      margin-bottom:20px;
    }

    .card-content button{
      width:100%;
      border:none;
      padding:14px;
      border-radius:12px;
      background:#38bdf8;
      color:#0f172a;
      font-weight:700;
      cursor:pointer;
      transition:0.3s;
    }

    .card-content button:hover{
      background:white;
    }

    /* FEATURES */

    .features{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
      gap:30px;
    }

    .feature-box{
      background:#1e293b;
      padding:35px;
      border-radius:22px;
      text-align:center;
      transition:0.3s;
    }

    .feature-box:hover{
      transform:translateY(-8px);
    }

    .feature-box h3{
      margin:20px 0 10px;
    }

    .feature-box p{
      color:#94a3b8;
      line-height:1.7;
    }

    .icon{
      font-size:50px;
    }

    /* NEWSLETTER */

    .newsletter{
      background:linear-gradient(135deg,#38bdf8,#0ea5e9);
      border-radius:30px;
      text-align:center;
      padding:70px 30px;
      color:#0f172a;
    }

    .newsletter h2{
      font-size:42px;
      margin-bottom:15px;
    }

    .newsletter p{
      margin-bottom:30px;
      font-weight:500;
    }

    .newsletter form{
      display:flex;
      justify-content:center;
      flex-wrap:wrap;
      gap:15px;
    }

    .newsletter input{
      padding:16px;
      border:none;
      border-radius:12px;
      min-width:320px;
      font-size:16px;
    }

    .newsletter button{
      border:none;
      padding:16px 28px;
      border-radius:12px;
      background:#0f172a;
      color:white;
      font-weight:700;
      cursor:pointer;
    }

    /* FOOTER */

    footer{
      padding:40px 8%;
      text-align:center;
      color:#94a3b8;
    }

    /* MOBILE */

    @media(max-width:900px){

      .hero{
        flex-direction:column;
        text-align:center;
      }

      .hero-text h1{
        font-size:48px;
      }

      nav{
        display:none;
      }

    }

  </style>
</head>

<body>

  <!-- HEADER -->

  <header>
    <div class="logo">⚽ FootElite</div>

    <nav>
      <a href="#">Accueil</a>
      <a href="#products">Maillots</a>
      <a href="#features">Services</a>
      <a href="#newsletter">Contact</a>
    </nav>

    <a href="#" class="btn">Panier</a>
  </header>

  <!-- HERO -->

  <section class="hero">

    <div class="hero-text">
      <h1>Les meilleurs <span>maillots de foot</span> au meilleur prix</h1>

      <p>
        Découvre les nouveaux maillots 2026 des plus grands clubs européens.
        Livraison rapide, qualité premium et design moderne.
      </p>

      <a href="#products" class="btn">
        Voir les maillots
      </a>
    </div>

    <div class="hero-image">
      <img src="https://images.unsplash.com/photo-1517466787929-bc90951d0974?q=80&w=1200&auto=format&fit=crop" alt="Maillot">
    </div>

  </section>

  <!-- PRODUCTS -->

  <section id="products">

    <div class="section-title">
      <h2>Maillots populaires</h2>
      <p>Les clubs les plus demandés cette saison</p>
    </div>

    <div class="products">

      <div class="card">
        <img src="https://images.unsplash.com/photo-1574629810360-7efbbe195018?q=80&w=1200&auto=format&fit=crop" alt="">
        <div class="card-content">
          <h3>PSG Domicile</h3>
          <div class="price">79,99€</div>
          <button>Acheter</button>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1522778119026-d647f0596c20?q=80&w=1200&auto=format&fit=crop" alt="">
        <div class="card-content">
          <h3>Real Madrid</h3>
          <div class="price">84,99€</div>
          <button>Acheter</button>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1508098682722-e99c43a406b2?q=80&w=1200&auto=format&fit=crop" alt="">
        <div class="card-content">
          <h3>Manchester City</h3>
          <div class="price">74,99€</div>
          <button>Acheter</button>
        </div>
      </div>

      <div class="card">
        <img src="https://images.unsplash.com/photo-1511886929837-354d827aae26?q=80&w=1200&auto=format&fit=crop" alt="">
        <div class="card-content">
          <h3>Equipe de France</h3>
          <div class="price">89,99€</div>
          <button>Acheter</button>
        </div>
      </div>

    </div>

  </section>

  <!-- FEATURES -->

  <section id="features">

    <div class="section-title">
      <h2>Pourquoi choisir FootElite ?</h2>
      <p>Une expérience premium pour les passionnés de football</p>
    </div>

    <div class="features">

      <div class="feature-box">
        <div class="icon">🚚</div>
        <h3>Livraison rapide</h3>
        <p>Expédition en 24/48h partout en France et en Europe.</p>
      </div>

      <div class="feature-box">
        <div class="icon">💎</div>
        <h3>Qualité premium</h3>
        <p>Des tissus confortables et des finitions haut de gamme.</p>
      </div>

      <div class="feature-box">
        <div class="icon">🔒</div>
        <h3>Paiement sécurisé</h3>
        <p>Transactions protégées et sécurisées en ligne.</p>
      </div>

      <div class="feature-box">
        <div class="icon">⚽</div>
        <h3>Nouveautés 2026</h3>
        <p>Les derniers maillots officiels des grands clubs.</p>
      </div>

    </div>

  </section>

  <!-- NEWSLETTER -->

  <section id="newsletter">

    <div class="newsletter">

      <h2>Rejoins la communauté</h2>

      <p>
        Reçois les nouveautés et promotions directement par email.
      </p>

      <form>
        <input type="email" placeholder="Votre adresse email">
        <button>S'inscrire</button>
      </form>

    </div>

  </section>

  <!-- FOOTER -->

  <footer>
    © 2026 FootElite — Tous droits réservés.
  </footer>

</body>
</html>
