<script>
  // custom variables for reuse
  const { questionNumber, questionName, questionTitle } = $props()
</script>

<fieldset class="form-item">
  <legend class="question-title h5">
    <span class="question-id">{questionNumber} # - </span>
    {questionTitle}
  </legend>

  <div class="radio-buttons">
    <label class="question-label paragraph">
      <input type="radio" name={questionName} value="Yes" required />
      Yes (+)
    </label>

    <label class="question-label paragraph">
      <input type="radio" name={questionName} value="No" />
      No (-)
    </label>

    <label class="question-label paragraph">
      <input type="radio" name={questionName} value="Unclear" />
      Unclear (?)
    </label>
  </div>

  <details>
    <summary class="paragraph">Add a note...</summary>
    <textarea class="paragraph" rows="3" cols="10" placeholder="Notes..."></textarea>
  </details>
</fieldset>

<style>
  fieldset {
    border: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: var(--spacing-md);
    background-color: var(--grey-100);
    padding: var(--spacing-md);
    border-radius: var(--radius-lg);

    .question-id {
      color: var(--grey-700);
    }
  }

  .question-title {
    color: var(--blue-700);
    font-weight: 400;
    background-color: var(--blue-100);
    padding: var(--spacing-xs);
    border-radius: var(--radius-lg);
    float: left;
  }

  textarea {
    resize: none;
    border-radius: var(--radius-lg);
    padding: var(--spacing-xs);
    border: 1.5px solid var(--blue-300);
    margin-top: var(--spacing-xs);
  }

  .question-label {
    display: flex;
    flex-direction: row;
    gap: var(--spacing-xs);
    color: var(--blue-700);
    cursor: pointer;
    padding: var(--spacing-xs);
    align-items: center;
  }

  .question-label:hover {
    color: var(--main-text-color-light);
    border-radius: var(--radius-lg);
    background-color: var(--grey-200);
    padding: var(--spacing-xs);
  }

  .radio-buttons {
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: var(--spacing-xs);
    background-color: var(--blue-100);
    padding: var(--spacing-xs);
    border-radius: var(--radius-lg);
  }

  .radio-buttons input[type='radio'] {
    accent-color: var(--orange-700);
    height: 15px;
    width: 15px;
    display: flex;
    flex-direction: row;
    justify-content: center;
  }

  .radio-buttons label:has(input[type='radio']:checked) {
    color: var(--main-text-color-light);
    border-radius: var(--radius-lg);
    background-color: var(--orange-400);
    padding: var(--spacing-xs);
  }

  details textarea {
    width: 100%;
  }

  details > summary {
    list-style: none;
    cursor: pointer;
    color: var(--blue-700);
  }

  details summary {
    padding: var(--spacing-xs);
    background-color: var(--orange-100);
    border-radius: var(--radius-lg);

    &:hover {
      background-color: var(--orange-400);
      color: var(--main-text-color-light);
    }
  }
</style>
