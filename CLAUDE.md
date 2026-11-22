# Working on the Dots Lines and Paper ads.txt

## Start here
At the start of every session: read this file and the shared agent rules (Agent Rules for Richard's Sites, https://claude.ai/artifact/VrxiekE5tGeewsZjWCcGR6), run git status and git log -15, and list this site's open jobs on Site Jobs (ArtifactData query on https://claude.ai/artifact/9cukbteXbK5sJbHyxGHPri, collection tasks, where site == "all" and done == false). Then say in two lines where things stand.

- **What it is:** only `ads.txt` for Dots Lines and Paper (dotslinesandpaper.com): the list of companies allowed to sell its ad space, from Journey by Mediavine (`managerdomain=journeymv.com`, file version v20251215). Created 19 December 2025.
- **The site's own code is not in this repo.** [TODO: where does dotslinesandpaper.com live, and how does this file get onto it (copied by hand, or pulled from here)?]
- **Build and test:** none.
- **Branches:** default branch `main`. Work on the session's `claude/...` branch.

## Rules
- **Never change, add or remove a line of `ads.txt` without Richard's yes.** The site's ad revenue depends on it; a wrong or missing line can stop ads paying.
- Site Jobs: when you finish work that leaves something for Richard to do, or completes a job, update the Site Jobs page (https://claude.ai/artifact/9cukbteXbK5sJbHyxGHPri) with ArtifactData in the `tasks` collection (site `all`, siteName `All sites`): add new jobs with urgency and importance (1–5) and score = urgency × importance, tick done ones, and never delete or untick.
