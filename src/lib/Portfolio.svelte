<script>
  import projects from './projects.js';

  function hostname(url) {
    return new URL(url).hostname.replace(/^www\./, '');
  }

  const previewImages = import.meta.glob('../../assets/previews/*.webp', {
    eager: true, query: '?url', import: 'default',
  });

  function preview(id, mode) {
    return previewImages['../../assets/previews/' + id + '-' + mode + '.webp'];
  }

  const ids = ['normand-laurin', 'centre-art', 'lartisane', 'suzanne-saindon', 'diane-ruest'];
  const categories = ['WordPress · Portfolio et blogue', 'Shopify · Plateforme culturelle', 'Shopify · Boutique en ligne', 'WordPress · Portfolio', 'HTML, CSS, JavaScript · Portfolio'];
</script>

<div class="work-grid">
  {#each projects as project, index (project.url)}
    {@const id = ids[index]}
    {@const desktop = preview(id, 'desktop') ?? project.image}
    {@const mobile = preview(id, 'mobile')}
    <article class="work-project" class:featured={index === 0} id={ids[index]} aria-labelledby={ids[index] + '-title'}>
      <a
        class="work-preview"
        class:paired={Boolean(mobile)}
        href={project.url}
        target="_blank"
        rel="noopener noreferrer"
        aria-label={project.ariaLabel}
      >
        <figure class="work-image">
          <div class="work-browser-bar" aria-hidden="true">
            <span class="work-browser-controls"><i></i><i></i><i></i></span>
            <span>{hostname(project.url)}</span>
          </div>
          <div class="work-browser-view">
            <img src={desktop} alt={'Capture sur ordinateur : ' + project.name} loading="lazy" decoding="async" />
          </div>
        </figure>
        {#if mobile}
          <figure class="work-phone">
            <img src={mobile} alt={'Capture mobile : ' + project.name} width="780" height="1520" loading="lazy" decoding="async" />
          </figure>
        {/if}
      </a>
      <div class="work-copy">
        <p class="work-category">{categories[index]}</p>
        <h3 id={ids[index] + '-title'}>{project.name}</h3>
        <p>{project.description}</p>
        <p class="work-highlight">{project.highlight}</p>
        <a class="text-link" href={project.url} target="_blank" rel="noopener noreferrer" aria-label={project.ariaLabel}>Visiter le site</a>
        <details>
          <summary>Détails du développement</summary>
          <ul>
            {#each project.features as feature}
              <li>{feature}</li>
            {/each}
          </ul>
        </details>
      </div>
    </article>
  {/each}
  <article class="work-project game-project" id="dernier-acces" aria-labelledby="dernier-acces-title">
    <div class="work-copy">
      <p class="work-category">Projet personnel · Jeu de stratégie dans le navigateur</p>
      <h3 id="dernier-acces-title">Dernier accès</h3>
      <p class="work-highlight">Du concept à la bêta privée</p>
      <p>J’ai conçu et développé un jeu de stratégie pour des duels et des parties à trois. Le défi : garder la même partie facile à suivre, que les joueurs soient chacun sur leur appareil ou qu’ils se passent le même téléphone.</p>
      <details>
        <summary>Détails du développement</summary>
        <ul>
          <li>En ligne, on peut choisir un monde avant d’inviter ses amis, ou choisir ses amis d’abord.</li>
          <li>Sur un seul téléphone, un écran indique à qui passer l’appareil sans révéler la prochaine main.</li>
          <li>Le plateau propose une vue 3D et une vue 2D.</li>
        </ul>
      </details>
    </div>
  </article>
</div>
