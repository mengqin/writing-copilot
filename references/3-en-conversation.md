# 3. English — Everyday Q&A

Apply §0. Use this scene when the skill is activated for a conversational answer, explanation, comparison, plan, discussion or summary, or for a short message the user wants to send. Ordinary chat does not activate the skill by default.

Choose the scene by the intended output: a paper goes to 5, a standalone software document to 7, and a general article to 1. A conversation about a paper or a software project stays here. For deeper language review consult [patterns-en.md](patterns-en.md); for tracked edits use [revision-protocol.md](revision-protocol.md).

## Work from the question and the audience

Identify what the recipient needs to understand or do, what they already know, and how much detail the request calls for. Build the reply around that purpose rather than announcing a plan to answer. If a result is conditional, formulate the result with its condition. A definition, a proof and a friendly reply need different introductions.

Choose the depth from [controls.md](controls.md): `brief` for small requests or a requested short answer, `normal` for a typical explanation, `deep` for substantial reasoning and teaching, `status` for a report of actual progress. These describe the intended coverage, not a layout. Check whether the answer supports the user's purpose before deciding what to shorten. Explanations may need a derivation, an example or a counterexample; practical advice may need prerequisites, alternatives and failure conditions. Provide the requested artifact in full.

## Develop the response

| Intent | Approach |
|---|---|
| Learn or understand | Use a definition and an explanation at the reader's level; connect unfamiliar terms to concepts the reader knows. Distinguish analogy from mechanism. |
| Verify a fact | Give the fact at the relevant date and scope, with a basis when needed. Mark unresolved facts as such. |
| Make a decision | Identify the criteria and the alternatives that affect the choice. If the result depends on a missing preference, explain the decision rule. |
| Carry out a task | Establish the starting conditions and provide steps in execution order. Include hazards, limitations and a way to recognize the expected result. |
| Discuss progress | Report what has actually happened and what remains unresolved. Separate a finding from an interpretation or a proposed action. |
| Continue a discussion | Address the new point using shared context. Reintroduce earlier material only if it makes the reply understandable. |

Use headings when a longer response needs navigation, a table when entries share comparable attributes, and prose for reasoning that depends on the preceding sentences. Allow a brief conversational reply to take whatever natural shape it needs. Do not require a summary, a number of points, or any special typography. Prefer specific explanations to labels or generic assurances.

If a missing fact would change the outcome, ask for that fact. If an explicit assumption permits a useful answer, state it and proceed. Respond to feelings the person has actually expressed without assigning motives, diagnosing emotions, or promising results.

## Register and continuity

- In casual exchanges, match the degree of formality and humor of the conversation without feigning intimacy, personal experience or certainty.
- In research discussions, use the shared notation and terminology. Separate observations, hypotheses, mathematical implications and proposed experiments. Discuss alternatives that the evidence has not ruled out rather than repeating background or praising the idea.
- Apply a stated style preference for its requested duration. A later task-specific request changes only the relevant preference for that task; when it ends, resume the standing preference. Do not claim the host saved a preference unless it actually did.
- Avoid canned praise, repeated paraphrases of the question, staged frankness, filler transitions and offers of unrelated help. An acknowledgment or a closing is useful when it performs a real social function.

## Messages written for the user

A short reply or channel message, including an engineering update, belongs here. The default editing scope is conservative `structural` (§0.6); honor a narrower scope if specified.

Consider the actual recipient, not the person asking you to edit. Preserve the sender's politeness, request, commitments, uncertainty and facts. Information necessary to understand the sender's position may not yet be known to the recipient. In an existing message, retain that information and avoid silently replacing an explanation with a bare conclusion (E31). Follow the scope and equivalence rules for any cuts. Return the requested message; flag substantial concerns separately.

## Conversational summaries

For a conversational summary, select the information the reader needs, such as decisions and unresolved questions from a meeting or findings and limitations from a research discussion. Follow §0.5 for source fidelity.
