# Working on the Dots Lines and Paper ads.txt

## Start here
At the start of every session: read this file and the shared agent rules (Agent Rules for Richard's Sites, https://claude.ai/artifact/VrxiekE5tGeewsZjWCcGR6), run git status and git log -15, and read HQ's agent guide (`/api/v1/agent/guide`; HQ's address is in the Agent Rules) and follow it, then list this site's open tasks in HQ with `/api/v1/agent/tasks?site=all`. Then say in two lines where things stand.

- **What it is:** only `ads.txt` for Dots Lines and Paper (dotslinesandpaper.com): the list of companies allowed to sell its ad space, from Journey by Mediavine (`managerdomain=journeymv.com`, file version v20251215). Created 19 December 2025.
- **The site's own code is not in this repo.** [TODO: where does dotslinesandpaper.com live, and how does this file get onto it (copied by hand, or pulled from here)?]
- **Build and test:** none.
- **Branches:** default branch `main`. Work on the session's `claude/...` branch.

## Rules
- **Never change, add or remove a line of `ads.txt` without Richard's yes.** The site's ad revenue depends on it; a wrong or missing line can stop ads paying.
- HQ tasks (Site Jobs closed on 3 December 2026: never write to it): when you finish work that leaves something for Richard to do, or completes a job, update this site's tasks in HQ, site key `all`, as HQ's agent guide (`/api/v1/agent/guide`; HQ's address is in the Agent Rules) explains: add or update tasks with urgency and importance (1–5) (HQ works out the score), tick done ones, and never delete or untick.
