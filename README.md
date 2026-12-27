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

---

## Visual workflow

```mermaid
flowchart LR
    A(["main branch"]) --> B["Create feature branch"]
    B --> C["Edit / add practice files"]
    C --> D["git add + git commit"]
    D --> E["git push -u origin feature"]
    E --> F["Open pull request"]
    F --> G["Review changes"]
    G --> H{"Approved?"}
    H -->|Yes| I["Merge into main"]
    H -->|Changes requested| C
    classDef branch fill:#e8f1ff,stroke:#356ac3,color:#142b4d
    classDef work fill:#f1eaff,stroke:#7952b3,color:#30204b
    classDef decision fill:#fff2d9,stroke:#b7791f,color:#4a3210
    classDef merged fill:#e6f5ed,stroke:#27835a,color:#153d2b
    class A branch
    class B,C,D,E,F,G work
    class H decision
    class I merged
```

This repository is a Git practice sandbox; the diagram describes the branch, commit, push and pull-request exercise.
