# Git & GitHub Practice Lab

A beginner-friendly repository to practise the Git workflow: pull, branch, commit, push, and merge.

## Workflow

1. Clone the repository.
2. Pull the latest changes from `main`.
3. Create a feature branch.
4. Make changes and commit them.
5. Push the feature branch to GitHub.
6. Open a pull request and merge it into `main`.

## Commands

```bash
git clone https://github.com/yashgg-hub/branching-lab.git
cd branching-lab
git pull origin main
git switch -c feature/git-workflow-demo
# edit files
git add .
git commit -m "Add Git workflow practice guide"
git push -u origin feature/git-workflow-demo
```

After pushing, create a pull request from `feature/git-workflow-demo` into `main`, review it, and merge it.
