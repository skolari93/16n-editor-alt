<script lang="ts">
  import MorphingExplanation from "./content/morphing.md";
</script>

<details>
  <summary>What is morphing mode?</summary>
  <MorphingExplanation />
</details>

<style>
  details > summary {
    font-weight: bold;
    cursor: pointer;
  }
  details {
    max-width: 80ch;
    margin: 1rem 0;
  }

  :global(details p) {
    line-height: 1.4;
  }
  :global(code) {
    font-size: 1rem;
  }
</style>
