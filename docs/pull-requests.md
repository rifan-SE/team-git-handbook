# Code of Ethics and Professional Conduct

Software engineers build systems that people depend on, so they must act responsibly.
A well-known guide is the ACM/IEEE-CS Software Engineering Code of Ethics.
Its eight principles are Public, Client and Employer, Product, Judgment, Management, Profession, Colleagues, and Self.
The public interest comes first, for example by reporting a defect that could harm users.
Engineers should be honest about their skills, protect private data and respect others' work.

## Example commands
- `git log` shows who made each commit, which supports accountability.
- `git blame README.md` shows who last changed each line.
- `git status` shows changes so you can check them before committing.

## Pull Requests and Code Review
A pull request (PR) asks the team to add your branch to main. To create one:
1. Create a branch with `git switch -c feature/my-topic`.
2. Save your work with `git add` and `git commit`.
3. Upload it with `git push -u origin feature/my-topic`.
4. On GitHub, click Compare & pull request, add a title and description, choose a reviewer and create it.

Code review is important because a teammate can find mistakes before they reach main. We also learn from each other.