# Notes — variant A (manager / deadline)

- Bounty: One-Line Office Joke Laugh-Off, $2 USDC winner-takes-all, judge z-ai/glm-5.3-flash pairwise.
- Concept: a manager "celebrates" the team being ahead of schedule by moving the deadline earlier — so early the project is due last Tuesday, and the team is somehow still behind.
- Why this concept: it centres a manager AND a deadline (criterion 1), turns on a fresh twist (deadline moved into the past as a reward, not the recycled "meeting could have been an email" / printer / Monday material), and has two turns in one line so the second half re-frames the first.
- Gate: main.py writes /output/entry.txt first; repo-root entry.txt copy is wrapped in try/except (read-only grader sandbox). Stdlib only, deterministic, no network/time/randomness.
- Verification: read-only simulation exit 0; two runs byte-identical (see run log below).
- Status: local commit only. NOT pushed, NO GitHub repo created, NOT bundled, NOT submitted. Coordinator picks one variant.
