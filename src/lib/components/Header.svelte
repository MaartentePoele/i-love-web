<script>
  import ThemeSwitch from "#lib/components/ThemeSwitch.svelte";
  import { page } from "$app/state";
</script>

<header class="site-header">
  <nav>
    <a href="/" class:active={page.url.pathname === "/"}>home</a>
    <a href="/about" class:active={page.url.pathname === "/about"}>about</a>
    <a href="/projects" class:active={page.url.pathname === "/projects"}>
      projects
    </a>
    <a href="/garden" class:active={page.url.pathname === "/garden"}>garden</a>
  </nav>

  <ThemeSwitch />
</header>

<style>
  header {
    display: flex;
    padding: 1.5rem 1rem;

    nav {
      display: flex;
      flex-wrap: wrap;

      &::before {
        content: "";
        position: fixed;
        position-anchor: --link;
        inset: anchor(inside);
        background-color: var(--bg);
        border-radius: 0.5rem;
        transition: inset 0.3s ease;
        pointer-events: none;
      }

      &:not(:has(.active, a:hover, a:focus-visible))::before {
        display: none;
      }

      a {
        color: var(--content-muted);
        text-decoration: none;
        padding: 0.25rem 0.5rem;
        z-index: 1;

        &:hover,
        &:focus-within {
          anchor-name: --link;
        }
      }
    }
  }

  nav:not(:has(a:hover, a:focus-visible)) a.active {
    anchor-name: --link;
  }
</style>
