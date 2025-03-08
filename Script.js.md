document.addEventListener("DOMContentLoaded", () => {

  /* -------------------------------------------------
     1. Intersection Observer pour .fade-in
  --------------------------------------------------*/
  const fadeInElements = document.querySelectorAll(".fade-in");
  const options = { threshold: 0.1 };

  const observer = new IntersectionObserver((entries, obs) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add("visible");
        obs.unobserve(entry.target);
      }
    });
  }, options);

  fadeInElements.forEach((el) => {
    observer.observe(el);
  });

  /* -------------------------------------------------
     2. Formulaire de contact (optionnel)
        Sur contact.html, si présent
  --------------------------------------------------*/
  const contactForm = document.getElementById("contact-form");
  const feedback = document.getElementById("form-feedback");

  if (contactForm) {
    contactForm.addEventListener("submit", function (e) {
      e.preventDefault();

      const nom = document.getElementById("nom").value.trim();
      const email = document.getElementById("email").value.trim();
      const message = document.getElementById("message").value.trim();

      if (!nom || !email || !message) {
        feedback.textContent = "Veuillez remplir tous les champs.";
        feedback.style.color = "red";
        return;
      }

      feedback.textContent = "Envoi en cours...";
      feedback.style.color = "black";

      // Simulation d'envoi
      setTimeout(() => {
        contactForm.reset();
        feedback.textContent = "Merci pour votre message !";
        feedback.style.color = "green";
      }, 1500);
    });
  }
});
