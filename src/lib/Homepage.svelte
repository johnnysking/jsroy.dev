<script>
  export let onContact;
</script>

<section class="editorial-hero" aria-labelledby="hero-title">
  <div class="shell hero-inner">
    <p class="hero-identity-line">Jean-Sébastien Roy <span>Développeur web indépendant au Québec</span></p>
    <h1 id="hero-title">Développement<br />web <em>sur mesure.</em></h1>
    <div class="hero-bottom">
      <p>Sites, applications web et outils internes. Du code adapté à vos besoins, de l’interface à la gestion de vos données.</p>
      <div class="actions">
        <button class="primary" type="button" on:click={onContact}>Parlons de votre projet</button>
        <a class="text-link" href="#portfolio">Voir les réalisations</a>
      </div>
    </div>
  </div>
</section>
