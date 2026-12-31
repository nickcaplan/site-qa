# Working on the shared checklist

Read [the checklist](qa/README.md) and [the decisions](decisions.md) before editing. Make one focused change at a time. Verify links and compare the changed text against each affected project's current instructions, including local gates that apply even if an overlay has not yet migrated. Leave narrower instructions with the project that uses them. Record durable decisions separately from routine fixes.

The [Friends of Ashley repository rules](https://github.com/nickcaplan/foa-website/blob/main/AGENTS.md) remain the source for its release and recurring QA instructions. This repository does not change those rules or grant permission to merge, deploy, create a hosted preview, change access or use real personal data. A local build is local evidence only.

Every website repository blocks merges until QA and an independent code review pass the exact head. The rule, the verdict format and the workflow to copy are in [qa/merge-gate.md](qa/merge-gate.md); read it before setting up a new site or writing a verdict.

Whoever wrote a commit on the pull request never posts its verdicts: both come from reviewers that did not write the change, and whoever merges confirms with them that they posted the verdicts for this exact head.

Use a branch for changes after setup. Get independent Code and QA on the exact head and passing applicable checks before seeking an explicit merge decision. After a merge, verify that the exact intended files and links are live on the default branch. This is a documentation repository and does not deploy sites.
