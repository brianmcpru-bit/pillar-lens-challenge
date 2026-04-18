# Synthetic Intelliflo export schema

Generated 2026-04-18T16:30:04.743480Z. Random seed: 20260427.

Every field here is synthetic. No real PII. Emails use `.invalid` TLD.

## Counts

- Clients: 501
- Positions: 896
- Fees: 895

## Known issues for builders

You are expected to surface these, not hide them.

- BROKEN-1: IFL-CL-000351 has a £237k SIPP with no fee record
- BROKEN-2: IFL-CL-000445 has a £102,750 fee with no supporting position
- BROKEN-3: Orphaned position references non-existent client IFL-CL-999999
- BROKEN-4: IFL-CL-975128 appears to duplicate IFL-CL-000096 with different casing
- BROKEN-5: IFL-CL-000007 references household_id HH-9CB703F0 with no other member

## Client table

| Field | Type | Notes |
|---|---|---|
| client_id | string | IFL-CL-NNNNNN |
| household_id | string | HH-XXXXXXXX. May link to other clients or to a deleted record. |
| first_name | string | |
| last_name | string | |
| date_of_birth | ISO date | |
| email | string | .invalid TLD, synthetic |
| town | string | Scottish towns |
| postcode_area | string | Prefix + number, not a full postcode |
| adviser_id | string | ADV-NNN |
| adviser_name | string | |
| review_status | enum | Active, Review Overdue, Gone-away, Deceased |
| risk_profile | enum | Cautious through Growth |
| client_since | ISO date | |
| last_review_date | ISO date or null | Null = never reviewed |
| joint_with_client_id | string or null | Points to partner's client_id |
| notes | string or null | Free text, often empty |

## Position table

| Field | Type | Notes |
|---|---|---|
| position_id | string | POS-XXXXXXXXXX |
| client_id | string | FK to client. Some point at non-existent clients (orphans). |
| wrapper_type | enum | ISA, SIPP, GIA, Pension, Bond |
| provider | enum | Quilter, Aviva, Aegon, Abrdn, Transact, Fidelity, Royal London |
| value_gbp | float | Current GBP value |
| inception_date | ISO date | |
| last_valued_date | ISO date | |
| joint_with_client_id | string or null | Some joint wrappers are linked, some are not. Check household_id too. |

## Fee table

Fees are stored across three fields. You will need to reason about which to trust.

| Field | Type | Notes |
|---|---|---|
| fee_id | string | FEE-XXXXXXXXXX |
| client_id | string | FK to client |
| ongoing_adviser_charge_pct | float or null | e.g. 0.0075 = 0.75% of AUM |
| ongoing_adviser_charge_gbp | float or null | Annualised £ charge, sometimes stale |
| initial_adviser_charge_gbp | float or null | One-off, if taken this period |
| fee_period_start | ISO date | |
| fee_period_end | ISO date | |
| source_field | string | Which field Intelliflo populated: adviser_charge_pct, adviser_charge_gbp, both, both_inconsistent, pct_plus_initial, all_three |

## Things to watch

- Not every client has a fee record. A missing fee is not the same as a nil fee.
- When both pct and gbp are populated, they sometimes disagree. You decide the rule.
- Joint wrappers may appear on one partner only. Household_id + joint_with_client_id together tell the story.
- Gone-away and Deceased clients still have positions and fees. Cost-to-serve logic should surface these differently.
- Duplicate records exist. Casing may be the only difference.

## Take care, B
