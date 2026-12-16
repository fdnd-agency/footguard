<script>
  // Components
  import QuestionFieldset from '$lib/components/molecules/QuestionFieldset.svelte'
  import questionIcon from '$lib/assets/svg/round-question-icon.svg'

  let { article, questions } = $props()

  import { onDestroy } from 'svelte'
  import { scale, fade } from 'svelte/transition'

  let showSuccess = $state(false)
  let timeout

  function handleSubmit() {
    showSuccess = true

    clearTimeout(timeout)
    timeout = setTimeout(() => {
      showSuccess = false
    }, 5000)
  }

  onDestroy(() => clearTimeout(timeout))
</script>

<article class="questions-container">
  <h2 class="h3"><span class="">{article.id} # - </span> {article.title}</h2>

  <figure class="anwsered-questions-count-container">
    <img src={questionIcon} alt="" height="25" width="25" />
    <p class="h5 answered-questions"><span>0 of 25</span> questions answered</p>
  </figure>

  <form class="questions-form" method="post">
    <div class="questions-scroll-container">
      {#each questions as question (question.id)}
        <QuestionFieldset
          questionNumber={question.index}
          questionName={'question-' + question.index}
          questionTitle={question.question_title}
        />
      {/each}
    </div>

    <div class="buttons-container">
      <button class="form-save-button paragraph" type="button">Save</button>
      <button class="form-submit-button paragraph" type="submit">Submit</button>
      <button class="form-submit-button paragraph" type="button" onclick={handleSubmit}>Submit</button>
    </div>
  </form>
</article>

{#if showSuccess}
  <div class="success-overlay" transition:fade={{ duration: 200 }}>
    <section class="success-popup" role="status" transition:scale={{ start: 0.9, duration: 250 }}>
      <svg class="success-check" viewBox="0 0 24 24" width="96" height="96" aria-hidden="true"><path class="check-mark" d="M7.5 12.5l3 3L16.5 9" pathLength="1" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        <circle class="check-circle" cx="12" cy="12" r="10" pathLength="1" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/>
      </svg>
      <h3>Submitted successfully!</h3>
      <p class="paragraph success-note">This message will disappear automatically after 5 seconds. You don't have to do anything.</p>
    </section>
  </div>
{/if}

<style>
  .questions-container {
    height: min(75vh, 800px);
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    background: var(--background-color-primary);
    padding: var(--spacing-md);
    border-radius: var(--radius-lg);
    box-shadow:
      0 0.25rem 0.75rem hsla(213, 12%, 15%, 0.12),
      0 0.125rem 0.25rem hsla(213, 12%, 15%, 0.08);
    border: 1px solid hsla(213, 12%, 15%, 0.06);
    transition: transform 0.3s ease;
    overflow: hidden;
  }

  h2 span,
  .answered-questions span {
    color: var(--grey-500);
  }

  .anwsered-questions-count-container {
    display: flex;
    align-items: center;
    gap: var(--spacing-xs);

    span {
      font-weight: 700;
    }
  }

  .questions-form {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    overflow: hidden;
    flex: 1;
    min-height: 0;

    .questions-scroll-container {
      flex: 1;
      overflow-y: auto;
      gap: var(--spacing-md);
      display: flex;
      flex-direction: column;
      min-height: 0;
    }
  }

  .buttons-container {
    display: flex;
    justify-content: flex-end;
    gap: var(--spacing-md);
    padding: 0.1rem;
    flex-shrink: 0;

    .form-submit-button,
    .form-save-button {
      color: var(--grey-50);
      padding: var(--spacing-xs);
      border-radius: var(--radius-lg);
      width: fit-content;
      white-space: nowrap;
      font-size: clamp(16px, 1.5vw, 18px);
      transition: 0.2s ease-in-out;
      cursor: pointer;
    }

    .form-save-button {
      background-color: light-dark(var(--blue-600), var(--blue-400));
    }

    .form-submit-button {
      background-color: light-dark(var(--green-600), var(--green-400));
    }
  }

  .success-overlay {
      position: fixed;
      inset: 0;
      display: grid;
      place-items: center;
      background: hsla(213, 12%, 15%, 0.4);
      z-index: 100;
    }

    .success-popup {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: var(--spacing-md);
      text-align: center;
      width: min(90vw, 380px);
      aspect-ratio: 1;
      padding: var(--spacing-lg);
      background: var(--background-color-primary);
      border-radius: var(--radius-lg);
      box-shadow: 0 0.5rem 2rem hsla(213, 12%, 15%, 0.25);
    }

    .success-check {
      color: light-dark(var(--green-600), var(--green-400));
    }

    .success-note {
      color: var(--grey-500);
    }

    .check-mark,
    .check-circle {
      stroke-dasharray: 1;
      stroke-dashoffset: 1;
      opacity: 0;
    }

    .check-mark {
      animation: draw 0.4s ease-out 0.2s forwards;
    }

    .check-circle {
      transform: rotate(-90deg);
      transform-origin: 12px 12px;
      animation: draw 0.7s ease-in-out 0.6s forwards;
    }

    @keyframes draw {
      from {
        opacity: 1;
        stroke-dashoffset: 1;
      }
      to {
        opacity: 1;
        stroke-dashoffset: 0;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      .check-mark,
      .check-circle {
        animation-duration: 0.01s;
        animation-delay: 0s;
      }
    }
</style>
