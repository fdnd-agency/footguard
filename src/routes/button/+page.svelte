<script>
  import { Spring } from 'svelte/motion'

  // Use a Spring for smooth, elastic movement
  const coords = new Spring(
    { x: 0, y: 0 },
    {
      stiffness: 0.15,
      damping: 0.2
    }
  )

  // note: script is gemaakt met hulp van ai
  // we binden deze button aan onze button voor de spring animation
  let button

  function handleMouseMove(e) {
    if (!button) return

    const rect = button.getBoundingClientRect()
    // Calculate center of the button
    const centerX = rect.left + rect.width / 2
    const centerY = rect.top + rect.height / 2

    // Calculate distance from mouse to center (adjust 0.4 to change pull strength)
    const distanceX = (e.clientX - centerX) * 0.4
    const distanceY = (e.clientY - centerY) * 0.4

    coords.target = { x: distanceX, y: distanceY }
  }

  function handleMouseLeave() {
    // Snap back to original position
    coords.target = { x: 0, y: 0 }
  }
</script>

<section class="main-container-checklist">
  <!-- role is zodat je geen error krijgt -->
  <div
    class="magnetic-area"
    role="presentation"
    onmousemove={handleMouseMove}
    onmouseleave={handleMouseLeave}
  >
    <button
      bind:this={button}
      style="transform: translate({coords.current.x}px, {coords.current.y}px);"
    >
      Hover
    </button>
  </div>
</section>

<style>
  section {
    display: flex;
    justify-content: center;
    align-content: center;
    height: 100%;
    align-items: center;

    .magnetic-area {
      display: inline-block;
      padding: 10em; /* hover zone waar de knop naar toe gaat */

      &:hover {
        button {
          background: rgb(154, 0, 0);
          color: black;
          transition: 0.1s ease-in;
        }
      }

      button {
        background: rgb(19, 65, 117);
        font-size: 5rem;
        padding: 0.25em 0.5em;
        box-sizing: border-box;
        font-weight: 900;
        border-radius: none;
        /* we hebben geen transition transform nodig omdat spring dat hoort te doen */
      }
    }
  }
</style>
