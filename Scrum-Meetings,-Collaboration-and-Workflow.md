## Meeting schedule

Weekly sprints with meetings two times a week (Thursday during lab and Sunday at 7:00 pm).
Meeting summaries will be posted to Team Google Chat.

## Collaboration

On top of weekly meetings, Discord and Google Chat are to be used for team communication. The Google Chat will contain all important discussion points and meeting summaries. The Discord will be used for collaboration, pair programming and general discussions.

## Workflow 

User stories and issues in progress will be tracked through the project board. Every new feature, refactoring or bug fix will be developed on a separate branch with a unique, descriptive name. Once someone completes a work item, they will open a pull request. Everyone must have their pull request reviewed by another team member before it can be merged onto the main branch. Once a feature has been merged onto the main branch, that feature branch will be deleted.

#### Git Workflow Reference

Make sure main is up to date

```bash
git pull origin main
```

Create a new feature branch locally and switch to it

```bash
git switch -c new-feature
```

Push the new branch to remote

```bash
git push origin new-feature
```

Make frequent commits and pushes to remote. Continuously check for updated code from remote.

```
git pull origin main      # May have to do this from main
git merge main            # Do this from new-feature
```

Once feature is complete, push to `origin new-feature` and open a pull request on GitHub. Once the pull request is accepted, delete the feature branch on both GitHub and locally. 

```
git branch -d new-feature      # Delete the local branch 
git remote prune origin        # Clean up any references to remote branch that no longer exist
``` 


