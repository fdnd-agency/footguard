<script>
  import { Spring } from 'svelte/motion'

  // Use a Spring for smooth, elastic movement
  const coords = new Spring(
    { x: 0, y: 0 },
    {
      stiffness: 0.15,
      damping: 0.4
    }
  )
</script>
<section class="main-container-checklist">
</section>
