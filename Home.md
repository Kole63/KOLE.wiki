<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Mon Portfolio - Accueil</title>
  <link rel="stylesheet" href="CSS/style.css" />
</head>
<body>

  <!-- Navigation -->
  <header>
    <nav class="navbar">
      <div class="logo">MonPortfolio</div>
      <ul class="nav-links">
        <li><a href="index.html">Accueil</a></li>
        <li><a href="projet1.html">Projet 1</a></li>
        <li><a href="projet2.html">Projet 2</a></li>
        <li><a href="projet3.html">Projet 3</a></li>
        <li><a href="contact.html">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Section "hero" avec effet parallax -->
  <section class="hero parallax-hero">
    <div class="hero-content">
      <h1 class="fade-in-onload">Bienvenue sur mon Portfolio</h1>
      <p class="typing-animation fade-in-onload">
        Je suis un développeur passionné par le web. Découvrez mes projets et contactez-moi !
      </p>
      <div class="project-links fade-in-onload">
        <a href="projet1.html" class="btn-cta">Projet 1</a>
        <a href="projet2.html" class="btn-cta">Projet 2</a>
        <a href="projet3.html" class="btn-cta">Projet 3</a>
      </div>
    </div>
  </section>

  <!-- Section supplémentaire pour tester l'animation au défilement -->
  <main>
    <section class="intro-section fade-in">
      <h2>À propos de moi</h2>
      <p>
        Je suis spécialisé dans la création de sites web dynamiques, 
        performants et modernes. Mon objectif est de fournir une expérience utilisateur 
        de qualité grâce à des interfaces élégantes et des fonctionnalités robustes.
      </p>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 Mon Portfolio</p>
  </footer>

  <script src="JS/Script.js"></script>
</body>
</html>