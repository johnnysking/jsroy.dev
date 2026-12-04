<script>
  import logo from '../../assets/logo.png';
  export let onOpenDrawer;
</script>

<header class="portfolio-header">
  <div class="shell header-inner">
    <a class="brand-link" href="#top" aria-label="Accueil jsroy.dev">
      <span class="brand-mark"><img src={logo} alt="" width="1983" height="793" /></span>
    </a>
    <nav aria-label="Navigation principale">
      <a href="#expertise">Expertise</a>
      <a href="#portfolio">Réalisations</a>
      <button type="button" on:click={(event) => onOpenDrawer('contact', event.currentTarget)}>Contact</button>
    </nav>
  </div>
</header>
