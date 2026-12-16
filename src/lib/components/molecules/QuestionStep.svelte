<script>
  let { number, total, title } = $props()
</script>

<div class="step" id="question-{number}">
  <fieldset>
    <legend>#{number} {title}</legend>

    <div class="answers">
      {#each ['Yes', 'No', 'Unclear'] as option (option)}
        <label>
          <input type="radio" name="question-{number}" value={option.toLowerCase()} />
          {option}
        </label>
      {/each}

      <label>
        <span class="visually-hidden">Note for question {number}</span>
        <textarea name="note-{number}" rows="1" placeholder="Add a note.."></textarea>
      </label>
    </div>
  </fieldset>

  <nav>
    <a href={number > 1 ? `#question-${number - 1}` : undefined}>
      <span class="visually-hidden">Previous question</span> ←
    </a>
    <span>{number}/{total}</span>
    <a href={number < total ? `#question-${number + 1}` : undefined}>
      <span class="visually-hidden">Next question</span> →
    </a>
  </nav>
</div>

<style>
  .step {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  fieldset,
  nav {
    background: var(--blue-100);
    border: 1px solid var(--grey-500);
    border-radius: 1rem;
  }

  fieldset {
    margin: 0;
    padding: 1rem;
  }

  legend {
    float: left;
    width: 100%;
    margin-bottom: 1rem;
  }

  .answers {
    clear: both;
    display: grid;
    gap: 0.25rem;
    padding: 0.75rem;
    border-radius: 0.75rem;
    background: var(--background-color-primary);
  }

  label {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    min-height: 2.75rem;
  }

  textarea {
    width: 100%;
    padding: 0.75rem;
    border: 0;
    border-radius: 0.75rem;
    background: var(--orange-100);
    font: inherit;
    field-sizing: content;
  }

  nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: auto;
  }

  a {
    display: grid;
    place-items: center;
    min-width: 2.75rem;
    min-height: 2.75rem;
  }

  a:not([href]) {
    opacity: 0.3;
  }

  .visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }
</style>