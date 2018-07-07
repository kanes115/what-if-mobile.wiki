## Git
* `Github flow` - we maintain only one master branch and short-lived feature branches. We tag commits in accordance to releases.
* If we want to synchronize feature branches with master we `rebase` rather than `merge` in order to maintain a readable git history
* Merge strategy: merge commits (for hot fixes, exceptionally fast-froward)
* Commit message format rules:
  * Starts with capital letter
  * Does not end with a full period
  * Is formed so that it says what it will do after applying, eg. `Add timestamps to messages`. One can write them as if they were finishing a sentence: `This commit will...`.
* One can't merge they own PRs
* "50/72" rule - The first line of your commit message must be maximum 50 characters long. No more, and (ideally), no less. Leave a blank line. Start writing your description. The description can be as verbose as it suits you. Each line in your description should though wrap at the 72nd mark.



## Catalog structure
* Each component in seperate catalog
