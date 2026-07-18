# Fable build prompt: prove the Wayfinder Training Overlay

## Your assignment

Build an isolated, working proof of the Wayfinder Training Overlay in this
repository. Do not build the rest of Wayfinder. Do not reproduce its CRM,
manager console, billing, authentication, assignment system, scenario authoring,
or production telephony. This repository exists to settle one question with a
real human and a real browser microphone:

> Can a trainee speak naturally with an AI Medicare customer while the script
> follows the trainee's actual words, the AI waits for the trainee to finish,
> required disclosures remain in order, and audio never turns into an echoing,
> self-talking, prematurely interrupted loop?

The answer must come from a deployed or locally connected real-provider run in
Chrome. A UI screenshot, canned transcript, fake audio tone, DOM test, or mocked
provider is useful engineering evidence but is not proof that the product works.

## Product in one paragraph

Wayfinder is an AI-assisted Medicare conversation cockpit. In Training, a human
trainee is always the agent and the AI is always the synthetic customer. The
trainee sees a compact call overlay with the current script turn, two upcoming
turns, a restrained Copilot lane, transcript/call context when selected, call
state, mute, Segue, and hang up. The trainee reads or speaks naturally. The
microphone opens once. Speech recognition follows the real agent. Script
navigation moves only when ordered transcript evidence matches governed script
words. The customer waits until the agent has actually yielded the floor, then
replies once in a consistent voice. The microphone must not treat customer
playback as agent speech. Required disclosures can never be skipped by AI. The
entire experience should feel like a normal conversation supported by a quiet
teleprompter, not a walkie-talkie or a bot demo.

## Primary journey and acceptance check

Primary action: the trainee reads and speaks naturally. Do not add controls to
make the trainee manage the audio state machine.

Supporting choices:

1. Switch among Script, Copilot, Transcript, and Call Info, with no more than two
   lanes visible. Default desktop composition is Copilot + Script.
2. Press Segue when the customer takes the call off script.
3. Mute or hang up using ordinary call controls.

Critical state that stays visible: active/silent/listening/caller-speaking call
state, current full script turn, Training/scenario identity, elapsed time, mute,
and recoverable blocking failures.

Observable acceptance check: in Chrome with a real microphone and real provider
adapters, complete at least three agent/customer exchanges. One exchange must be
a long, multi-sentence required disclosure with natural one-to-three-second
pauses and the closing question, “Do I have your permission to continue?” The
customer must not interrupt a mid-sentence pause, must answer once within roughly
two to three seconds after the completed question, and must never say the agent
“cut out” after a complete handoff. The script must remain on the correct words.
No customer playback may appear as agent transcript. Hang up must release the
microphone. Starting a second session must receive no late audio, transcript,
timer, callback, or playback from the first.

## Simplicity contract

Evaluate every visible element in this order:

`Remove -> automate -> infer -> show contextually -> disclose progressively -> redesign`

Do not add push-to-talk, Start/Stop speaking, a timing slider, a manual “send my
turn” button, an endpoint debug control, a Training/Live script toggle, a prompt
editor, a text chat composer, or duplicate Training toolbar. Do not begin with
visual polish. The difficult work is the conversation state machine.

The overlay should be dense, calm, and readable rather than decorative. Use:

- Midnight `#0A1D2F`, Deep Ocean `#10465A`, Coastal Teal `#0E7C78`
- Moonlight `#A9C7D8`, Starlight `#C7E7E1`, Attention Coral `#FF7A59`
- Sora for headings and Inter for UI/body text
- 8 px panel radius; solid/high-opacity action and compliance surfaces
- simple line icons; no purple gradients, glowing orbs, glass over dense text,
  nested card grids, or marketing-page hero styling

Desktop should show the resizable two-lane cockpit. Mobile at 390 x 844 may show
one lane at a time with the same call/session state. Switching lanes must never
reset audio, ScriptNav, transcript, elapsed time, or the persona conversation.

## Synthetic scenario

Ship one synthetic inbound practice scenario. Never use real customer data,
PHI, an MBI, a full date of birth, credentials, or secrets in source, fixtures,
logs, prompts, screenshots, or commits.

