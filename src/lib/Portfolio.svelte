<script>
  import projects from './projects.js';

  const ids = ['normand-laurin', 'centre-art', 'lartisane', 'suzanne-saindon', 'diane-ruest'];
  const categories = ['Portfolio et blogue', 'Plateforme culturelle', 'Boutique en ligne', 'Portfolio d’artiste', 'Portfolio d’artiste'];
</script>

<div class="project-index">
  <nav class="project-picker" aria-label="Index des projets">
    {#each projects as project, index (project.url)}
      <a href={'#' + ids[index]}>{project.name}</a>
    {/each}
  </nav>

  <div class="project-chapters">
    {#each projects as project, index (project.url)}
      <article class="project-display" class:featured-project={index === 0} id={ids[index]} aria-labelledby={ids[index] + '-title'}>
        <header class="project-heading">
          <p class="project-category">{categories[index]}</p>
          <h3 id={ids[index] + '-title'}>{project.name}</h3>
        </header>
        <figure class="project-visual" class:project-contain={project.imageFit === 'contain'}>
          <img src={project.image} alt={project.imageAlt} loading="lazy" decoding="async" />
        </figure>
        <div class="project-caption">
          <div class="project-overview">
            <p>{project.description}</p>
            <dl class="project-highlight">
              <dt>Développement</dt>
              <dd>{project.highlight}</dd>
            </dl>
          </div>
          <a class="editorial-pill" href={project.url} target="_blank" rel="noopener noreferrer" aria-label={project.ariaLabel}>Visiter le site</a>
        </div>
        <details class="editorial-details">
          <summary>Détails du développement</summary>
          <ul>
            {#each project.features as feature}
              <li>{feature}</li>
            {/each}
          </ul>
        </details>
      </article>
    {/each}
  </div>
</div>
