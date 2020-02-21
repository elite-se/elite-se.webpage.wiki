# Style guide
* commit messages: https://chris.beams.io/posts/git-commit/ (Kleinbuchstabe am Anfang)
* keine merge bubbles: https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase `git pull --rebase`

## Feature branch workflow
https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow
* feature branches mit feature/<featurename>
* dev branch heißt development - feature branches nur in dev mergen sobald feature fertig
* master branch enthält nur stabile zustände, immer nur von dev mit --no-ff committen