Use a clearly fictional customer and enough scenario context to make Call Info
useful: first name, approximate age, state, a few non-identifying medication
categories, situation, concern, and call goal. The scenario must identify a
pinned customer voice and an inbound call direction. The AI customer begins
silent. The human agent speaks the opening first.

Include a short synthetic script with authored semantic turns:

- agent greeting
- a required TPMO-style disclosure represented by an immutable catalog ID
- recording consent and permission question marked as a required disclosure
- a needs question
- one or two follow-up turns
- a close

Do not ask a model to generate or paraphrase required wording. For this public
lab, use obviously synthetic placeholder disclosure wording rather than copying
regulated production copy. The important proof is that immutable catalog text,
ordering, coverage, and handoff mechanics work.

## Architectural rule: one conversation engine, thin UI

Separate the system into independently testable modules. Suggested shape:

```text
React cockpit
  -> Session controller (generation/session id; the only lifecycle owner)
  -> Browser audio engine (one mic owner; PCM frames; playback guard)
  -> Turn-taking policy (pure deterministic state machine)
  -> WebSocket protocol
  -> FastAPI orchestration server
       -> streaming STT adapter
       -> semantic endpoint adapter
       -> persona adapter
       -> TTS adapter

Committed transcript evidence
  -> ScriptNav engine (pure event-sourced navigation)
  -> visible current turn / compliance gates / Segue destinations
```

Use React + TypeScript for the browser and FastAPI + Python for the server so
the proven modules can move into the existing product with minimal translation.
Keep provider interfaces narrow. The intended real-provider path is Google
streaming Speech-to-Text, Gemini through Vertex AI for semantic endpoint and
persona generation, and Google Chirp 3 HD for the customer voice. Local fake
adapters are required for deterministic tests, but the UI must label fake mode
unmistakably and fake mode can never satisfy the human acceptance check.

Keep credentials server-side in environment variables or workload identity.
Commit an `.env.example` with names only. Never commit values.

## Audio mechanics

Implement one microphone owner for the entire active session.

1. `getUserMedia` requests mono audio with browser echo cancellation, noise
   suppression, and automatic gain control when supported.
2. Prefer an `AudioWorklet` pipeline that emits bounded PCM frames suitable for
   streaming STT. Downsample in a dedicated, tested module if the input sample
   rate differs. Do not repeatedly open and close the microphone for turns.
3. Send frames over one authenticated/session-bound WebSocket. Include protocol
   version, session generation, monotonic frame sequence, sample rate, and
   state enums. Do not send transcript text in diagnostics.
4. Local voice activity detection may detect onset, silence candidates, obvious
   blips, and barge-in energy. VAD is never transcript authority, never script
   navigation authority, and never the sole reason to grant the floor.
5. While the customer audio is playing, keep one mic owner but place it in a
   playback guard. Customer playback must not be forwarded as ordinary agent
   speech. Echo-cancelled, sustained human speech may trigger barge-in; then stop
   playback first, discard echo-tainted buffered frames, and begin a clean agent
   segment. If reliable barge-in cannot be proven, fail honestly and perfect
   strict half-duplex before claiming barge-in.
6. Muting discards the open agent segment and holds capture without generating a
   persona turn. Hang up closes the WebSocket, stops every MediaStream track,
   stops playback, cancels timers/requests, and invalidates the session generation.

Never synthesize the agent voice. Never let the AI customer speak first. Never
fabricate a transcript when STT is unavailable.

## Agent-turn completion: the central problem

Recognition-final is not conversation-final. Punctuation, provider-final, and a
short pause do not automatically mean the agent yielded the floor.

Create a pure turn-taking state machine driven by:

- VAD onset/silence/resume facts
- monotonic STT interim/final hypotheses and revisions
- hypothesis stability and meaningful token count
- deterministic local shape evidence such as an explicit final question
- a semantic endpoint verdict: `COMPLETE`, `INCOMPLETE`, or `UNCERTAIN`
- governed ScriptNav evidence that the agent reached the end of a required
  disclosure/handoff turn
- bounded timers and session generation

Required behavior:

- A one-to-three-second pause inside an authored multi-sentence turn holds the
  floor. The customer remains silent and the same agent turn continues.
