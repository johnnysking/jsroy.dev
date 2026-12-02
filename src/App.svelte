<script>
  import './editorial.css';
  import Drawer from './lib/Drawer.svelte';
  import Contact from './lib/Contact.svelte';
  import Homepage from './lib/Homepage.svelte';
  import Portfolio from './lib/Portfolio.svelte';
  import Services from './lib/Services.svelte';
  import SiteHeader from './lib/SiteHeader.svelte';

  let activeDrawer = null;
  let isClosing = false;
  let drawerOpener = null;
  let pendingDrawer = null;
  let pendingDrawerOpener = null;

  function openDrawer(drawerName, opener) {
    drawerOpener = opener;
    activeDrawer = drawerName;
  }

  function openContactFromServices() {
    pendingDrawer = 'contact';
    pendingDrawerOpener = document.getElementById('contactBtn');
    closeDrawer();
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
    if (pendingDrawer) {
      activeDrawer = pendingDrawer;
      drawerOpener = pendingDrawerOpener;
      pendingDrawer = null;
      pendingDrawerOpener = null;
      isClosing = false;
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
    <section class="practice-section" aria-labelledby="practice-heading">
      <div class="practice-inner">
        <div>
          <h2 id="practice-heading">Des sites pensés pour <em>ceux qui les font vivre.</em></h2>
          <p>Le développement couvre l’interface publique et les outils pour gérer les œuvres, les produits ou les événements au quotidien.</p>
        </div>
        <nav class="practice-links" aria-label="Exemples par type de projet">
          <a href="#normand-laurin"><strong>Portfolio d’artiste</strong><span>Normand Laurin</span></a>
          <a href="#centre-art"><strong>Plateforme culturelle</strong><span>Centre d’art d’Argenteuil</span></a>
          <a href="#lartisane"><strong>Boutique en ligne</strong><span>L’Artisane</span></a>
        </nav>
      </div>
    </section>
    <section id="portfolio" class="editorial-portfolio" aria-labelledby="portfolio-heading">
      <div class="portfolio-inner">
        <h2 id="portfolio-heading">Projets <em>sélectionnés.</em></h2>
        <Portfolio />
      </div>
    </section>
  </main>
  <footer class="editorial-footer">
    <a href="#top">JSROY.dev</a>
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
<Drawer
  title="Services"
  drawerName="services"
  titleId="servicesTitle"
  closeLabel="Fermer le panneau Services"
  isOpen={activeDrawer === 'services' && !isClosing}
  returnFocusTo={activeDrawer === 'services' ? drawerOpener : null}
  on:close={closeDrawer}
  on:closed={finishClosing}
>
  <Services on:contact={openContactFromServices} />
</Drawer>
