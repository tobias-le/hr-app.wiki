# Orientation

## Most important info: 
**Branches**

1. test
2. pre-prod
3. main (== production)

**Databases:**
Each environment has it's own DB. So beware of this when you will be testing your changes.

## How to create PRs
1. create a branch (feature/.., hotfix/.., deployment/.. etc.)
2. commit your changes
3. create a PR (either using Pull Requests page or in Code page using GitHub hint) 
> base branch is the one you want to merge your branch into <br>
> your branch should be in the compare one
4. note that you can only merge YOUR branches into TEST branch
**ONLY AFTER your changes have been merged into the test branch and tested adequately, can you MERGE INTO PRE-PROD branch**
**YOU CANNOT MERGE INTO PRODUCTION UNLESS YOU ARE THE PM**

**NOTE: for all three environments/branches**
- If you want to test the deployed version immediatelly, you have to let Le Nhu Quynh Vanessa or Tobias Le know so they can deploy it for you
- You do not have any permissions to delete or force push

### Test branch/environment
- You can merge all unprotected branches into this branch
- This branch has no restrictions

### Pre-prod branch/environment
- You can merge into this branch only from the test branch

### Production branch/environment
- So far, only the PM's can merge ONLY the PRE-PROD into this branch