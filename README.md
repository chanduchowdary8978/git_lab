# Git Lab

A small scratch repository for practicing basic Git and GitHub workflows.

## Contents

- `hello.txt` — sample text committed on the main branch.
- `feature.txt` — sample file created while practicing a feature-branch workflow.
- `extra_file.txt` — sample file added directly through the GitHub interface.

## Purpose

This repository is a Git workflow exercise, not a software product or machine-learning project. It is kept separate from the engineering portfolio projects so that branch, commit, and remote-edit practice is not mistaken for application code.

## Practice workflow

A typical exercise can use:

```bash
git clone https://github.com/chanduchowdary8978/git_lab.git
cd git_lab
git switch -c feature/example
# edit or add a text file
git add .
git commit -m "Add example change"
git push -u origin feature/example
```

Open a pull request on GitHub to practice review and merging.
