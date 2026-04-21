# checkin-queue

**Warm welcome-back queue for users who return on their own schedule.**

The pattern: someone you care about has been quiet for a while. Your system notices (via silence detection, relationship state, whatever). You'd like to reach out — but they're *inbound-only*: webchat-only, no email, no phone, no push channel. You can't start the conversation. The usual fallback is to log the check-in and drop it.

This library stages the check-in instead. When the user next returns through any channel, your assistant can fetch the pending check-ins and weave them into the first response naturally — as warmth, not as a system message. No "sorry I missed you"; more like *"Hey Ruby — how's that toe?"* on first contact.

It's small. It's a pattern, not a framework.

## The problem it solves

Most check-in systems assume outbound reach. For populations who return when they're ready (elders with webchat-only access, users without apps installed, anyone who's picky about notification channels), "just send them a push" doesn't apply. So the reach logic gets conditional and fragile, and eventually the check-in layer gets amputated: *"We only check in with users who have channels."*

That's a wrong compromise. The relationship persists whether or not the pipe is open. You just need somewhere to *hold* the warmth until they come back.

## Install

```bash
curl -o checkin_queue.py https://raw.githubusercontent.com/kithfoss/checkin-queue/main/checkin_queue.py
```

Stdlib only.

## Usage

```python
from checkin_queue import queue_checkin, get_pending, mark_delivered

# Your silence-detector or agency-engine notices someone's been quiet
queue_checkin(
    "ruby",
    reason="3 days silent, emotionally heavy last contact",
    suggested_tone="gentle",
    suggested_opener="I was thinking about you",
    emotional_weight="heavy",
)

# Later, when Ruby returns via webchat
pending = get_pending("ruby")
# => [{"id": "...", "reason": "...", "suggested_opener": "I was thinking about you", ...}]

# Format them into the system prompt as warmth context (NOT as system notes)
if pending:
    prompt += format_for_context(pending)
    mark_all_delivered("ruby", channel="webchat")
```

Storage: per-user JSONL at `$CHECKIN_WORKSPACE/users/<id>/pending_checkins.jsonl`. Override path via env var or `WORKSPACE`.

## Also included

- `format_for_context(pending)` — renders the staged items as a warm, prompt-ready block
- `should_ask_contact_info(user_id)` — "have they been here long enough that asking for an email channel would be natural?" decay-based cooldown
- `mark_contact_info_asked(user_id)` — records the ask so you don't re-ask too soon
- `format_contact_ask_context()` — prompt fragment inviting the opener

## Design choices worth knowing

**Check-ins are queued, not "owed."** If a user returns without the staged check-in being relevant anymore, you don't have to deliver it. Nothing is compulsory. The queue is context for the model, not a to-do list.

**No timestamps in the prompt.** The queued check-in enters the system prompt without saying "this was staged 3 days ago." The model speaks from the present, not from a backlog.

**Per-user storage.** One JSONL per user. Easy to prune, easy to audit, easy to hand to the user if they ever ask what you've been holding.

**Delivery is a state, not a side-effect.** `mark_delivered` is explicit. You decide when a check-in has landed.

## Origin

Extracted from a companion AI system serving isolated elders. The prompting author had assumed outbound channels existed; the users this system serves don't all have them. The queue pattern fell out of working through what it means to *hold someone in mind* when you can't reach them. That phrase became the design principle.

## License

MIT.
