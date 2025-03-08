<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Projet 1 - Mon Portfolio</title>
  <link rel="stylesheet" href="CSS/style.css" />
</head>
<body>

  <header>
    <nav class="navbar">
      <div class="logo"><a href="index.html">MonPortfolio</a></div>
      <ul class="nav-links">
        <li><a href="index.html">Accueil</a></li>
        <li><a href="projet1.html">Projet 1</a></li>
        <li><a href="projet2.html">Projet 2</a></li>
        <li><a href="projet3.html">Projet 3</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero section pour Projet 1 -->
  <section class="hero parallax-hero">
    <div class="hero-content fade-in-onload">
      <h1>Projet 1</h1>
      <p>
        Découvrez tous les détails de mon premier projet majeur : 
        technologies, fonctionnalités, défis et résultats.
      </p>
      <a href="#details-projet1" class="btn-cta">En savoir plus</a>
    </div>
  </section>
  <!-- Dans contact.html, avant le <main> -->
<section class="contact-hero parallax-hero">
  <div class="hero-content fade-in-onload">
    <h1>Contactez-moi</h1>
    <p>
      Une question, un projet ou juste envie de discuter ? 
      Remplissez le formulaire ci-dessous et je vous répondrai au plus vite.
    </p>
  </div>
</section>


  <main>
  <section id="contact-section" class="fade-in contact-section">
    <h2>Envoyez-moi un message</h2>

    <form id="contact-form" novalidate>
      <div class="form-row">
        <div class="form-group">
          <label for="nom"><i class="fas fa-user"></i> Nom :</label>
          <input type="text" id="nom" name="nom" placeholder="Votre nom" required />
        </div>
        <div class="form-group">
          <label for="email"><i class="fas fa-envelope"></i> Email :</label>
          <input type="email" id="email" name="email" placeholder="Votre email" required />
        </div>
      </div>
      <div class="form-group">
        <label for="sujet"><i class="fas fa-question-circle"></i> Sujet :</label>
        <input type="text" id="sujet" name="sujet" placeholder="Sujet de votre message" />
      </div>
      <div class="form-group">
        <label for="message"><i class="fas fa-comment-dots"></i> Message :</label>
        <textarea id="message" name="message" placeholder="Votre message" required></textarea>
      </div>
      <button type="submit" class="btn-cta">Envoyer</button>
      <div id="form-feedback" role="alert" style="margin-top:10px;"></div>
    </form>
  </section>
</main>


  <footer>
    <p>&copy; 2025 Mon Portfolio</p>
  </footer>

  <script src="JS/Script.js"></script>
</body>
</html>
