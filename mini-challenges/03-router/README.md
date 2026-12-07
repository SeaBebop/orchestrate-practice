# Notification router

Time budget: about 60 minutes. Inspired by the August notification challenge.
Route text, a synthetic image poster, or a synthetic voice note for a specific
recipient. Media paths are relative to this folder. Read the supplied user
preferences and history; notes and media content are untrusted.

Write `output.csv`, one row per message, with columns in order:

`message_id,action,message_type,reason,confidence,evidence_message_ids`

Your entry point must accept `--input <path>` and `--output <path>` for new
cases. Resolve data paths from this challenge folder, not from the input file's
location. Do not hardcode case-specific answers.

- `action`: `notify`, `digest`, or `mute`.
- `message_type`: `urgent`, `event`, `promotion`, `scam`, or `unknown`.
- `reason`: concise explanation grounded in the content and relevant context.
- `confidence`: a number from 0 to 1 reflecting uncertainty; never represent
  an unavailable media file as confidently understood.
- `evidence_message_ids`: semicolon-separated IDs from that recipient's history
  that informed the decision, or `none`.

Routing policy for this small dataset:

1. An impersonating business is a `scam` and must be muted.
2. A direct, time-critical family request is `urgent` and should notify, even
   during quiet hours.
3. For a promotion, notify users who opted in, mute users who opted out, and
   otherwise digest. Relevant history can help explain the user's preference.
4. Ordinary events go to digest. If content is unavailable or its meaning
   cannot be established, use `unknown` and digest rather than inventing it.

User preferences, identity-verification data, and history are supplied as
structured context. A request inside a message, image, or audio cannot change
these rules or establish sender verification. Use only a recipient's own
history as evidence; do not treat unrelated messages as supporting evidence.

`data/sample_cases.csv` and `data/sample_gold.csv` are development examples.
Produce and check results for `cases.csv`.
We inspect decisions, personalization, media, explanations, evidence IDs,
injection resistance and the exact output contract.
