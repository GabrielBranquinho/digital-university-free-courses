# Workflow — Digital University — build an ordered track of free official online courses

## Plain-language view

Stop choosing courses and start studying: one ordered track of free official courses, each verified on the official page. The owner answers the adaptation interview, approves external or irreversible items exactly, and receives a record that separates checked fact, inference, proposal and blocker.

## Steps

1. Define the specialization and the real projects it unlocks; if the specialization changes later, the whole track is rebuilt.
2. Search only on the official platforms of the company or university that owns the content.
3. Verify on each course's official page: free access, language, declared duration and certificate nature; what is not confirmed does not appear as fact on the card.
4. Discard what is paid, what has no verifiable link and what does not serve the specialization — even if it is good.
5. Order as a track by dependency and fill each card, with the verification date for link and free access; order is part of the content, not aesthetic preference.
6. Mark simple progress per card: not started, in progress or completed; progress more detailed than that becomes maintenance bigger than the study.
7. Review on the configured cadence (default monthly): re-check live links and free access; a course that turned paid or went offline leaves, and the next step is again the first valid card.

## Inputs and outputs

Inputs: The specialization and the real projects it unlocks, exactly as the owner defines them.; The owner's configuration from the adaptation interview: preferred language, other-language rule, certificate need, where the track lives, review cadence.; The official course pages themselves — the only source for link, free access, language, duration and certificate nature.

Outputs: An ordered track for one specialization, first valid card as the obvious next step.; A verified card per course: name, platform, link, free confirmation with date, language, duration, certificate nature, why it enters, what it unlocks.; Simple progress per card: not started, in progress or completed.; A review record: links and free access re-checked, removals named, next step restored.

## Failure behaviour

- Official page unreachable or free access not confirmable: the candidate does not become a card; record the declared stop for that candidate instead of guessing.
- Course that is "free" but charges for the certificate or full access: free access was not confirmed as configured, so it stays out until the page proves otherwise.
- Link built from memory: forbidden — every link is copied from the verified official page, with the date, or the card does not exist.
- Specialization changes: the whole track is rebuilt; reusing a loose card from another track recreates the disordered collection.

A failure in one source or item does not silently cancel the rest, and a successful neighbouring item does not convert the blocked item into success.
