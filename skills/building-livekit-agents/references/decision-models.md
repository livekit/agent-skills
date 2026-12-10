# Decision models

## Contents
- Use one where code needs an answer about meaning
- Keep this work with the LLM
- Pick each threshold from your own calls
- Decide what a failed check means
- Test it like a prompt change

A decision model answers questions about the conversation that you define in advance: the
probability that a statement is true, one option from a list, or a level on a scale. It writes no
text. Your code reads the answer and acts on it. The request runs outside the agent's LLM, so the
agent's instructions and tool list stay the same. This reference covers when and how to use one.
Get the SDK names, the supported models, and the per-turn guardrail API from
`reading-livekit-docs`; they change, and the patterns below don't.

## Use one where code needs an answer about meaning

"Never classify intent with code" still holds. A decision model is how code gets an answer about
meaning without a regex or a keyword list: the model interprets, and your code owns the threshold
and the action.

Good fits share one shape. The question is fixed before the call. The answer is yes or no, one of a
few options, or a level. Your code acts on the answer the same way every time.

The checks that run on each turn apply to the whole session, so they keep running for every agent
after a handoff. With a realtime model, some checks and some actions aren't available, because the
model produces its own audio. Check the docs for what applies before you choose a pattern.

- **Gate the user's turn.** Before the agent replies, check the turn against a rule: abuse, a topic
  the agent must not discuss, a request for professional advice. Stop the reply, speak a fixed
  message, or steer the LLM with extra instructions for that turn only. The turn ends after a fixed
  message, so it states a fact and promises no action, such as a transfer or a lookup. To act, run
  the tool from the answer, as in the routing pattern below. The check can run while the user
  speaks, so it usually adds little delay, but the reply waits for it. Give it a timeout.
- **Check the agent's reply before it's spoken.** Check each sentence that the LLM generates against
  a rule, such as a promise the business can't keep. A failed sentence stops the reply there, and
  its replacement message follows the same rule. The first sentence waits for its check, so this
  adds delay before the agent starts to speak. The check stops speech, not effects. Text that your
  code speaks directly isn't checked, and a tool that the LLM called before the blocked sentence
  still runs. So keep the real enforcement in code, too: a refund tool checks that the refund is
  allowed, whatever the agent said.
- **Route without an LLM step.** When the caller asks for a person or a specialist, run the handoff
  or the transfer tool directly from the answer. Your code can pass the arguments it owns, such as
  a configured transfer number. The tool must exist on whichever agent is active when the check
  runs, so after a handoff either give the next agent the same tool or limit the check to one agent.
  If the agent must speak after the tool runs, have the tool return a short result: a tool that
  returns nothing, or only hands off, gets no reply. When an argument comes from the conversation,
  such as an order number, force the LLM to call that tool and let it write the arguments.
- **Confirm before an action you can't undo.** A decision model can interpret the caller's answer,
  but it only replaces that interpretation step. Its answer is the model's reading, the same as a
  tool call, and code still ties it to the message, the review the caller heard, and the current
  version of the action, as `state-and-effects.md` describes. Give the check enough of the
  conversation to know what the caller agreed to. Run the action only on a clear yes. If the answer
  is unclear, ask again. If the caller refuses, don't ask again. If the caller adds a condition or a
  correction, update the action and review it again.
- **Score and label.** Urgency, intent, sentiment, or outcome, for analytics or to adapt the
  conversation. When nothing in the reply depends on the answer, evaluate it outside the turn so
  the caller never waits for it.

## Keep this work with the LLM

A decision model can't write text, and each request adds cost and latency to the turn. Leave these
to the LLM:

- **Tool arguments.** Dates, order numbers, and other values from the conversation. If the tool must
  run, force the tool choice and let the LLM fill in the arguments.
- **Replies to tool results.** Anything that depends on what a tool returned.
- **Open-ended reasoning.** Questions without a fixed set of answers, such as how to fix the
  caller's problem.
- **Questions the LLM already gets right.** If the LLM handles a case correctly in its reply, a
  separate decision request only adds a round trip.

## Pick each threshold from your own calls

A probability or a score is a number, not a verdict, and the model applies no threshold. The
cut-off is yours. A guessed one is the usual reason a guardrail never fires, or fires on everyone.
A choice returns an option name instead: branch on the name, and don't put a threshold on the
choice, because some providers don't return its probabilities.

1. Collect real or realistic transcripts for the rule, with both sides: turns that must trigger it
   and nearby turns that must not. The near misses matter most, such as "cancel my order" next to
   "can I cancel and rebook for Tuesday?".
2. Label each transcript by hand. Then run the decision on all of them and record the scores.
3. Pick the cut-off from the scores. For a safety or compliance rule, catch every true case and
   accept some false alarms. For a rule that changes the conversation, such as a handoff, accept
   fewer false alarms, because an unwanted handoff ruins a call that was going well.
4. Keep the set. Run it again when you change the prompt, the model, or the threshold. Scores from
   different models aren't calibrated to each other, so also run it against every model that can
   answer the check, including fallback models. Otherwise, limit the fallback to models you tested.

Write each decision prompt as one plain statement or question about the conversation, with one
rule per decision. A prompt that combines two rules returns a score that no single threshold fits.

## Decide what a failed check means

A request can time out or fail, and a model can return no answer for one decision. A missing answer
for any decision fails the whole check. By default, a failed check lets the reply continue, so a
safety check needs an explicit choice. Choose the result for each check:

- **Let the reply continue** for checks that improve the conversation but don't protect anyone. A
  slow or unavailable model then never stops the agent.
- **Block the reply** for safety and compliance checks, where a missed check costs more than a lost
  reply.

Put decisions in one check when they run at the same point and share the same failure result, so
the turn makes one request. Keep an optional score out of a check that blocks for safety, because
the score's missing answer would block the reply. Score the agent's messages with a check that
runs after each message plays, so it never delays a reply. Give each check a timeout that fits your
latency budget.

## Test it like a prompt change

A new decision prompt or threshold changes behavior as much as an instruction edit does. Pin each
rule with `testing-livekit-agents`: one turn that must trigger it, and the nearest turn that must
not. A check that fires on everything passes every positive test. Before shipping, add the rule's
cases to your scenarios with `writing-livekit-scenarios`.
