<script>
  import './editorial.css';
  import Drawer from './lib/Drawer.svelte';
  import Contact from './lib/Contact.svelte';
  import Homepage from './lib/Homepage.svelte';
  import Portfolio from './lib/Portfolio.svelte';
  import SiteHeader from './lib/SiteHeader.svelte';

  let activeDrawer = null;
  let isClosing = false;
  let drawerOpener = null;
  function openDrawer(drawerName, opener) {
    drawerOpener = opener;
    activeDrawer = drawerName;
  }

  function closeDrawer() {
    if (activeDrawer === null || isClosing) {
      return;
    }

    isClosing = true;
  }

  function finishClosing(event) {
    const drawerName = event.detail;
    if (activeDrawer !== drawerName) {
      return;
    }
    activeDrawer = null;
    isClosing = false;
  }

</script>

<div id="top" class="site-content" inert={activeDrawer !== null} aria-hidden={activeDrawer !== null}>
  <a class="skip-link" href="#main-content">Aller au contenu</a>
  <SiteHeader onOpenDrawer={openDrawer} />
  <main id="main-content" tabindex="-1">
    <Homepage onContact={(event) => openDrawer('contact', event.currentTarget)} />
    <section id="expertise" class="shell expertise" aria-labelledby="expertise-title">
      <h2 id="expertise-title">Expertise</h2>
      <div class="expertise-grid">
        <article>
          <h3>Interfaces web sur mesure</h3>
          <p>Des interfaces codées sur mesure pour rendre vos contenus plus faciles à explorer, avec une navigation claire et des interactions adaptées au mobile.</p>
        </article>
        <article>
          <h3>Back-end et outils d’administration</h3>
          <p>Programmation de la logique métier et des bases de données. Applications internes et tableaux de bord sur mesure pour classer des œuvres, mettre à jour un catalogue ou gérer des dossiers de membres.</p>
        </article>
        <article>
          <h3>Intégrations et automatisation</h3>
          <p>Connexion de vos outils par API et automatisation des tâches répétitives, des imports de catalogue au traitement des données.</p>
        </article>
      </div>
    </section>
    <section id="portfolio" class="work-section" aria-labelledby="portfolio-heading">
      <div class="shell">
        <h2 id="portfolio-heading">Réalisations</h2>
        <Portfolio />
      </div>
    </section>
    <section class="shell contact-section" aria-labelledby="contact-heading">
      <h2 id="contact-heading">Un projet en tête?</h2>
      <button class="primary" type="button" on:click={(event) => openDrawer('contact', event.currentTarget)}>Parlons de votre projet</button>
    </section>
  </main>
  <footer class="portfolio-footer">
    <div class="shell footer-inner">
      <p>Jean-Sébastien Roy <span>Développeur web indépendant</span></p>
      <a class="text-link" href="#top">Haut de page</a>
    </div>
  </footer>
</div>

<div
  class="overlay"
  class:visible={activeDrawer !== null && !isClosing}
  aria-hidden="true"
  on:click={closeDrawer}
></div>

<Drawer
  title="Contact"
  drawerName="contact"
  titleId="contactTitle"
  closeLabel="Fermer le panneau Contact"
  isOpen={activeDrawer === 'contact' && !isClosing}
  returnFocusTo={drawerOpener}
  on:close={closeDrawer}
  on:closed={finishClosing}
>
  <Contact isOpen={activeDrawer === 'contact' && !isClosing} />
</Drawer>
