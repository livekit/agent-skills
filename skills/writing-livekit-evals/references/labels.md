# Intents and outcomes

## Contents

- Setting up labels
- Finding new labels
- Changing and deleting labels

A labeled session has two labels:

- The **intent** is what the session was mainly about, such as "Book an appointment."
- The **outcome** is how it ended, such as "Resolved," "Transferred" or "Abandoned." Each outcome
  is rated good, neutral or bad.

Labels aren't scored. They show which kinds of sessions go badly even when every eval passes, and
evals can target them.

An LLM assigns labels by matching each session against the label **descriptions**, so the
description is what defines the label. A session that fits none is labeled Other.

A session with no label (Unlabeled) has one of these causes. Only the last is a problem.

- It ended before the first label in its scope existed. Compare its end time with the labels'
  creation times.
- Its agent isn't in any label's scope.
- It had fewer caller turns than the minimum in the label settings (one by default).
- It has a tag that the label settings exclude.
- Labeling failed.

Labels apply only to sessions that end after a label is created or changed. Past sessions keep
their labels.

A label applies either to the whole project or to the agents you name. A project often runs
several agents that do different jobs, and project-wide labels for one agent would label the
others' sessions Other.

## Setting up labels

Build the set from recent sessions instead of asking the user to invent one.

1. **Agree on scope: which agents the labels apply to.** List the project's agents, recommend a
   scope, and confirm it with the user before sampling.
   - Recommend scoping to the agent when the project's agents do unrelated jobs, such as separate
     demos or products.
   - Recommend applying labels to a group of agents, or the whole project, when the agents serve
     the same callers, such as an intake agent that hands off to a billing agent. Callers' intents
     are shared across them.
2. **Sample recent sessions from the agents in scope.**
   - Spread the sample across days, not just the latest sessions.
   - Read only the conversation turns. Transcripts can carry the system prompt, tool output and
     eval results, which are expensive and don't help with labels. Delegate the reading to a
     subagent where you can.
   - Start with about 20 sessions. Read 20 more only while new groups keep appearing, and ask
     before going past about 60.
   - Skip sessions with no caller turns, and count them separately. They can't show an intent, and
     a large share is worth reporting on its own.
   - Shrink each session to one line about what the caller wanted and how it ended. Keep the line
     with the session id and drop the transcript.

   `first-evals.md` has the full method, including how to find one agent's sessions.
3. **Propose the top intents and outcomes** from the groups.
   - Don't mix the two kinds. "Caller hung up" is an outcome, not an intent.
   - Keep labels distinct. If two intents could fit the same session, merge them or sharpen their
     descriptions.
   - Rate every outcome good, neutral or bad.
   - Stay within the label limit in the Evals docs. Labels that apply to every agent count toward
     each agent's limit. The number of labels barely
     affects accuracy, so don't over-prune.
4. **The user refines the list.** They add, merge or split labels, or dig into sessions that fit
   none.
5. **Describe every label, saying what's in and what's out.** For example, "Reschedule an
   appointment": "The caller wants to move an existing appointment to a new time. Not for new
   bookings or cancellations." The "not for" sentence keeps neighbouring labels apart.
   - **An outcome records what happened, not how well.** If "Order placed" requires a correct
     read-back, an eval that targets it never sees a bad read-back: the label filters those
     sessions out first.
   - **A session gets one outcome,** so say which way mixed sessions go, such as an order placed
     and then cancelled.
6. **Create the labels, with the agreed scope, once the user approves the final list.**

## Finding new labels

Turn patterns in sessions labeled Other into new labels, or into better descriptions for existing
ones.

1. **Check it's worth doing.** Look at the share labeled Other, per agent and per intent and
   outcome pair. If it's small, stop and say so. Otherwise, start with Other sessions that had a
   bad outcome.
2. **Start the window after the last label change in scope.** Each label has a created and changed
   time. Earlier Other sessions may already be covered by a newer label. If the window would be too
   short, flag those sessions instead of proposing a label that exists.
3. **Sample Other sessions.** Label counts don't include session ids. To get the sessions, filter
   the list of evaluated sessions by the Other intent; it includes sessions that were only labeled.
   Without an eval chosen, that list covers a shorter window than eval results do; the tool
   description has both. Leave out
   Unlabeled sessions. Read and stop as in "Setting up labels" step 2.
4. **Shrink each session to one line** in the style of a label description, such as "Caller wanted
   to change the payment card on file." Keep it with the session id and drop the transcript.
5. **Group the lines,** name and count each group, and compare each to existing descriptions.
   - Many groups are an existing label with too narrow a description. Widen the description
     instead of adding a label.
   - Hang-ups and wrong numbers usually belong in an outcome, not a new intent.
6. **Confirm with the user,** showing each group with its count and two or three example sessions.
   The user renames, merges or discards. A group that overlaps an existing label gets merged, or
   both descriptions get sharpened.
7. **Create or update the labels.** Once sessions end after the change, check that the share
   labeled Other went down.

## Changing and deleting labels

Evals refer to a label by its id. Renaming a label or rewriting its description doesn't break them,
though a new description changes which sessions match from then on.

Deleting a label does break them. The delete goes through, and every eval that targets the label
needs new targeting. List those evals before deleting, and offer to fix them in the same change.
