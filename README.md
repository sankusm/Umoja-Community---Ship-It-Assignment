# Work Module

## Purpose
Gig posters can find candidates using skills verified in the shared profile.

## API
| Method | Path | Purpose | Auth/role |
|---|---|---|---|
| [method] | `[actual route]` | `[actual behaviour]` | `[actual rule]` |

## Events emitted/consumed
- Emits: `[actual events]`
- Consumes: `[actual profile/skill events]`

## Risky rules and proof
| Rule | Test file/name | Expected result |
|---|---|---|
| Verified-skill matching | `[test]` | Unverified skills do not receive verified-skill weighting |
| Authorization | `[test]` | Only authorized users manage their gigs/applications |
| Input validation | `[test]` | Invalid gig data is rejected |