- Resumed speech revokes any pending endpoint request. A late verdict for an old
  hypothesis revision is inert.
- `INCOMPLETE` normally vetoes a turn commit.
- A stable explicit closing question can commit after a bounded grace if the
  semantic result is still pending or uncertain.
- `INCOMPLETE` may be overridden only by strong governed evidence: ScriptNav has
  heard the end of a required disclosure block and the live transcript contains
  its authored closing handoff. This exception must not apply to arbitrary text.
- A long acoustic cap (up to 120 seconds for a careful disclosure) is a safety
  boundary, not the normal turn boundary. A genuine long cutoff may produce one
  short repair prompt. Resumed clear speech resets repair state and can complete
  normally; never deadlock after one repair.
- Empty/noise-only segments are discarded. No persona request is generated.
- Only a committed agent turn enters persona/Copilot context.

Represent this policy as a transition table or reducer with exhaustive tests.
Do not scatter timing booleans through React effects.

## Customer reply and conversation consistency

After exactly one committed agent turn:

1. Pause ordinary STT forwarding before customer playback.
2. Send the committed transcript and capped prior committed turns to the
   persona adapter. Put conversation history before the newest turn and reply
   rules in the prompt.
3. The customer may answer, ask a natural question, or voice a scenario concern.
   It must never deliver agent script wording, re-raise an already acknowledged
   concern, or start a new substantive topic immediately after agreeing to hear
   a required disclosure. In that case it should acknowledge briefly and yield.
4. Synthesize only the customer reply in the scenario-pinned voice.
5. Display the reply text immediately if desired, but do not make it eligible
   for Copilot, Segue, or conversation reasoning until audio playback completes.
   If the trainee barges in, the unspoken customer tail remains display-only and
   never enters committed AI context.
6. After natural playback completion, commit the customer turn and return to
   listening. Never create an autonomous AI-to-AI loop.

## ScriptNav mechanics

ScriptNav is a pure, event-sourced engine. Its position is not a scroll offset.
It consumes committed or stable ordered transcript evidence and emits a
governed script position, progress, hold reason, and compliance coverage.

- The authored semantic turn is the visible card. Sentences/tokens are internal
  matching anchors, not separate cards.
- While attached, show the complete current turn and the next two turns.
- Silence, noise, customer playback, VAD alone, and off-script words cause zero
  movement. Never fake “alive” scrolling.
- Match ordered, near-contiguous distinctive phrases over a bounded recent agent
  window. Allow modest real STT noise without global bag-of-words matching.
- Commits are monotonic in ordinary reading. Weak evidence holds. A later stale
  event cannot move the script backward.
- Required disclosure coverage is earned only from matched agent speech spanning
  every meaningful governed token, accumulated across pause-split final segments.
  Scrolling never earns coverage. Merely landing on the block never earns it.
- Manual scroll detaches the view, not the engine's ears. While detached, the
  user can browse all remaining turns. Strong speech evidence keeps updating the
  hidden live position without moving the frozen view. “Jump to live” reattaches
  at the latest evidence-backed position and never jumps backward.

## Segue mechanics

Segue helps the agent return from an off-script customer moment to the governed
script in one action.

- A Segue tap during customer playback queues one intent. It runs once after
  playback completes using only completed conversation context. Repeated taps do
  not fan out requests. Hang up cancels it.
- ScriptNav offers a deterministic list of forward destinations. The list stops
  at the first uncleared required disclosure. AI can land on that disclosure but
  can never cross it, invent a destination, jump backward, or author required
  wording.
- Ask the model for strict structured output: bridge text, strategy enum, and one
  offered destination ID. Validate it again client/server-side.
- The bridge appears once, inside the destination Script card as the current
  “Speak now” wording. Do not duplicate it in Copilot.
- Reading the bridge moves into the governed destination words. If the bridge
  replaces an authored lead-in, do not make the agent say both. Required catalog
  text remains unchanged and still must be read for coverage.
- If there is no eligible destination, make no model call and show one restrained
  recovery message. Never fall back to blind script advance.

## Session lifecycle and stale-work protection

Every async callback carries the current session ID and a monotonically
increasing client generation. Before applying a transcript, endpoint verdict,
persona response, audio chunk, playback completion, timer, repair, Segue result,
or completion result, confirm it still belongs to the active generation.

