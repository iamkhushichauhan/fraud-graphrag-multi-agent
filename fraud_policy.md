# Fraud & Seller Risk Investigation Policy (Draft)

## 1. Card & Account Velocity
- Escalate to HOLD if a `card1` shows elevated transaction frequency or sudden spend above its historical median.
- High-value transactions paired with brand-new card history warrant extra verification.

## 2. Shared Device & Fraud Rings
- A `DeviceInfo` linked to multiple distinct `card1` accounts or prior fraud neighbors is a strong ring signal.
- Missing device telemetry (`DeviceInfo` null) lowers confidence on high-amount orders and favors HOLD over instant APPROVE.

## 3. Email Domain Mismatch
- Compare `P_emaildomain` (purchaser) and `R_emaildomain` (recipient). Mismatches on high-ticket orders require checking historical card/address overlap.

## 4. Verdict Definitions
- APPROVE: Low historical entity risk, consistent amount/email/device signals.
- HOLD: Ambiguous signals, missing identity fields, moderate graph risk, or conflicting evidence needing analyst review.
- BLOCK: Repeated fraud-ring overlap, severe anomalies, or corroborating SQL + graph red flags.
