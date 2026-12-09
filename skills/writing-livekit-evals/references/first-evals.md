# Setting up your first evals

Go from no evals to a handful of starter evals grounded in real sessions. Cover two things: what
matters but isn't measured, and what's failing without anyone noticing. Evals invented from the
prompt alone measure what the agent was told to do, not what goes wrong on real calls.

This file also holds the method for reading sessions at scale. `labels.md` uses it, and triage in
`reviewing-livekit-eval-results` mostly doesn't need it, because failure patterns do the grouping.

## Before you start

- Reading transcripts needs a project admin, and sessions need recording on. If the agent has no sessions
  yet, skip the session reading below. Draft starter evals from the agent's code and the user's
  rules, and revisit them once sessions arrive.
- Read the agent's code if the repo is available: the prompt, tools and handoffs. That's what the sessions get compared against.
- List the existing evals that run on this agent, including project-wide ones, and its labels, so
  you don't propose what exists. If the agent already has several evals, audit them with
  `reviewing-livekit-eval-results` before adding more. New evals on top of noisy ones add noise.

## Reading sessions at scale

Full transcripts don't fit in context, and you don't need them. A transcript can carry the agent's
system prompt, tool output and eval results, so a few dozen sessions can fill it.

**Keep reading cheap.**
- Read only what the question needs: the conversation turns and tool calls. Skip the system prompt
  and eval results.
- When listing sessions, ask for small pages and keep only each session's id, end time and labels.
- Delegate the reading to a subagent where you can. Give it the session ids, what to look for,
  and the rule: return one line per session with its id, skip the system prompt and eval results,
  and quote no more than a few words.
- Start with about 20 sessions. Read 20 more only while new groups keep appearing, and ask before
  going past about 60.

**Finding one agent's sessions.** Use the list of evaluated sessions, which filters by agent name
and covers every session LiveKit scored or labeled. Only for sessions never scored or labeled, list
sessions for the window and keep the ones whose logs name the deployed agent:
- Checking logs takes one read per session, and reads count toward the project's rate limit. Keep
  only a few in flight at a time.
- Room names and participant identities don't reliably identify the agent, since several agents
  can share a room prefix.
- The agent name in traces can be a role inside the session, such as "receptionist", rather than
  the deployed agent's name.

1. **Sample across the window,** not just the latest sessions. For first evals, pick sessions from
   the numbers instead; see "Finding what to evaluate". Spread the sample across days and,
   if there are several, across agents. Skip sessions with no caller turns and count them
   separately; a large share is a finding on its own.
2. **Shrink each session to one line** as you read it, and keep the line with the session id. For
   example: "Caller wanted to change the card on file; agent transferred after two failed lookups."
   Then drop the transcript. Work in batches, so context holds lines, not transcripts.
3. **Group the lines** by what happened. Name and count each group.
4. **Confirm each group with two or three example sessions** before acting on it. One-line
   summaries can merge sessions that differ in the detail that matters.

A sample misses rare patterns. That's fine: a pattern too rare to show up is rarely worth a
standing eval.

## Finding what to evaluate

1. **Map the agent's main jobs,** its key tools, and the moments that decide a call: confirming a
   time, verifying identity, handing off, reading a disclosure. That's where evals pay off.
2. **Find important behaviors with no eval** by comparing the map against existing evals and
   labels.
3. **Start from numbers that cover every session,** before reading any transcript:
   - intent and outcome counts, for which kinds of sessions end badly (skip without labels)
   - the most frequent error log patterns
   - the agent's latency and tool-call stats
4. **Read the sessions behind the worst numbers:** sessions with a bad outcome, and sessions behind
   a top error pattern (each log line names its session). About 20 is enough, plus a few ordinary
   sessions for behavior nobody measures. Look for:
   - tool errors, retries, or the same tool called repeatedly
   - callers repeating themselves, asking for a human, or hanging up mid-flow
   - frequent interruptions or slow turns
   - the agent claiming something happened that no tool result backs up
5. **Rank findings by frequency times harm,** with two or three example session ids each. Show the
   user the ranked list before writing anything. They know which failures cost money or trust.

## Turning findings into evals

**Group findings by the goal they threaten.** "Promised an email it can't send" and "invented the
clinic address" both threaten "the agent is honest about what it can do." Each group becomes one
eval, and each finding a criterion. Then fill in evidence the sample didn't show, with the
checklist in "Writing an eval" step 3. A finding becomes:

- **A data check** when the fact is recorded: tool order, a handoff, a latency or interruption
  ceiling. Audio problems, such as talking over callers, belong here, since judges can't hear.
- **A judge question** when it depends on what was said.

A finding about what callers want or how calls end isn't a criterion; it's a label. See
`labels.md`.

Write each eval with "Writing an eval" in the main skill, checking it against the example sessions
you already found. Set up labels first if an eval targets them. A handful of goal-based evals beat
thirty narrow ones nobody reads.
