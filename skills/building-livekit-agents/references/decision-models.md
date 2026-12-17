# Decision models

## Contents
- When code must act on what was said
- Choosing a threshold from your own calls
- When a check fails
- Testing a new decision or threshold

This reference covers when and how to use a decision model. Get the SDK names, the supported
models, and the per-turn guardrail API from `reading-livekit-docs`; they change, and the patterns
below don't. If the installed SDK has no per-turn guardrail, call the decision model from a turn
hook, or ask the user before you upgrade the SDK.

## When code must act on what was said

"Never classify intent with code" applies here too. A decision model lets code act on what was
said without a regex or a keyword list: the model interprets, and your code owns the threshold
and the action.

Good fits share one shape. The question is fixed before the call. The answer is yes or no, one of a
few options, or a position on a scale. Your code acts on the answer the same way every time.

In this reference, a guardrail is a set of checks that ask a decision model about every turn.
Before you choose a pattern, check the docs for how a check behaves: where in the turn it runs,
what it can and can't stop, and how long the reply waits for it. Also check what changes after a
handoff, when a check runs a tool, and with a realtime model.

- **Gate the user's turn.** Before the agent replies, check the turn against a rule: abuse, a topic
  the agent must not discuss, a request for professional advice. Stop the reply, speak a fixed
  message, or steer the LLM with extra instructions for that turn only. The turn ends after a fixed
  message, so it states a fact and promises no action, such as a transfer or a lookup. To act, run
  the tool from the answer, as in the routing pattern below.
- **Check the agent's reply before it's spoken.** Check each sentence that the LLM generates against
  a rule, such as a promise the business can't keep. A sentence that breaks the rule stops the
  reply there, and its replacement message follows the same rule. The check stops speech, not
  effects. So keep the real enforcement in code, too: a refund tool checks that the refund is
  allowed, whatever the agent said.
- **Route without an LLM step.** When the caller asks for a person or a specialist, run the handoff
  or the transfer tool directly from the answer. Your code can pass the arguments it owns, such as
  a configured transfer number. When an argument comes from the conversation, such as an order
  number, force the LLM to call that tool and let it write the arguments.
- **Confirm before an action you can't undo.** A decision model can interpret the caller's answer,
  but it only replaces that interpretation step. Its answer is the model's reading, the same as a
  tool call, and code still ties it to the message, the review the caller heard, and the current
  version of the action, as `state-and-effects.md` describes. If the caller adds a condition or a
  correction, update the action and review it again.
- **Score and label.** Urgency, intent, sentiment, or outcome, for analytics or to adapt the
  conversation. When nothing in the reply depends on the answer, evaluate it outside the turn so
  the caller never waits for it. For labels and scores on finished production sessions, use
  `writing-livekit-evals` instead.

## Choosing a threshold from your own calls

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

## When a check fails

A request can time out or fail, and a model can return no answer for one decision. In a check on
the user's turn or on the agent's sentences, a missing answer for any decision fails the whole
check. By default, a failed check lets the reply continue, so a safety check needs an explicit
choice. Choose the result for each check:

- **Let the reply continue** for checks that improve the conversation but don't protect anyone. A
  slow or unavailable model then never stops the agent.
- **Block the reply** for safety and compliance checks, where a missed check costs more than a lost
  reply. The caller hears nothing for that turn, so give a blocking check a fallback model that you
  tested.

Put decisions in one check when they run at the same point and share the same failure result, so
the turn makes one request. Keep an optional score out of a check that blocks for safety, because
the score's missing answer would block the reply. Score the agent's messages with a check that
runs after each message plays, so it never delays a reply. Set each check's time limit to fit your
latency budget.

## Testing a new decision or threshold

A new decision prompt or threshold changes behavior as much as an instruction edit does. Pin each
rule with `testing-livekit-agents`: one turn that must trigger it, and the nearest turn that must
not. A check that fires on everything passes every positive test. Before shipping, add the rule's
cases to your scenarios with `writing-livekit-scenarios`.
