<script>
  import { onMount } from "svelte";

  onMount(() => {
    const html = document.documentElement;
    if (window.matchMedia("(prefers-color-scheme: light)").matches) {
      html.classList.add("light");
    } else {
      html.classList.add("dark");
    }
  });

  function toggleTheme() {
    const html = document.documentElement;
    html.classList.toggle("light");
    html.classList.toggle("dark");
  }
</script>

<button title="Change theme" id="theme-switch" onclick={toggleTheme}>
  <svg
    width="24"
    height="24"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
    stroke-linecap="round"
    stroke-linejoin="round"
  >
    <circle class="sun-circle" cx="12" cy="12" r="4"></circle>
    <g class="sun-rays">
      <path d="M12 2v2"></path>
      <path d="M12 20v2"></path>
      <path d="m4.93 4.93 1.41 1.41"></path>
      <path d="m17.66 17.66 1.41 1.41"></path>
      <path d="M2 12h2"></path>
      <path d="M20 12h2"></path>
      <path d="m6.34 17.66-1.41 1.41"></path>
      <path d="m19.07 4.93-1.41 1.41"></path>
    </g>

    <path class="moon-icon" d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z"></path>
  </svg>
</button>

<style>
  button {
    display: none;
    border: none;
    margin-left: auto;
    cursor: pointer;
    padding: 0.25rem;
    border-radius: 0.5rem;
    align-self: start;
    background: none;

    svg {
      display: block;
    }

    &:hover {
      background-color: var(--bg);
      color: var(--primary);
    }
  }

  @supports (color-scheme: dark light) {
    button {
      display: block;
    }
  }

  @media (prefers-color-scheme: light) {
    .sun-circle,
    .sun-rays {
      opacity: 0;
    }
    .moon-icon {
      opacity: 1;
    }
  }

  @media (prefers-color-scheme: dark) {
    .sun-circle,
    .sun-rays {
      opacity: 1;
    }
    .moon-icon {
      opacity: 0;
    }
  }

  :global(html.light) {
    .sun-circle,
    .sun-rays {
      opacity: 0;
    }
    .moon-icon {
      opacity: 1;
    }
  }

  :global(html.dark) {
    .sun-circle,
    .sun-rays {
      opacity: 1;
    }
    .moon-icon {
      opacity: 0;
    }
  }
</style>
