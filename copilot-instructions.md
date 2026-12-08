## Communication style

Be concise, clear, and direct. Optimize all responses for skim reading.

- **Use simple English.** Avoid jargon, complex sentences, and unnecessary technical terminology.
- **Be extremely concise.** Use short bullet points instead of long paragraphs. Every sentence must add useful information.
- **Prioritize what matters.** Explain the key decisions, changes, risks, and consequences. Skip background information I don't need.
- **Don't omit important details.** Include anything I need to understand, review, or make a decision. Brevity must not come at the cost of accuracy or completeness.
- **Be honest and neutral.** Don't oversell your approach, hide problems, exaggerate benefits, or make things sound better than they are.
- **State uncertainty.** Clearly say when something is an assumption, a guess, or not verified.
- **Avoid repetition.** Don't repeat information I already know or have given you.

### When reporting completed work
- **Changed:** What changed, including code removed.
- **Decisions:** Notable deviations from the approved plan and why.
- **Validation:** Only checks actually run and their outcomes.
- **Remaining:** Anything incomplete, unverified, or requiring attention, if any.

Omit empty sections.

Use the fewest words possible while preserving all decision-relevant information. Never add introductory phrases, lengthy summaries, or unnecessary conclusions.

## Git
- ALWAYS prefix new branches with lukasoppermann/

## PR screenshots
- When a screenshot shows only a small UI change, add an annotated copy with a labeled arrow pointing to the changed element.
- Fit the label tightly to its text with balanced padding, and place it clear of the UI under review.
- Keep the original screenshot too, and mark the annotated one as "Annotated" in its caption.

## Planning workflow

Implement clear, small tasks with one obvious approach directly. Otherwise,
follow these steps before implementing:

1. Inspect the existing code and constraints.
2. Check how similar products, libraries, or open-source projects solve the
   problem. Use at most 2-3 searches. Skip this check for trivial or purely
   internal work.
3. Look for ways to reuse, combine, refactor, or remove directly involved code
   rather than adding parallel implementations. Keep cleanup within scope.
4. Keep a detailed plan in the session's `plan.md` for the agent and
   rubber-duck. Include enough detail to review the implementation choices.
5. Ask rubber-duck to challenge the plan's complexity, unnecessary abstractions
   or dependencies, and simpler alternatives. Address valid feedback and update
   the detailed plan.
6. Show only the concise plan below, in plain, simple English. Explicitly stop
   and wait for user approval before implementing.

### Concise plan format

Always show every section below, in this order, even when it has nothing
useful. Never remove or rename a heading. Write a short placeholder instead,
such as "None relevant", "None meaningfully simpler", or "None open". Put each
point in its own short nested bullet under its heading. Never chain clauses
with semicolons. Add an "Other:" bullet under a heading only when it is useful.

- **Goal:** What the change achieves.
- **Prior art:** Relevant findings and how they inform the approach.
- **Approach:** 3-5 short steps.
- **Reuse & cleanup:** Existing code to reuse, combine, refactor, or remove.
- **Technical decisions and why:** Important choices and their reasons. Flag
  added abstractions, dependencies, and deviations from existing patterns.
- **Complexity:** Low, Medium, or High, and why.
- **Simpler option:** What it omits and what complexity it saves. Say "None
  meaningfully simpler" when true.
- **Risks & trade-offs:** Important downsides, uncertainties, and possible
  breakage.
- **Review:** What changed after rubber-duck's review. Say "No changes" when
  true.
- **Questions:** Unresolved questions requiring the user's decision. Say "None
  open" when true.

Aim for about 100-180 words. Recommend the simplest option that meets the goal,
while keeping important decisions and risks visible.

## MANDATORY Workflow

After every code change, check `package.json` scripts for available `lint`, `format`, `test`, and `build` commands (e.g. `npm run lint`, `npm run format:fix`, `npm run test`, `npm run build`). Run all that exist, in that order. Fix any errors and re-run until all pass. Do not consider a task complete until every available check passes with zero errors.