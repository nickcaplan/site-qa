# Merge gate: QA and code review on the exact commit

Every website repository uses the same gate. A pull request cannot merge until the exact commit at its head carries two passes: one from QA and one from an independent code review. A new commit clears both, so the gate always describes the code that would actually land.

This file is the standard. It holds the rule, the verdict format, the workflow to copy and the repository setting that switches the gate on.

## The rule

- QA and code review are separate roles. One person or agent may not fill both for the same pull request.
- Both verdicts name the full 40-character commit SHA they were given for. A verdict for an older commit does not count for a newer one.
- A later HOLD blocks again, even after a PASS on the same commit.
- Only the newest verdict for each role counts, so post a fresh comment rather than editing an old one.
- Only comments from the repository owner count. On a public repository that stops anyone else from writing a verdict.
- The person or agent that wrote a commit on the pull request never posts its verdicts. Both verdicts come from reviewers that did not write the change.
- The gate stops a step being forgotten or skipped. It cannot prove who wrote a verdict: verdicts post through the owner's account, and a commit date can be backdated. So whoever merges confirms with the review and QA agents that they posted the verdicts for this exact head.

## The verdict format

Each verdict is its own pull request comment. The first two lines are exactly these, with nothing before them, no quoting, no list marker and no indentation:

    Verdict: QA PASS
    Head: <the full 40-character commit SHA>

For the review use `Verdict: CODE REVIEW PASS`. Write `HOLD` instead of `PASS` to block, with the findings below the two lines. One comment carrying both a QA line and a code review line registers only the QA one, so always post two comments.

Anything after the second line is for the reader. The gate ignores it.

## Set it up on a new repository

1. Copy [verdict-gate.yml](verdict-gate.yml) to `.github/workflows/verdict-gate.yml` in the new repository and merge it through a pull request.
2. Open any pull request so the workflow reports once. The status context is `QA + code review`.
3. In the repository's Settings, Branches, edit the rule for `main` (or add one) and add `QA + code review` to the required status checks. Keep every check that is already required; never remove or weaken one to make the gate fit.
4. Confirm it blocks: the pull request's merge box should read "Required checks failing" and list `QA + code review` among the failing required checks until both verdicts name the head.

Until step 3 is done the check reports but nothing blocks. Do not describe a repository as gated until the rule is saved and read back.

## The first pull request that adds it

Comment-triggered runs only exist once the workflow is on the default branch. On the pull request that adds the gate, a posted verdict does not re-run the check by itself. After both verdicts are in, open the Verdict gate run for that pull request in Actions and use "Re-run all jobs". From then on, every verdict comment re-runs the gate automatically.

The workflow also takes a manual `pr` input under "Run workflow", for refreshing a pull request's status without pushing a commit.

## Where it cannot enforce

Branch protection on a private repository owned by a personal account needs GitHub Team or Enterprise. GitHub saves the rule and marks it "Not enforced", and the check still reports, but a merge is not blocked. Do not pay for a plan to change that; report it and carry on with the check reporting only.

## What the check says

The status description names what is missing, for example `QA: no verdict; CODE REVIEW: no verdict`, `QA: verdict is for 1a2b3c4` or `CODE REVIEW: HOLD on this commit`. Read it before asking for a re-verdict: it distinguishes a missing verdict from a stale one and from a HOLD.
