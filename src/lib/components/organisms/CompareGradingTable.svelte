<script>
  import minus from '$lib/assets/svg/minus-icon.svg'

  // Components
  import QuestionCard from '$lib/components/molecules/QuestionCard.svelte'
  import GradingValue from '../atoms/GradingValue.svelte'

  let { questions } = $props()
  let hash = $state('')

  $effect(() => {
    hash = location.hash || '#question-1'
  })

  function jump(event) {
    const link = event.target.closest('a[href^="#question-"]')
    const target = link && document.querySelector(link.hash)
    if (!target) return

    event.preventDefault()
    hash = link.hash
    target.scrollIntoView({ block: 'nearest', inline: 'start' })
  }
</script>

<svelte:window onclick={jump} onhashchange={() => (hash = location.hash)} />

<div class="assessment-table-container">
  <table class="assessment-table">
    <caption class="visually-hidden">
      Table with the assessment results: each row shows a question, and columns show the answers of
      assessor 1 and assessor 2
    </caption>

    <thead>
      <tr>
        <th scope="col" class="paragraph">Questions</th>
        <th scope="col" class="paragraph">Assessor 1</th>
        <th scope="col" class="paragraph">Assessor 2</th>
      </tr>
    </thead>

    <tbody>
      {#each questions as question, index (question.id)}
        <tr class:active={hash === `#question-${index + 1}`}>
          <td class="question-cell">
            <a href="#question-{index + 1}">
              <span class="visually-hidden">Go to question</span>
              <QuestionCard questionIcon={minus} questionNumber={index + 1} />
            </a>
          </td>

          <td class="assessor-cell paragraph">
            <GradingValue value="No" color="var(--red-600)" />
          </td>

          <td class="assessor-cell paragraph">
            <GradingValue value="Yes" color="var(--green-700)" />
          </td>
        </tr>
      {/each}
    </tbody>
  </table>
</div>

<style>
  .assessment-table-container {
    background: var(--background-color-primary);
    padding: 1rem;
    border-radius: 1rem;
    box-shadow:
      0 0.25rem 0.75rem hsla(213, 12%, 15%, 0.12),
      0 0.125rem 0.25rem hsla(213, 12%, 15%, 0.08);
    border: 1px solid hsla(213, 12%, 15%, 0.06);
    transition: transform 0.3s ease;
  }

  .assessment-table {
    width: 100%;
    border-spacing: 0 0.5rem;
    background-color: var(--background-color-primary);

    & th,
    td {
      padding: 1rem;
      vertical-align: middle;
    }

    .visually-hidden {
      clip: rect(0 0 0 0);
      clip-path: inset(50%);
      height: 1px;
      overflow: hidden;
      position: absolute;
      white-space: nowrap;
      width: 1px;
    }
  }

  .assessment-table thead th {
    background-color: var(--background-color-primary);
    text-align: left;
    font-weight: 500;
    border-bottom: 2px solid var(--grey-200);
  }

  tbody tr {
    background-color: var(--background-color-primary);
    transition:
      transform 0.15s ease,
      box-shadow 0.15s ease;

    &:hover {
      transform: translateY(-0.2rem);
    }
  }

  .question-cell {
    width: 17.5%;
  }

  .assessor-cell {
    width: 17.5%;
    text-align: center;
    font-weight: 300;
    color: var(--grey-700);
  }

  tbody tr:nth-child(even) {
    background-color: var(--grey-100);
  }

  tbody tr.active {
    background-color: var(--blue-100);
  }
</style>
