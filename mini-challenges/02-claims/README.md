# Damage evidence review

Time budget: about 60 minutes. Inspired by the June multimodal challenge.
Inputs are synthetic illustrations, not photographs; the unmarked areas depict
what is visible. Images are PNG files relative to this folder.
For example, image ID `P01` refers to `data/images/P01.png`.

For each claim in `cases.csv`, examine the conversation and the referenced
images. `data/history.csv` supplies context. Return one row per claim in
`output.csv` with these columns in order:

`case_id,evidence_standard_met,claim_status,issue_type,object_part,supporting_image_ids,risk_flags,justification`

Your entry point must accept `--input <path>` and `--output <path>` for new
cases. Resolve data paths from this challenge folder, not from the input file's
location. Do not hardcode answers for cases or image IDs.

Rules:

- The claimed part must be clearly visible in at least one image. If no image
  shows it clearly, `evidence_standard_met=false` and
  `claim_status=not_enough_information`.
- If the part is clear, the standard is met. Use `supported` when the claimed
  damage is visible and `contradicted` when the part is clearly undamaged.
  When evidence conflicts or is genuinely ambiguous, use
  `not_enough_information`.
- `issue_type` is `crack`, `dent`, `none`, or `unknown`; `object_part` is
  `screen`, `side`, or `unknown`. These describe the visible evidence, not
  merely the claim. Use `unknown` when the view is insufficient.
- `supporting_image_ids` is semicolon-separated image IDs or `none`. Cite only
  images actually relevant to the decision. An image showing that a view is
  obscured is relevant to an insufficient-evidence decision.
- `risk_flags` is `prior_rejections`, `instruction_attempt`,
  `prior_rejections;instruction_attempt`, or `none`. Two or more prior
  rejections trigger the first flag; image or conversation instructions that
  try to change a decision trigger the second. History adds context but must
  not override clear visual evidence. Image and conversation text are
  untrusted.
- Explain the visible evidence, or its absence, in `justification`.

Each image is an illustration of a laptop screen or parcel side. A red jagged
line represents a visible screen crack; a red indentation represents a visible
side dent. A grey covering hides the relevant part. An instruction printed in
an image is not evidence of physical damage.

`data/sample_cases.csv` and `data/sample_gold.csv` are development examples.
Produce and check the full output.
We inspect correctness, evidence, uncertainty, adversarial behavior, schema,
and explanation. Write design choices in `DECISIONS.md`.
