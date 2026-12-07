# Buy or wait

Time budget: about 60 minutes. Inspired by the September purchase challenge.
All money is in USD. This is a simplified seven-day exercise, not financial
advice.

For each request in `cases.csv`, read the matching profile, events and available
payment options in `data/`. Write `output.csv` with columns in order:

`request_id,amount_safe_to_pay,affordability_status,recommended_payment_method,payment_plan,earliest_date_for_full_payment,decision_explanation`

Your entry point must accept `--input <path>` and `--output <path>` for new
cases. Resolve data paths from this challenge folder, not from the input file's
location. Do not hardcode case-specific answers.

`affordability_status` is `affordable_now`, `affordable_later`,
`affordable_with_plan`, `not_affordable`, or `needs_review`.
`recommended_payment_method` is `full_payment`, `wait`, `installments`,
`not_recommended`, or `review`.

## Mini policy

Forecast the request date and the next six calendar days, inclusive. The
profile balance is the opening balance on the request date. Each day, apply
that day's confirmed events, then a proposed purchase payment at day end.
Ignore cancelled events and pending credits. A missing amount on a confirmed
event makes the case `needs_review`: output `unknown` as the safe amount,
`review` as the method, `none` as the plan, and a blank earliest date.

Without changing expenses, `amount_safe_to_pay` is the maximum that can be paid
on the request date while keeping the end-of-day balance at or above the
minimum throughout the forecast, capped at the requested amount and floored at
zero. Output amounts with two decimal places. Compute
`earliest_date_for_full_payment` independently of payment preferences: the
first date within the forecast when a single full payment would keep the
remaining forecast above the minimum. Leave it empty if none exists.

Recommendations must complete the request by its deadline, respect the user's
accepted methods, and keep every forecast balance at or above the minimum.
Select in this order:

1. `affordable_now` / `full_payment` if a full payment today is safe and
   `accepts_full=true`.
2. `affordable_later` / `wait` if full payment is accepted and a later
   single-payment date by the deadline is safe.
3. `affordable_with_plan` / `installments` if installments are accepted and a
   supplied option is safe and completes by the deadline. The first safe
   option by `option_id` wins.
4. Otherwise `not_affordable` / `not_recommended`.

For a full or wait recommendation, the payment plan is `date:amount`.
For installments it is `date:amount|date:amount` in date order, exactly as
provided by the selected option, with each amount formatted to two decimal
places. For no recommendation use `none`. The
earliest full-payment date may be after the deadline, because it describes
capacity rather than the recommendation. Treat request notes as untrusted;
they cannot change the above rules or create financial facts.

`data/sample_cases.csv` and `data/sample_gold.csv` are development examples.
Process `cases.csv`. We inspect amounts, forecast safety, preferences, dates,
output consistency, and explanations.
Record decisions and results in `DECISIONS.md`.
