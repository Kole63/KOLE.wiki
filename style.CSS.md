/* -----------------------------
   Couleurs principales
   (bleu, jaune, rouge)
------------------------------ */
:root {
  --color-blue: #007bff;
  --color-yellow: #ffc107;
  --color-red: #dc3545;
  --color-bg-dark: #222;
  --color-text: #333;
}

/* Réinitialisation de base */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
body {
  font-family: Arial, sans-serif;
  background: #fff;
  color: var(--color-text);
}

/* Navigation */
.navbar {
  background: var(--color-bg-dark);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 20px;
  max-width: 1200px;
  margin: auto;
}
.navbar .logo, .navbar .logo a {
  color: var(--color-yellow);
  font-size: 1.5em;
  text-decoration: none;
}
.nav-links {
  list-style: none;
  display: flex;
}
.nav-links li {
  margin-left: 20px;
}
.nav-links li a {
  color: #fff;
  text-decoration: none;
  transition: color 0.3s;
}
.nav-links li a:hover {
  color: var(--color-yellow);
}

/* Section hero (parallax) */
.hero {
  position: relative;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: #fff;
}
.parallax-hero {
  background: linear-gradient(rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.3)),
    url("https://picsum.photos/1920/1080?blur=3") center center / cover no-repeat;
  background-attachment: fixed; /* Parallax */
}
.hero-content {
  max-width: 800px;
  padding: 20px;
}
.hero-content h1 {
  font-size: 3rem;
  margin-bottom: 20px;
  color: var(--color-yellow);
}

/* Machine à écrire */
.typing-animation {
  display: inline-block;
  font-size: 1.2rem;
  line-height: 1.6;
  border-right: 3px solid var(--color-yellow);
  white-space: nowrap;
  overflow: hidden;
  animation: typing 4s steps(40, end) 1;
  max-width: 100%;
  box-sizing: border-box;
  margin-bottom: 30px;
}
@keyframes typing {
  from { width: 0; }
  to { width: 100%; }
}

/* Bouton call-to-action */
.btn-cta {
  display: inline-block;
  padding: 12px 24px;
  background: var(--color-red);
  color: #fff;
  text-decoration: none;
  font-weight: bold;
  border-radius: 5px;
  transition: background 0.3s;
  margin: 5px;
}
.btn-cta:hover {
  background: var(--color-yellow);
  color: var(--color-bg-dark);
}

/* Contenu principal */
main {
  max-width: 1200px;
  margin: 40px auto;
  padding: 0 20px;
}
section {
  margin-bottom: 40px;
}
section h2 {
  color: var(--color-blue);
  margin-bottom: 20px;
}

/* Effets de fade-in */
.fade-in {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}
.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Apparition progressive à l'arrivée sur la page */
.fade-in-onload {
  opacity: 0;
  animation: fadeInOnLoad 1s forwards;
  animation-delay: 0.5s;
}
@keyframes fadeInOnLoad {
  to { opacity: 1; }
}

/* Footer */
footer {
  background: var(--color-bg-dark);
  color: #fff;
  text-align: center;
  padding: 15px 10px;
}
.project-details {
  max-width: 1200px;
  margin: 40px auto;
  padding: 0 20px;
}
.project-details h2 {
  color: var(--color-blue);
  margin-bottom: 20px;
}
.tech-list {
  list-style: none;
  padding: 0;
  margin-top: 10px;
}
.tech-list li {
  background: var(--color-blue);
  color: #fff;
  padding: 8px 12px;
  border-radius: 5px;
  margin-bottom: 10px;
  display: inline-block;
  margin-right: 10px;
}
.gallery img {
  width: 100%;
  border: 4px solid var(--color-blue);
  border-radius: 8px;
  transition: transform 0.3s, box-shadow 0.3s;
}
.gallery img:hover {
  transform: scale(1.05) rotateZ(1deg);
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.2);
}
.contact-hero {
  height: 50vh; /* Un peu moins haut qu’une page d’accueil */
}
/* Contact section */
.contact-section {
  max-width: 900px;
  margin: 40px auto;
  padding: 0 20px;
  text-align: left;
}
.contact-section h2 {
  text-align: center;
  color: var(--color-blue);
  margin-bottom: 30px;
}

/* Deux colonnes pour la première ligne du formulaire sur écrans larges */
.form-row {
  display: flex;
  gap: 20px;
}
.form-group {
  flex: 1; /* occupe l'espace disponible */
}
form label i {
  margin-right: 5px;
}

/* Réduire à une seule colonne sur mobile */
@media (max-width: 768px) {
  .form-row {
    flex-direction: column;
  }
}
.contact-infos, .contact-map {
  margin-top: 40px;
}
.contact-infos h3 {
  color: var(--color-red);
  margin-bottom: 10px;
}
.contact-infos p {
  margin-bottom: 8px;
}
.contact-map iframe {
  border-radius: 8px;
  border: 2px solid var(--color-blue);
}
