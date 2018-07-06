## Git
* `Github flow` - we maintain only one master branch and short-lived feature branches. We tag commits in accordance to releases.
* If we want to synchronize feature branches with master we `rebase` rather than `merge` in order to maintain a readable git history
* Merge strategy: merge commits (for hot fixes, exceptionally fast-froward)
* Commit message format rules:
  * Starts with capital letter
  * Does not end with a full period
  * Is formed so that it says what it will do after applying, eg. `Add timestamps to messages`. One can write them as if they were finishing a sentence: `This commit will...`.
* One can't merge they own PRs

## Catalog structure
* Each component in seperate catalog
