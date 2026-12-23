# Git Branching

Git branching allows developers to work on different features independently.

A branch is an independent line of development in a Git repository.

The main branch contains the main version of a project.

Developers create separate branches to work on new features safely.

After completing their work, they can merge their branches into the main branch.

## Example Git Commands

1) Create a branch:
   git branch feature/login

2) Switch to a branch:
   git switch feature/login

3) Create and switch to a new branch:
   git switch -c feature/signup

4) List branches:
   git branch

5) Merge a branch:
   git merge feature/login
   ## Benefits of Git Branching

* Allows team members to work independently.
* Keeps the main branch organized.
* Makes collaboration easier.
* Helps developers test new features safely.