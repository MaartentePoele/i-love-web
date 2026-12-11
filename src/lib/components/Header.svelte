<script>
  import ThemeSwitch from "#lib/components/ThemeSwitch.svelte";
  import { page } from "$app/state";
</script>

<header class="site-header">
  <nav>
    <a href="/" class:active={page.url.pathname === "/"}>home</a>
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
      position: relative;

      a {
        color: var(--content-muted);
        text-decoration: none;
        padding: 0.25rem 0.5rem;
        z-index: 1;
        border-radius: 0.5rem;

        /* Baseline fallback */
        &:hover,
        &:focus-visible,
        &.active {
          background-color: var(--bg);
        }
      }

      /* Progressive enhcement for anchor positioning */

      @supports (position-anchor: --link) and (inset: anchor(inside)) and
        (anchor-name: --link) {
        &::before {
          content: "";
          position: absolute;
          position-anchor: --link;
          inset: anchor(inside);
          background-color: var(--bg);
          border-radius: 0.5rem;
          pointer-events: none;

          @media (prefers-reduced-motion: no-preference) {
            transition: inset 0.25s ease;
          }
        }

        /* Anchors to active link when no link is hovered or focused */
        &:not(:has(a:hover, a:focus-visible)) a.active {
          anchor-name: --link;
        }

        a {
          /* Disables baseline fallback */
          &:hover,
          &:focus-visible,
          &.active {
            background-color: transparent;
          }

          /* Moves anchor to currently hovered or focused link */
          &:hover,
          &:focus-visible {
            anchor-name: --link;
          }
        }
      }
    }
  }
</style>
