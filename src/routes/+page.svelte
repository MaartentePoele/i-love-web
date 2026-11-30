<script>
  import Education from "#lib/components/Education.svelte";
  import HeroSection from "#lib/components/HeroSection.svelte";
  import Projects from "#lib/components/Projects.svelte";
  import TechStack from "#lib/components/TechStack.svelte";
</script>

<main>
  <HeroSection />
  <Projects />
  <TechStack />
  <Education />
</main>

<style>
  main {
    display: grid;
    padding: 0 1rem;
    gap: 2rem;
  }
</style>
