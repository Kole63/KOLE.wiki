<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact - Mon Portfolio</title>
  <link rel="stylesheet" href="CSS/style.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">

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
<div class="contact-infos fade-in">
  <h3>Mes coordonnées</h3>
  <p><i class="fas fa-phone"></i> +33 1 23 45 67 89</p>
  <p><i class="fas fa-envelope"></i> contact@monportfolio.fr</p>
  <p><i class="fas fa-map-marker-alt"></i> 123 Rue de l’Exemple, 75000 Paris</p>
</div>

<div class="contact-map fade-in">
  <iframe 
    src="https://www.google.com/maps/embed?pb=..."
    width="100%" 
    height="300" 
    style="border:0;" 
    allowfullscreen="" 
    loading="lazy">
  </iframe>
</div>

  <main>
    <section id="contact">
      <h1>Contactez-moi</h1>
      <form id="contact-form" novalidate>
        <label for="nom">Nom :</label>
        <input type="text" id="nom" name="nom" placeholder="Votre nom" required>

        <label for="email">Email :</label>
        <input type="email" id="email" name="email" placeholder="Votre email" required>

        <label for="message">Message :</label>
        <textarea id="message" name="message" placeholder="Votre message" required></textarea>

        <button type="submit" class="btn-cta">Envoyer</button>
      </form>
      <div id="form-feedback" role="alert"></div>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 Mon Portfolio</p>
  </footer>

  <script src="JS/Script.js"></script>
</body>
</html>
