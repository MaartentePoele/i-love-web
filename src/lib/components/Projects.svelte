<script>
  import africanairDark from "#lib/assets/images/africanair-dark.png";
</script>

<section>
  <h3>Projecten</h3>
  <a href="/projects" class="more-projects-link">
    zie meer
    <svg
      xmlns:xlink="http://www.w3.org/1999/xlink"
      xmlns="http://www.w3.org/2000/svg"
      width="24"
      height="24"
      viewBox="0 0 24 24"
      fill="none"
      stroke="currentColor"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    >
      <path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path>
    </svg>
  </a>
  <article>
    <picture>
      <img src={africanairDark} alt="" />
      <span>Svelte</span>
    </picture>
    <h4>
      <a href="https://africanair-dev.netlify.app/" class="project-link" target="_blank">
        Africanair.org
      </a>
    </h4>
    <p>
      Doorontwikkeling voor het KNMI waarmee luchtkwaliteitsmetingen in
      Afrikaanse steden toegankelijk en begrijpelijk worden gevisualiseerd.
    </p>
  </article>
</section>

<style>
  section {
    display: grid;
    gap: 0.5rem;
    grid-template-columns: 1fr max-content;
    align-items: center;

    h3 {
      font-size: var(--font-l);
      color: var(--content);
    }

    .more-projects-link {
      color: var(--content-muted);
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 0.25rem;

      svg {
        width: 20px;
        height: 20px;
      }

      &:hover {
        color: var(--content);
      }
    }

    article {
      display: grid;
      grid-column: 1 / 3;
      container-type: inline-size;
      align-items: center;
      position: relative;
      grid-template-columns: 1fr max-content;
      grid-template-areas:
        "img img"
        "title technology"
        "description description";

      picture {
        grid-area: img;
        margin-bottom: 0.5rem;
        position: relative;
        margin-inline: -1rem;

        img {
          display: block;
          background-color: var(--bg-light);
          max-width: 100%;
          transition: 0.1s;
        }

        @container (width > 500px) {
          overflow: hidden;
          margin-inline: 0;
          border-radius: 0.75rem;
        }
      }

      h4 {
        grid-area: title;
        color: var(--content);
        font-size: var(--font-m);

        a {
          color: var(--content);
          text-decoration: none;

          &::after {
            content: "";
            position: absolute;
            inset: 0;
          }
        }
      }

      p {
        grid-area: description;
        grid-column: 1 / 3;
      }

      span {
        grid-area: technology;
        background-color: var(--bg);
        padding: 0.25rem 0.5rem;
        font-size: var(--font-xs);
        border-radius: 99rem;
        display: flex;
        align-items: center;
        gap: 0.25rem;
        position: absolute;
        bottom: 0.5rem;
        left: 0.5rem;
      }

      &:hover {
        img {
          scale: 1.05;
        }

        h4 {
          text-decoration: underline;
        }
      }
    }
  }
</style>
