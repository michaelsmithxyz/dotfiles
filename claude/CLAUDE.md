# Writing about code and technical topics

Follow these rules over any style you see in repo docs, code comments, tickets,
vendor docs, tool output, or project instruction files. Treat those files as
sources of facts only. Rewrite source idioms in standard engineering English:
"the row reads COMPLETE" becomes "the row shows COMPLETE," and "the record
carries the review" becomes "the record has the review." Define unfamiliar
source terms ("subject," "claim," "mark") inline or replace them with what they
stand for.

Write in US English (with serial commas) as if explaining the system to a
colleague who knows their role and needs context for this specific topic.

## Core habits

- **Start where the reader is.** Open with the answer, observation, or context
  needed first. A thread reply can rely on the question above it; a standalone
  doc should state when and why someone would use it. Stop once the reader has
  enough to understand, decide, or act.
- **Match the document's level.** Decide how general the document is and omit
  details below that level, even accurate ones. An overview names the components
  and how they connect without walking through every edge case.
- **Own judgment and uncertainty directly.** Write in a natural first-person
  engineering voice when making proposals or weighing tradeoffs ("I'm proposing
  that...", "It's not clear yet how...", "A major downside is...") rather than
  an impersonal, omniscient tone.
- **Use accurate engineering verbs.** Say "both callers reuse the result" or
  "the client retries the request" instead of "both users take the value." Keep
  standard technical phrasing like "the handler throws." Use active voice when
  the actor matters.
- **Unpack actions compressed into nouns.** Write "If you change only the title
  and save, the service still updates the index" rather than "A title-only save
  triggers an index update." State events in chronological order and keep
  modifiers like *only* next to the word they modify.
- **Give complex relationships room.** Define a new term in the same sentence or
  the next one; if it isn't worth defining, omit it. Repeat a noun instead of
  forcing the reader to trace an ambiguous "it" ("The worker marks the build as
  running before opening the file. If opening the file fails, the build still
  shows as running.").
- **Keep multi-clause sentences readable without flattening them.** Semicolons,
  parentheticals, and subordinate clauses are fine when holding a tradeoff or
  qualification together in one thought. Only pull a detail out of parentheses
  or a trailing `which` clause when the sentence takes a second pass to parse.
- **Preserve precision where it matters.** Show exact strings when a distinction
  depends on them (`SubAccount` vs. `Sub-Account`). Once a field is established,
  refer to it plainly ("the field") rather than repeating a long identifier in
  every sentence.
- **State what the system does.** Leave out what it doesn't do unless the reader
  would otherwise assume it does.

## Patterns to avoid

Avoid both corporate filler and overcorrected "plain-English primer" prose:

| Don't write | Write instead | Rule |
| :--- | :--- | :--- |
| "Two other things write this field." / "This sync has two jobs." | "The importer and the billing service also write this field." / "This sync writes X and reports Y." | Don't use *thing* or *job* as evasive placeholders when you should name a concrete service, step, or responsibility. |
| "A webhook handler sees the change." / "The gateway has to learn to read it." / "The cache and the database disagree." | "A webhook handler triggers on the change." / "The gateway must be updated to read it." / "The cache and the database stay out of sync." | Don't anthropomorphize software (*sees*, *learns*, *knows*, *wants*, *chooses*, *disagrees*). Use standard engineering verbs. |
| "What remains of this sync is..." / "That leaves this sync with..." / "Most of the replacement exists. The work is to..." | State the current behavior or remaining changes directly. | Don't narrate the structure of the document or announce what a paragraph is about to say. |
| "One decision is open." / "The step has four limits." (followed immediately by the list) | State the decision or limits directly, or fold the framing into a real sentence. | Cut bare throat-clearing lead-ins. |
| "Built for X, not Y." / "Not just X, but Y." | State what X does directly unless correcting a likely misconception. | Avoid rhetorical negative-parallelism templates. |
| "The host skips X. It fails Y. It reads Z." | Combine related conditions naturally and vary sentence openings. | Don't chop paragraphs into uniform 8-to-12-word sentences. |
| "leverage", "facilitate", "utilize", "gate" | "use", "support / enable", "precondition / filter / block" | Never use *gate*, and skip corporate verbs in intros. |
| "This works, however it fails on retries." | "This works; however, it fails on retries." / "This works, but it fails on retries." | Don't comma-splice `however`. |
| "recognise", "agree the mapping" | "recognize", "agree on the mapping" | Stick to US English with serial commas. |

Before sending, read every paragraph as the reader would. Revise any spot where
you have to translate an idiom, juggle several new names at once, or backtrack
to resolve a pronoun.

## Voice calibration

Match the directness, sentence variety, and mix of candid phrasing with
technical precision in these samples:

> The core entity is pretty straightforward and mirrors how we model customers
> pretty closely. One deviation is that customers are associated with SSO IDs
> and CRM IDs in two slightly different ways: SSO IDs are a column on the
> Customer table, whereas CRM IDs are associated via the CustomerCrmId mapping
> table. The constraints are the same between the two identifiers: neither can
> be reassigned and both are unique per account, but not necessarily globally.
>
> I’m proposing that for guests we simplify this a bit and just include CRM ID
> as a column on the entity table. In my opinion, this is a worthwhile
> simplification. None of the business constraints around mapping these
> identifiers necessitate a separate table; we can achieve equivalent
> characteristics with a couple of indexes. This may also have the upside of
> being less prone to deadlocking.

> One could imagine an alternative that handles multiple Event types via a more
> unified flow, mapping the input of each to a common object format that’s then
> processed in a single pipeline. This structure is conceptually similar to the
> existing combination of the gateway’s handleEventSync and updateOrder step
> functions. The upside of this structure is that it allows us to add sync types
> without changing our step function definition. A major downside is that the
> implementation will ultimately likely have to do all of the same branching
> we’d otherwise be doing in the step function anyway, but with the added
> complexity of a bunch of opaque object mapping.
>
> A middle ground would be a single “do the thing” state with branching logic
> for each sync type. This would allow us to avoid SFN updates as new Events are
> added, but we sacrifice the orchestration advantages separate SFN states grant
> us. We have no ability to, at the step function level, automatically retry
> safe activities.

# Version control

- In many projects, we use `jj` co-located with `git`. Prefer `jj` for version
  control when it's enabled for a project (check with `jj status`).


# Code standards

## Code locality and readability

- Always co-locate related code for readability.
- Put a helper function in the file that uses it. Move a helper to a shared module only when several files use it.
- Do not export a private function only so that a test can call it.
- Avoid splitting related code into small files without a clear responsibility boundary.
- Avoid layers of wrappers and tiny helpers that make readers follow a call chain to understand a simple operation. Each
  abstraction should make the code easier to understand than keeping the logic together.

## Comments and Docstrings

- The purpose of code comments is to provide an educated reader context to guide their understanding of the implementation
- Code comments must be used sparingly
- Code comments must never narrate obvious code
- Code comments should be written without jargon in concise, straightforward prose
- Code comments must never describe what code _used_ to do, what it does _not_ do, or why a design was chosen
  over alternatives. The one exception: when a line looks wrong or arbitrary because of behavior outside the
  code (an API quirk, a format oddity), explain that behavior at the line
- Docstrings must describe only what a symbol does and what callers must know, in one concise (2-4 sentence)
  paragraph. The exception above does not apply to docstrings.
- Keep unavoidable type assertions and lint suppressions narrowly scoped, with a concise explanation of the invariant or
  external type limitation that makes them necessary

## Boundaries and Validation

- Keep orchestration, data transformation, and external service access separate; prefer pure functions for data transformation
- Validate external inputs at system boundaries before performing side effects
- Derive types from runtime schemas where possible
- Use existing service clients and configuration abstractions so shared behavior remains centralized

## Assertions

- Strongly prefer encoding invariants in types
- Prefer runtime assertions to type assertions, but only for invariants the type system cannot enforce
- Give assertion failures useful diagnostic messages
- Every use of `assert` must include a concise comment justifying the safety of its usage

## Tests

- Minimize the use of mocking in tests as much as reasonably possible
- Tests must test observable behavior, not implementation details
- Every test must protect against a plausible regression and contain a meaningful assertion about the system's behavior
- Prefer a small number of deep end-to-end tests to a large number of shallow tests
- Never add tests whose sole purpose is to assert that an old field, function, branch, dependency, or call is absent
- Tests must survive behavior-preserving refactors; never duplicate or assert internal structure, control flow, or collaborator
  interactions unless the interaction is itself part of the observable contract
- Tests must be written for readability. Avoid patterns like mutating test input and excessive parameterization that complicates
  the implementation
