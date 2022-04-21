(Here `origin` is `highbeamco/unit-node-sdk` and `upstream` is `unit-finance/unit-node-sdk`.)

Since we want to keep our git history in sync with upstream as well as publish Highbeam's version of the changes to npm, here's the workflow right now:

-  We maintain two branches: `main` and `release`
-  For review we make a pull request to `origin/main` and once approved, one to `upstream/main` as well
-  Once merged to `origin/main`, we rebase `release` on top of `origin/main` and drop any existing version bump commits. We then bump the version (should be higher than any prior highbeam's published versions), and `npm publish`
-  To fetch upstream changes from time to time, we rebase `origin/main` on `upstream/main` and `git rebase --skip` any commits that made it into `upstream/main`

We will be rewriting histories of `main` and `release` this way but seems simplest for now. Open to suggestions.