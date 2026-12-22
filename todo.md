# Tech debt

Known issues from the independent code scan of 3 November 2026, not yet
fixed. Each entry says what is wrong, how it shows up, and the intended fix.
The scan's other findings were fixed at the time and are recorded in
`docs/review-log.md`.

## 1. Fixed: the target's answer could steer the judges

Fixed on 21 December 2026 (random per-call answer tag, `raw_decode` verdict
parsing, a neutral injection case and the README caveat); see
`docs/review-log.md`.
