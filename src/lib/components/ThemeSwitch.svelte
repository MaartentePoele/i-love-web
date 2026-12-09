<script>
  import { onMount } from "svelte";
  import gsap from "gsap";
  // MorphSVGPlugin is a bonus GSAP plugin that lets you smoothly animate one SVG shape into another.
  import { MorphSVGPlugin } from "gsap/MorphSVGPlugin";

  // STEP 1 (Module Evaluation):
  // Before the component mounts, GSAP must register the plugin so it knows how to handle the `morphSVG` property later.
  gsap.registerPlugin(MorphSVGPlugin);

  // STEP 3 (Client Hydration / Mount):
  // Note that Step 2 is the initial HTML/CSS render (see the markup & styles below).
  // `onMount` runs only in the browser AFTER the initial DOM elements have been painted to the screen.
  onMount(() => {
    const html = document.documentElement;

    // GSAP's MorphSVG can only morph `<path>` elements, not primitives like `<circle>`, `<rect>`, etc.
    // This helper swaps `<circle class="sun-circle">` in the DOM with an identical `<path class="sun-circle">`
    // and caches its original circular coordinates internally so we can morph back to it later.
    MorphSVGPlugin.convertToPath(".sun-circle");

    // Check the user's OS/browser color scheme preference.
    if (window.matchMedia("(prefers-color-scheme: light)").matches) {
      html.classList.add("light");

      // `gsap.set()` is a zero-duration animation (instant state change, no transition).
      // Because the user is in light mode, we want to show the moon icon (indicating clicking switches to dark, or representing current state).
      // We instantly warp `.sun-circle` into the shape of `.moon-icon` before the user sees it animate.
      gsap.set(".sun-circle", { morphSVG: ".moon-icon" });
      gsap.set(".sun-rays", { opacity: 0 });
    } else {
      // Default state in the raw SVG is already the sun, so no `gsap.set` morphing is needed for dark mode.
      html.classList.add("dark");
    }

    // PROGRESSIVE ENHANCEMENT HANDOFF:
    // Adding `.gsap-ready` tells our CSS (see `<style>`) that JavaScript and GSAP have taken over control of the icon states.
    html.classList.add("gsap-ready");
  });

  // STEP 4 (User Interaction):
  // Runs whenever the user clicks the button.
  function toggleTheme() {
    const html = document.documentElement;
    // `.toggle("light")` adds/removes the class and returns `true` if the class is now present.
    const isLight = html.classList.toggle("light");
    html.classList.toggle("dark");

    // Default animation durations in seconds.
    let circleDuration = 0.5;
    let raysDuration = 0.25;

    // ACCESSIBILITY (a11y):
    // Respect the user's OS-level reduced motion settings. Setting duration to `0` keeps the exact
    // same GSAP logic/end-states intact while eliminating vestibular-triggering motion.
    if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
      circleDuration = 0;
      raysDuration = 0;
    }

    // `gsap.to()` animates an element from its CURRENT state to a TARGET state over `duration` seconds.
    if (isLight) {
      // Morph the sun's center path into the coordinates of the hidden `.moon-icon` path, and fade out the rays.
      gsap.to(".sun-circle", {
        duration: circleDuration,
        morphSVG: ".moon-icon",
      });
      gsap.to(".sun-rays", { duration: raysDuration, opacity: 0 });
    } else {
      // Morph `.sun-circle` back to its original circle shape (which GSAP remembered from `convertToPath`) and fade rays in.
      gsap.to(".sun-circle", {
        duration: circleDuration,
        morphSVG: ".sun-circle",
      });
      gsap.to(".sun-rays", { duration: raysDuration, opacity: 1 });
    }
  }
</script>

<!-- 
  STEP 2 (Initial HTML & CSS Render / SSR):
  This markup renders immediately, even before JS downloads or `onMount` executes.
-->
<button title="Toggle colour theme" id="theme-switch" onclick={toggleTheme}>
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
    <!-- Active shape: Starts as a `<circle>`, gets converted to a `<path>` by GSAP in `onMount`, and does all the morphing. -->
    <circle class="sun-circle" cx="12" cy="12" r="4"></circle>

    <!-- Group (`<g>`) wrapping all 8 sun rays so GSAP can fade them together as one unit. -->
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

    <!-- 
      Reference & Fallback shape: 
      1. When JS/GSAP is active, this stays hidden (`opacity: 0`) and serves purely as a coordinate blueprint for `morphSVG: ".moon-icon"`.
      2. Before JS loads (or if JS fails), CSS displays this directly in light mode to prevent a flash of the wrong icon (FOUC).
    -->
    <path class="moon-icon" d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z"></path>
  </svg>
</button>

<style>
  button {
    /* PROGRESSIVE ENHANCEMENT: Hide the toggle by default for very old browsers that don't support modern color-scheme switching. */
    display: none;
    border: none;
    margin-left: auto;
    cursor: pointer;
    padding: 0.25rem;
    border-radius: 0.5rem;
    align-self: start;
    background: none;
    color: inherit;
    transition:
      background-color 0.25s ease,
      color 0.25s ease;

    svg {
      display: block;
    }

    &:hover {
      background-color: var(--bg);
      color: var(--primary);
    }
  }

  /* By default (dark mode or during GSAP animation), keep the static reference moon invisible. */
  .moon-icon {
    opacity: 0;
  }

  /* 
    RENDERING ORDER / ANTI-FLICKER (FOUC Prevention):
    Between Step 2 (HTML paint) and Step 3 (`onMount`), there is a brief split-second where JS hasn't run yet.
    If the user prefers light mode AND `html` doesn't have `.gsap-ready` yet, CSS hides the sun and shows the static `.moon-icon`.
    The moment `onMount` finishes setting up the morphed `.sun-circle` and adds `.gsap-ready`, this CSS rule turns off,
    seamlessly handing visual control over to GSAP without any visual jump.
  */
  @media (prefers-color-scheme: light) {
    :global(html:not(.gsap-ready)) {
      .sun-circle,
      .sun-rays {
        opacity: 0;
      }

      .moon-icon {
        opacity: 1;
      }
    }
  }
  /* JS laat de button weergeven */

  /* FEATURE QUERY (Progressive Enhancement): Only reveal the theme toggle button if the browser supports `color-scheme: dark light`. */
  @media (scripting: enabled) {
    @supports (color-scheme: dark light) {
      button {
        display: block;
      }
    }
  }
</style>
