---
name: ngila-ai
license: MIT
description: >
  Ngila integration craft for System One models (sometimes called Decision Models) such as ngila-judge,
  which answer typed questions about text, images, audio, video, and application state with calibrated
  probabilities. Use for joint analysis of video frames, synchronized sound, and text, or when building, reviewing, or debugging code that calls Ngila; when writing
  its questions or state; when replacing an LLM prompt-and-parse step, keyword matching, or a
  brittle heuristic with a typed question; or when brainstorming where programmable common sense
  fits in an app.
---

# Build with Ngila

Ngila's **ngila-judge**, a System One model trained with RLCD, answers typed questions about state your
application supplies. State is the text, images, audio, video, and application data your code sends with a
request. ngila-judge can answer a Choice among options, a Noul (the probability that a statement is true), a
Score on levels you describe, a Box locating a region in an image, or a Span extracting matching text passages. Each answer comes back as
typed data with calibrated probabilities, for your code to use.

The rest of this skill is guidance: patterns that tend to produce reliable integrations. None of it
is absolute. Models change, applications differ, and edge cases exist. When a situation calls for
something else, test the alternative and use your judgment.

## Judgments from ngila-judge, decisions in code

Integrations tend to work best when ngila-judge makes the judgments and code decides what to do with
them. Think of each decision as a **truth table**. ngila-judge supplies the inputs, such as "Does the
customer sound frustrated?" or "Which product is the message about?". Code holds the logic that
maps those inputs to an action.

A question that asks ngila-judge to make the decision, such as "Should this ticket be escalated?" or "What
should the agent do next?", usually means the question is at the wrong layer. Instead, break the
decision into the judgments it depends on, and write the decision itself in code, where it's
visible and testable. Writing out the table often shows gaps in the business logic too. A
combination of judgments with no defined outcome is a design question about the system, and it is
best settled in code.

## Install a server-side SDK

