# Clarify Decisions in Rounds

Use this interview when progress depends on a material fact or decision only the user can supply. A request for deeper questioning permits exploring consequential branches of the current design, not inventing future requirements. When the brief is already adequate, proceed without an interview.

## Build the decision tree

Identify decisions that change scope, observable behavior, acceptance criteria or a meaningful technical tradeoff the owner has reserved. Relate dependent choices to their prerequisites. Keep a compact decision ledger in the existing brief or conversation: ID, question, prerequisites, options and recommendation where supported, owner answer/status, and affected proposal sections or acceptance criteria. Use open, resolved or explicitly deferred status; deferred does not mean resolved.

Separate decisions from facts. Investigate inspectable repository or external facts within the authorized scope; use a fresh read-only worker for a bounded independent investigation when useful. Supply its question, evidence locations, source-trust boundary, permitted actions and expected evidence/limitations. It returns to the coordinator and does not interview the user, edit files or delegate. Ask the owner for facts or choices only they can supply through the entrypoint’s Grilling path. Include decision-changing cross-project coordination, release and regression constraints or conflicting owner priorities. Explain which change location depends on each answer.

## Ask the current questions

The frontier contains material questions the user can answer now, including requests for facts only they can supply. In one round, ask these independent questions together, using stable IDs and explaining what each answer changes. Offer concrete alternatives and a reasoned recommendation when evidence supports one; use an open question when the alternatives or owner intent are not yet known. Keep costs and consequences visible so a short answer is unambiguous.

Wait for the owner's actual answers before asking dependent questions. A fact investigation still running is an unsettled prerequisite; only its downstream questions wait. Continue unrelated investigation and ask other ready questions without waiting for that fact. Workers never ask the owner directly.

For example, whether a migration must run without downtime can be asked now; the acceptable duration of a maintenance window depends on permission to have one. Do not ask both as if they were independent.

## Incorporate answers

Record the answer and its effects, then recompute the frontier. Preserve existing confirmed requirements; do not reopen them without new evidence, a demonstrated conflict or an owner-requested reconsideration. Resolve a broad "yes" only when its referent is clear. Summarize ambiguous or conflicting answers as a pending question rather than choosing an interpretation.

Silence, elapsed time, an unanswered recommendation or a request to defer never accepts a choice. Explicit delegation of routine technical choices lets the coordinator decide within the existing objective and authority; record the decision and rationale. It does not resolve missing business intent, authorize extra scope or accept material risks on the owner's behalf.

An answer that materially changes requirements or the proposal invalidates affected coverage and follows the normal new-version/full-panel rules. Preserve unrelated findings and their dispositions. User answers are decision inputs, not technical proof that a disputed failure cannot occur. Technical disagreements continue through independent evidence-based cross-examination.

## Pause and finish honestly

When an answer arrives, recheck the premises of any dependent work before resuming. Honor applicable budgets across interview rounds.

Finish the interview once the user has supplied all material facts and decisions that only they can provide. An empty frontier caused by pending fact investigations, deferred owner choices or circular prerequisites is not completion: report the dependency and continue independent work or ask the question needed to unblock it. Do not traverse hypothetical branches merely to exhaust a decision tree.

Return the updated brief, recorded decisions, unresolved choices/facts and affected design sections to the coordinator's next stage. If issuing an overall review verdict, use the entrypoint's coverage and verdict rules; do not label missing review coverage Ready because an interview ended. Resume already-authorized work on clear answers without a second plan approval. Implementation and publication remain outside this interview's authority.
