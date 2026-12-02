<script>
  import projects from './projects.js';
  export let onContact;

  const featured = projects[0];
  const layers = [
    {
      label: 'Interface',
      regions: ['Portfolio d’artiste', 'Un site pour présenter les œuvres et la démarche de l’artiste', 'Galeries par technique et blogue pour les récits'],
      description: 'Interface sur mesure en PHP, JavaScript et CSS. Dès l’accueil, deux entrées distinctes donnent accès aux œuvres et au blogue.',
    },
    {
      label: 'Œuvres',
      regions: ['Portfolio d’artiste', 'Œuvres classées par technique : aquarelle et encre', 'Filtres pour parcourir les galeries'],
      description: 'Les œuvres sont classées par technique avec des taxonomies WordPress. Les modèles PHP utilisent ce classement pour générer le portfolio et ses filtres.',
    },
    {
      label: 'Publication',
      regions: ['Portfolio d’artiste', 'Publication des œuvres et des récits dans WordPress', 'Les œuvres vont au portfolio et les récits au blogue'],
      description: 'Administration WordPress adaptée à la publication des œuvres et des récits. Des modèles distincts les présentent dans le portfolio et le blogue.',
    },
  ];
  let reveal = 0;
  let activeLayer = 0;
</script>

<section class="editorial-hero" aria-labelledby="hero-title">
  <div class="hero-rings" aria-hidden="true">
    {#each Array(19) as _, index}
      <i style:--ring={index}></i>
    {/each}
  </div>

  <div class="hero-inner">
    <div class="hero-copy">
      <p class="edition">Développeur web indépendant</p>
      <h1 id="hero-title">Jean-Sébastien<br /><em>Roy.</em></h1>
      <p class="hero-description">Développement web sur mesure pour les artistes, les entreprises et les organismes.</p>
      <p class="hero-contact-prompt">Vous avez un projet en tête?</p>
      <div class="editorial-actions">
        <button class="editorial-pill solid" type="button" on:click={onContact}>Contact</button>
        <a class="editorial-pill" href="#portfolio">Voir les réalisations</a>
      </div>
    </div>

    <figure class="hero-feature">
      <div class="feature-window" style:--reveal={reveal + '%'}>
        <div class="feature-bar"><span aria-hidden="true">● ● ●</span><span>normandlaurin.ca</span></div>
        <div class="feature-view">
          <img src={featured.image} alt={featured.imageAlt} fetchpriority="high" width="1855" height="936" />
          <div class="feature-blueprint" aria-hidden="true">
            {#each layers[activeLayer].regions as region}
              <span>{region}</span>
            {/each}
          </div>
          {#if reveal > 0 && reveal < 100}
            <span class="feature-divider" aria-hidden="true"></span>
          {/if}
        </div>
      </div>
      <div class="feature-controls">
        <button type="button" aria-pressed={reveal === 100} on:click={() => reveal = 100}>Structure</button>
        <input id="project-reveal" type="range" min="0" max="100" bind:value={reveal} aria-label="Proportion de la structure affichée" />
        <button type="button" aria-pressed={reveal === 0} on:click={() => reveal = 0}>Site</button>
      </div>
      <div class="feature-inspector" class:is-idle={reveal === 0} inert={reveal === 0}>
        <div class="feature-layer-picker" role="group" aria-label="Aspects du développement">
          {#each layers as layer, index (layer.label)}
            <button type="button" aria-pressed={activeLayer === index} on:click={() => { activeLayer = index; reveal = 100; }}>{layer.label}</button>
          {/each}
        </div>
        <div class="feature-descriptions" aria-live="polite">
          {#each layers as layer, index (layer.label)}
            <p class:is-inactive={activeLayer !== index}>
              <span class="feature-sr-only">{layer.regions.join(". ")}. </span>{layer.description}
            </p>
          {/each}
        </div>
      </div>
      <figcaption><a href="#normand-laurin">{featured.name} <span>· Voir le projet</span></a></figcaption>
    </figure>
  </div>
</section>
