# Getting started

## 1. Make sure your green squares count

GitHub counts a commit on your contribution graph only if:

- the commit email is one that's linked to your GitHub account (check with `git config user.email`),
- it lands on the repo's default branch (usually `main`), and
- the repo is your own, not a fork.

If a day's work doesn't show up, GitHub's help page "Why are my contributions not showing up on my profile?" covers the other cases.

## 2. Create the repo

1. On GitHub, create a new public repo named `data-engineering-journey`, with no README.
2. On your laptop, inside this folder:

```
git init
git add .
git commit -m "Start my data engineering journey log"
git branch -M main
git remote add origin https://github.com/Captain-Abhay/data-engineering-journey.git
git push -u origin main
```

## 3. The daily rule

At least one real commit a day. On tired days, ten minutes is enough:

- one line in `mistakes.md`,
- a three-line note in `til/`,
- today's file in `log/`,
- one SQL practice solution with a comment.

Avoid empty commits, auto-commit scripts, and splitting one change into many commits. Recruiters open the commits, and filler is easy to spot.

## 4. Commit messages

Say what changed and why, in the present tense: `Add retry with backoff to the API loader`, not `update` or `fix stuff`.

## 5. Keep work and personal separate

Never commit company code, data, credentials, table names or internal details from your job. Build personal projects on public or synthetic data.