Use [Ngila SDKs](https://github.com/ngila-ai/sdk) version 0.1.0 or newer. Set `NGILA_API_KEY` in the server environment.

- Python 3.9+ — run `python -m pip install -U ngila` and use `from ngila import NgilaClient, image, audio, video`. A local `ngila.py` takes precedence over the installed package.
- Node.js 22.13+ — run `npm install ngila` and use `import { NgilaClient, noul, image, audio, video } from "ngila"`. TypeScript declarations are included.

If the project uses the standalone download, keep its local import path and check its version before adopting new features.

## Live docs

The live docs are the source of truth for request syntax, SDKs, question types, limits, and current
model behavior. Read the relevant pages as part of the task.

- Discover pages in the [documentation index](https://ngila.ai/llms.txt). Follow its article URLs directly.
- Check the [decision endpoint](https://ngila.ai/docs/api/system-one), [error responses](https://ngila.ai/docs/api/errors), and the [Python](https://ngila.ai/docs/sdk/python) or [JavaScript](https://ngila.ai/docs/sdk/javascript) client guide for the interface your project uses.
- Use the [primitive guide](https://ngila.ai/docs/primitives), [structured criteria](https://ngila.ai/docs/primitives/advanced) and [image inputs](https://ngila.ai/docs/images) to construct questions.
- Check [models and pricing](https://ngila.ai/docs/models) and [model limitations](https://ngila.ai/docs/model-jaggedness) for current operational details.
- Browse the [architecture guide](https://ngila.ai/docs/concepts/how-to-build-with-system-one), [patterns](https://ngila.ai/docs/patterns) and [cookbooks](https://ngila.ai/docs/cookbooks) when composing several decisions.

## Send a decision request

Read the key from the server environment. This example asks for two independent judgments about the same evidence.

```sh
curl --fail-with-body https://api.ngila.ai/v1/systemone \
  -H "Authorization: Bearer $NGILA_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"ngila-judge","state":{"message":"I paid twice for the same order."},"questions":{"queue":{"type":"choice","instructions":"Which team handles the message?","criteria":{"billing":"Charges or invoices","shipping":"Delivery or tracking"}},"duplicate":{"type":"noul","instructions":"Does the customer report being charged twice?"}}}'
```

Use `answers.queue.choice` for the selected label, `answers.queue.probabilities` for the distribution, and `answers.duplicate.noul` for the probability of a duplicate charge. Check `usage.input_tokens` for metering. Keep the key out of browser code and logs.

## Audio, video, and text

Put each recording or clip in `assets`. Use its exact key as a standalone value in `state`.
Audio and video references in `instructions` or `criteria` return HTTP 400. The Python
examples use the [Ngila client](https://ngila.ai/docs/sdk/python) with `NGILA_API_KEY` set.

### Listen to a recording

```python
from ngila import NgilaClient, audio

reply = NgilaClient().system_one(
    state={"call": "<call>"},
    assets={"<call>": audio("call.mp3")},
    questions={"callback": {"type": "noul", "instructions": "Does the caller ask for a callback?"}},
)
print(reply["answers"]["callback"]["noul"])
```

### Check the picture, synchronized sound, and a written order

Use a silent clip for visual evidence alone. Keep the original soundtrack when timing
matters. One video asset carries both streams. In this example, `visible` checks the
picture, `timed` connects speech to an action, and `matches` also needs the written order.

```python
from ngila import NgilaClient, video

reply = NgilaClient().system_one(
    state={"clip": "<clip>", "order": "One blue mug"},
    assets={"<clip>": video("packing.mp4")},
    questions={
        "visible": {"type": "noul", "instructions": "Is a mug placed in the box?"},
        "timed": {"type": "noul", "instructions": "Does the packer say the color while holding up the mug?"},
        "matches": {"type": "noul", "instructions": "Do the mug shown and the color spoken aloud both match the written order?"},
    },
)
print(reply["answers"]["matches"]["noul"])
```

Use **Noul**, **Choice**, or **Score** for media judgments. **Span** searches only text
supplied in state, such as a transcript. It cannot transcribe speech. **Box** returns
HTTP 400 with audio or video. For localization, send a still image in a separate request.

For raw JSON, each entry in `assets` needs `type` (`audio` or `video`), `format` (such as
`mp3` or `mp4`), and `data_base64`. The client handles multipart uploads. Each file must
be 0.5–120 seconds and at most 16 MiB. The full request must fit in 32 MiB, including
encoding overhead. Trim long recordings around the event of interest.

- [Audio](https://ngila.ai/docs/audio) accepts PCM WAV, FLAC, or MP3 at 8–48 kHz.
- [Video](https://ngila.ai/docs/video) accepts MP4, MOV, WebM, or MKV. Check codec support,
  use at most four clips per request, and keep each side within 128–1280 pixels,
  the frame within 921,600 pixels, and the frame rate at or below 30 fps.

## Workflow

1. **Start from the decision logic.** Begin with what the application will show, select, change,
   or hand off. Sketch the truth table or rules that decide it, and list the inputs they need.
   Inputs that need an understanding of language, images, sound, or video make good questions. Arithmetic, dates,
   exact lookups, and policy usually belong in code. Aim for every question to feed the table, and
   give every combination of answers an outcome, including the case where a Noul lands between your
   thresholds. If code alone can already make the decision reliably, tell the user.
2. **Keep all question wording in one place.** Questions, options, criteria, and thresholds are the
   parts of an integration people audit and edit most. Keeping them together in one module makes
   that easier. [Design the state](#design-the-state) and
   [Write the questions](#write-the-questions) describe what tends to work.
3. **Probe the live API**: send test requests as described in
   [Test with the live API](#test-with-the-live-api). Use representative cases, hard cases, and
   negative cases. Keep going until the application behaves as intended.
4. **Integrate.** A few habits help here. Expose or log the exact request payload. When a call to
   the API fails, surface it as an error, not as an answer; for example, don't treat a failed call
   as a "no". Keep API keys on the server.

If the user's request is open-ended, offer the few directions from [Cookbooks](#cookbooks) that
best serve their goal, and recommend one. If the request is concrete, build it.

## Design the state

A useful check for any question is the **human test**: could a smart person, shown only this state
and this question, answer quickly by intuition? When a question fails the test, the fix is usually
in the state, not in the wording.

- **Give what a person would look at.** That means who sent each message, the full thread rather
  than a truncated last line, names rather than raw IDs or @-mention markup, and the item the
  question is about rather than the whole catalogue. State facts your code already knows, such as
  "all messages in `replies` were sent after the refund was issued", rather than leaving the model
  to work them out again.
- **Supply facts the model may lack**, such as what an internal product name or codename refers
  to.
- **Ensure every field in the state is relevant.** Irrelevant detail clutters the context and
  reduces accuracy. A field added for one question can sway the answer to another, and the model
  can read an empty list as a signal.
- **Be mindful when truncating.** Truncate long strings only when you need to, and check that the
  cut doesn't remove context the questions need.
- **Structure with named fields.** JSON objects with descriptive keys work better than a string of
  serialized JSON. They also let a question refer to each part by its path. Stable names such as
  `candidates.refund_policy` are easier to refer to than array positions.
- **Consider leaving out what no person could judge**, such as an unreadable crop or a distinction
  experts dispute. The model's answer there tends to be noise, and code will treat that noise as
  signal.

## Write the questions

Break complex judgments or decisions into their parts, and combine the answers in code with
weighted sums, boolean logic, thresholds, or other heuristics to reach the final decision. For
example, rather than asking "Is this fraud?" or "Is this spam?", ask the set of atomic questions
about what might make something fraud or spam. Each question tends to work best when it asks for
**one judgment** that a person could make at a glance.

- **Ask the concrete, observable thing.** Aim for something a person could point to: "Is a SQL
  query built by string concatenation here?" rather than "Are there SQL injection risks?".
- **One judgment per question; beware the "or".** Two conditions joined by "or" or "and" usually
  work better as two questions. Likewise, a list of rules usually works better as one question per
  rule.
- **Anchor intent to the goal.** When the judgment is about what someone wants, it helps to name
  their goal: "Which of these files does the user want copied?" rather than "Which of these names
  the main input?".
- **Name the subject directly.** "Where is the coffee mug in `photo`?" reads better than "Where is
  `target` in `photo`?" with the target defined somewhere else. Text or an image that only one question
  needs usually fits best in that question's instructions (the question text)
  or its criteria (the descriptions of its options, its levels, or what yes and no mean). Context
  that many questions share can go in the state once, and each question can refer to it by its
  exact path in backticks. When you ask the same question about many items, it usually works better
  to put each item into its own question than to give an ID the model has to look up in a shared
  list.
- **Each question is answered on its own.** Questions in a request can't see each other or each
  other's answers. Any context a question relies on belongs in the state or in that question.
- **Write plainly.** A question isn't an LLM prompt. Preambles, "consider X, Y, and Z" lists, and
  output-format instructions add noise. Descriptions of the options belong in the criteria, not in
  the question. Phrase the question so that a true answer means yes. Watch for double negatives,
  and for presuppositions such as "the next step".
- **Name the case that causes confusion.** If answers keep mixing up two outcomes, say in the
  criteria what separates them, using the specific case. For example, for "Is this a refund
  request?", note that a question about the refund policy is not a request. A vague exclusion such
  as "not other kinds of message" helps less, and can draw attention to the wrong answer.

### Criteria

- **Ask about the null case separately.** A Box always returns a location and a Choice always picks
  an option, even when nothing fits. Pair either one with a Noul in the same request that asks
  whether anything fits ("Is there a coffee mug in `photo`?", "Does `message` name any of our
  products?"), so code can tell when nothing does. Evaluate the presence question on examples where the target is absent.
- **Give options meaningful labels.** Names that describe the content
  (`refund_request`, `shipping_delay`) help the model. Positional names (`A`, `left`, `option_1`)
  give it nothing meaningful to go on and can bias the answer.
- **Keep options distinct and concrete.** Wording that options share with each other, or with the
  input, can pull probability toward those options. An option that covers several meanings is
  often worth splitting, because its probability can't tell code which meaning applied. Direction
  and magnitude usually work better as separate questions, so that the answer to one doesn't get
  mixed into the other.
- **Describe each Score level as a situation.** Each level should make sense when read on its own:
  "The customer mentions a minor inconvenience" rather than "More upset than the previous level".
- **Describe a Noul's `false` criterion as a concrete situation**, such as "the package arrived on
  time", rather than as "not late".
- **Use a Noul per statement when more than one can be true.** A Choice picks one option, so a
  message that is both a refund request and a complaint forces it to split probability between the
  two. Separate Nouls let each one be true on its own.

### Extract source text with Span

Use Span when the caller needs the actual text and its location, including repeated matches across several fields. Ask one question per kind of passage. Specify whether punctuation, titles or units belong inside the match. For example:

```json
{
  "model": "ngila-judge",
  "state": {"minutes": ["📋 The meeting was chaired by Alice Johnson.", "The report was prepared by Robert Miller."]},
  "questions": {
    "names": {"type": "span", "instructions": "Find all personal names in the meeting notes. Return the full name of each person."}
  }
}
```

A Span question accepts only `type` and `instructions`. The model searches string values in state. Read `answers.names.spans` for zero or more matches. Each match contains a JSON Pointer `path`, inclusive `start`, exclusive `end`, verbatim `text`, and a per-match `confidence`. An empty pointer selects a root string. Decode `~1` and `~0` in pointer tokens when resolving nested fields.

Offsets count Unicode code points. For the first meeting note, Python's `source[29:42]` and JavaScript's `Array.from(source).slice(29, 42).join("")` both yield `Alice Johnson`. Group matches by path when highlighting. When editing the source, process later offsets first. The outer confidence estimates whether any matching text exists; use each match's confidence to review individual extractions. Test empty results, near misses and boundary accuracy. See the [Span reference](https://ngila.ai/docs/primitives/span).

## Compose requests

**Bundle questions that share state.** A handy heuristic: if two calls would send the same state
with different questions, they can likely be one call. Bundling carries the shared evidence once in the request. Track actual input usage in the response. See
[parallel questions](https://ngila.ai/docs/cookbooks/parallel_questions).

**Ask speculatively**, meaning ask a question before you know whether you'll need its answer. A
question that only matters in some cases can go in the same request as the question that
identifies the case. Ask "Is `order` a return request?" and "Which item in `order.items` is being
returned?" together, and have code read the second answer only when the first is yes. The second
question doesn't need an "if" clause, because code handles the condition. See
[speculative fan-out](https://ngila.ai/docs/patterns/fan-out).

A second request is usually worth it when:

- code needs an answer to build the next state, fetch evidence, or choose the next options;
- a state field needed for one question measurably misleads another;
- different sets of questions need to be cached or versioned separately.

## Read the answers

### Confidence is rarely the gate

Naive implementations often use an answer's `confidence` as the check that decides whether code
acts. Confidence measures how concentrated an answer's probability distribution is, which is not
the same as how likely the answer is to be correct. Think about what the probabilities should look
like in your use case; another calculation over them may suit it better.

### Probabilities and thresholds

- **A probability is the likelihood that an answer is correct.** ngila-judge isn't a calculator for
  probability problems. Ask it for judgments, and do any math on odds or probabilities in code. A
  Noul near 0.5 usually means the state doesn't settle the question.
- **The top answer is a good default**: the Choice's top option, or the Score's position.
- **0.7 and 0.3 make good starting thresholds for a Noul**: above 0.7 reads as yes, below 0.3 as no,
  and the band between means the question isn't settled, which can get its own row in the truth
  table. Adjust them when the application calls for it, and be wary of over-fitting them to a
  handful of test cases.
- **Look at Score distributions.** The Score's position can get pulled toward the middle and hide
  two-peaked answers, so look at the level probabilities before deciding which value your code
  reads.

## Test with the live API

Sending test requests to the live API is a great way to test questions against your data. Use the project’s authorized test data and budget. A live call sends the supplied state and questions to Ngila and uses the workspace balance associated with `NGILA_API_KEY`. If the authorized data or spend is unclear, resolve that before sending it.

- Start with a few representative cases, plus hard ones and some whose answer is "no" or "nothing
  fits".
- Compare wordings by sending each variant as a separate question in one request, over the same
  state.
- Read individual answers, not only aggregates.
- Keep the exact request payload for each case so any result can be rerun.
- Check each change against cases you didn't use while tuning.

Make sure any agent that sends test requests has network access to the API endpoint.

### When an answer looks wrong

Check these, in this order:

1. the payload as actually sent;
2. the state, against the human test;
3. the options and candidates: is the right answer among them?
4. the scope of the questions: can each one be broken down into smaller judgments?
5. the wording.

If a clear question with complete state still gets an answer you're confident is wrong, check the
jaggedness page for the model you're using. It lists known weak spots and how to work around them.
Keep a reproducible example with non-sensitive input when reporting unexpected behavior. In the meantime, work out an alternative approach with the user that avoids the weak
spot.

### Yellow flags

Typically, a good change is one that makes the definition clearer or improves the state. Check each
change on cases you didn't tune on. Wording written to produce a particular value is **prompt
gymnastics**, and it tends to break on new inputs and on the next model version. Some yellow flags:

- criteria that name specific test items, or that gain a clause for each failing case;
- caveats that explain away a model quirk;
- thresholds fitted to particular cases;
- tests that assert an exact probability;
- code that quietly overrides answers.

The structural fix is usually better state, a separate question, or code.

## Cookbooks

Each of these starting points combines questions to serve one goal. Ideas outside this list are
welcome.

- **Route and fill arguments.** One request identifies what the user is asking for and which
  values go in each argument. Code then calls the handler. See
  [function calling](https://ngila.ai/docs/cookbooks/function_calling) and
  [probability routing](https://ngila.ai/docs/patterns/probability-routing).
- **Select instead of generate.** Code finds candidate values or spans of text, the model picks
  the intended one, and code copies or normalizes it. See
  [value extraction](https://ngila.ai/docs/cookbooks/pre_parsed_value_extraction_cookbook),
  [date extraction](https://ngila.ai/docs/cookbooks/date_extraction), and
  [structure recovery](https://ngila.ai/docs/cookbooks/autoformat).
- **Find and judge evidence.** Retrieve candidates and ask how relevant each one is. See
  [line-by-line search](https://ngila.ai/docs/cookbooks/semantic_find),
  [re-ranking](https://ngila.ai/docs/cookbooks/rerank_ngila), and
  [classifying RAG passages](https://ngila.ai/docs/cookbooks/classifying_rag_passages).
- **Turn answers into data.** Score each dimension once, then let code or users change the weights
  and views. If you have labeled outcomes, the answers can become features for a model. See
  [composite scoring](https://ngila.ai/docs/patterns/composite-scoring) and
  [feature discovery](https://ngila.ai/docs/cookbooks/autoresearch_feature_discovery).
- **Verify and escalate.** Check claims or fields against their evidence, and send the cases that
  fail to a person or a reasoning model. See
  [citation checks](https://ngila.ai/docs/cookbooks/citation_check) and
  [extraction cascades](https://ngila.ai/docs/cookbooks/sde_cascade).

The Ngila team is constantly adding cookbooks of well-tested patterns to the live documentation.
It's a good idea to check the [cookbooks index](https://ngila.ai/docs/cookbooks) for one
that fits the problem you're solving.
