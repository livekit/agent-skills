# Decision models

## Contents
- Use one where code needs an answer about meaning
- Keep this work with the LLM
- Pick each threshold from your own calls
- Decide what a failed check means
- Test it like a prompt change

A decision model answers questions about the conversation that you define in advance: the
probability that a statement is true, one option from a list, or a position on a scale, which can
fall between two levels. It writes no text. Your code reads the answer and acts on it. The request
runs outside the agent's LLM, so the agent's instructions and tool list stay the same. This
reference covers when and how to use one. Get the SDK names, the supported models, and the
per-turn guardrail API from `reading-livekit-docs`; they change, and the patterns below don't. If
the installed SDK has no per-turn guardrail, call the decision model from a turn hook, or ask the
user before you upgrade the SDK.

## Use one where code needs an answer about meaning

"Never classify intent with code" applies here too. A decision model is how code gets an answer
about meaning without a regex or a keyword list: the model interprets, and your code owns the
threshold and the action.

Good fits share one shape. The question is fixed before the call. The answer is yes or no, one of a
few options, or a position on a scale. Your code acts on the answer the same way every time.

In this reference, a guardrail is a set of checks that ask a decision model about every turn. Its
checks apply to the whole session, so they keep running for every agent after a handoff. With a
realtime model, some checks and some actions aren't available, because the model produces its own
audio and tool calls, and can detect turns itself. Check the docs for what applies before you
choose a pattern.

- **Gate the user's turn.** Before the agent replies, check the turn against a rule: abuse, a topic
  the agent must not discuss, a request for professional advice. Stop the reply, speak a fixed
  message, or steer the LLM with extra instructions for that turn only. The turn ends after a fixed
  message, so it states a fact and promises no action, such as a transfer or a lookup. To act, run
  the tool from the answer, as in the routing pattern below. The check can run while the user
  speaks, so it usually adds little delay, but the reply waits for it up to the check's time limit.
  A check that runs out of time fails.
- **Check the agent's reply before it's spoken.** Check each sentence that the LLM generates against
  a rule, such as a promise the business can't keep. The check sees the reply so far, so write the
  prompt about its last sentence. A sentence that breaks the rule stops the reply there, and its
  replacement message follows the same rule. The first sentence waits for its check, so this adds
  delay before the agent starts to speak. The check stops speech, not effects. Text that your code
  speaks directly isn't checked. A tool that the LLM called in the same reply can still run, and
  its result can start another reply. So keep the real enforcement in code, too: a refund tool
  checks that the refund is allowed, whatever the agent said.
- **Route without an LLM step.** When the caller asks for a person or a specialist, run the handoff
  or the transfer tool directly from the answer. Your code can pass the arguments it owns, such as
  a configured transfer number. The tool must exist on whichever agent is active when the check
  runs, so after a handoff either give the next agent the same tool or limit the check to one agent.
  If the agent must speak after the tool runs, have the tool return a short result. Unless you also
  force a tool choice, a tool that returns nothing, or only hands off, gets no reply. When an
  argument comes from the conversation, such as an order number, force the LLM to call that tool
  and let it write the arguments.
- **Confirm before an action you can't undo.** A decision model can interpret the caller's answer,
  but it only replaces that interpretation step. Its answer is the model's reading, the same as a
  tool call, and code still ties it to the message, the review the caller heard, and the current
  version of the action, as `state-and-effects.md` describes. Give the check enough of the
  conversation to know what the caller agreed to. Run the check only while the question is open,
  so a yes to something else doesn't start the action. Ask about yes and no as two decisions, so
  code can tell a refusal from an unclear answer. Run the action only on a clear yes. If the caller
  refuses, don't ask again. If the answer is unclear, keep the question open and let the LLM reply
  as usual. If the caller adds a condition or a correction, update the action and review it again.
- **Score and label.** Urgency, intent, sentiment, or outcome, for analytics or to adapt the
  conversation. When nothing in the reply depends on the answer, evaluate it outside the turn so
  the caller never waits for it. For labels and scores on finished production sessions, use
  `writing-livekit-evals` instead.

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

A request can time out or fail, and a model can return no answer for one decision. In a check on
the user's turn or on the agent's sentences, a missing answer for any decision fails the whole
check. By default, a failed check lets the reply continue, so a safety check needs an explicit
choice. Choose the result for each check:

- **Let the reply continue** for checks that improve the conversation but don't protect anyone. A
  slow or unavailable model then never stops the agent.
- **Block the reply** for safety and compliance checks, where a missed check costs more than a lost
  reply. The caller hears nothing for that turn, so give a blocking check a fallback model that you
  tested.

A check that runs after a message plays can't block anything. When your code calls the decision
model directly instead of through a check, a failed request raises an error, and a failed decision
is missing from the results while the others return. Nothing fills in a default, so handle both
cases.

Put decisions in one check when they run at the same point and share the same failure result, so
the turn makes one request. Keep an optional score out of a check that blocks for safety, because
the score's missing answer would block the reply. Score the agent's messages with a check that
runs after each message plays, so it never delays a reply. Set each check's time limit to fit your
latency budget.

## Test it like a prompt change

A new decision prompt or threshold changes behavior as much as an instruction edit does. Pin each
rule with `testing-livekit-agents`: one turn that must trigger it, and the nearest turn that must
not. A check that fires on everything passes every positive test. Before shipping, add the rule's
cases to your scenarios with `writing-livekit-scenarios`.