The session controller owns all teardown through one idempotent `dispose()`.
React components render controller state; they do not independently own mic,
socket, playback, or endpoint timers. A second practice session must start from
clean state even if the first server/WebSocket completes work late.

Model the main phases explicitly, for example:

`idle -> acquiring_mic -> listening -> agent_speaking -> endpoint_pending -> caller_thinking -> caller_speaking -> listening -> ending -> saved|save_failed`

Blocking mic/provider/socket failures must be honest and actionable. Do not keep
an active timer or call controls visible after the speech stream has terminally
failed. Completion failure offers retry without pretending the attempt saved.

## Observability without sensitive content

Provide a hidden developer trace and downloadable JSON trace containing only:

- timestamps/durations
- session generation and bounded request IDs
- state/event/reason/verdict enums
- frame, byte, and token counts
- ScriptNav block/line IDs and progress counts
- provider latency and error kind/status

Never include audio, transcript text, persona text, required wording, names,
phone numbers, prompt bodies, or secrets in diagnostics. The visible transcript
is session UI, not telemetry.

## Test strategy

Build deterministic tests before the full UI:

1. Turn-policy table tests: pauses, resume revocation, stale semantic verdicts,
   long disclosure, governed permission handoff, genuine cutoff/one repair,
   resumed question, empty segment, and acoustic cap.
2. ScriptNav corpus tests with noisy STT, pause-split disclosure coverage,
   off-script HOLD, customer audio inertness, detach/browse/reattach, no backward
   commits, and compliance-gated Segue destinations.
3. Session-generation tests proving every late callback from session A is inert
   after session B starts.
4. WebSocket protocol tests for sequence, reconnect/terminal close, stale request
   rejection, bounded provider timeouts, and cancellation.
5. Browser automation using synthetic audio only as a regression harness. It may
   prove wiring and UI states but must be labeled non-acceptance evidence.
6. A manual Chrome runbook for the real microphone/provider acceptance journey,
   including desktop and 390 x 844 mobile framing.

Add a small replay console that can feed de-identified scripted STT events into
the real reducer/ScriptNav modules and show the state timeline. It is an internal
lab tool, not part of the trainee UI.

## Milestone order

Do not attempt the whole experience in one undifferentiated pass.

1. Write the state/transition contracts and deterministic replay fixtures.
2. Prove ScriptNav and compliance/Segue destination rules without audio.
3. Prove the browser audio/WebSocket stream with live interim STT and no TTS.
4. Prove semantic endpointing on real multi-sentence speech and natural pauses.
5. Add exactly one persona reply and customer playback guard.
6. Prove three-turn conversation, repair, and replacement-session isolation.
7. Add Segue and detach/browse/reattach.
8. Mount the minimal polished cockpit around the proven mechanics.

After each milestone, record what is actually proven and what remains simulated.
Stop and report the first real-boundary failure with trace evidence; do not cover
it with a fallback.

## Deliverables

Commit:

- a concise architecture/transition document
- runnable browser and FastAPI applications
- provider interfaces plus deterministic fake adapters
- one synthetic scenario and immutable synthetic disclosure catalog
- pure turn-taking and ScriptNav modules with tests
- WebSocket protocol and lifecycle tests
- hidden PHI-free trace/replay lab
- real-microphone Chrome runbook
- `.env.example` with names only
- a root README with exact local commands and a clear provider-mode indicator

Maintain a `PROOF_STATUS.md` table with columns: journey, boundary, evidence,
status (`proven`, `simulated`, `failed`, `not tested`), and next action.

## Definition of done

Do not say “working,” “done,” or “end-to-end” until a real person has passed the
primary acceptance journey through the real provider adapters. Green tests may
justify “deterministic mechanics pass.” Fake adapters may justify “simulated
journey passes.” Neither is the product proof.

When the lab passes, identify the smallest portable modules and interfaces to
copy back into Wayfinder: turn-taking reducer, audio-session controller,
WebSocket protocol, ScriptNav evidence contract, compliance/Segue validator,
and session-generation guard. Do not propose copying the lab's visual shell or
rebuilding the full application around it.

