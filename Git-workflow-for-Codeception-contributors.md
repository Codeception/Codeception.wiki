The contribution rules (target branch, coding standard, tests) are in [CONTRIBUTING.md](https://github.com/Codeception/Codeception/blob/main/CONTRIBUTING.md). This page shows the git commands for the workflow described there.

### 1. Fork and clone the repository

[Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) the Codeception repository on GitHub, then clone your fork and add the main repository as `upstream` remote:

```sh
git clone git@github.com:YOUR-GITHUB-USERNAME/Codeception.git
cd Codeception
git remote add upstream git@github.com:Codeception/Codeception.git
```

If you get errors like "Permission denied (publickey)", [add an SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

### 2. Check for an issue

Bigger changes should have an issue, so they can be discussed before you spend time on them. If there already is one, leave a comment that you are working on it. Small changes and documentation fixes don't need an issue.

### 3. Update your local `main`

Do this before starting any new work:

```sh
git switch main
git pull upstream main
```

### 4. Create a branch

Each bug fix or feature goes into its own branch, based on `main`:

```sh
git switch -c name-of-your-branch
```

### 5. Make your changes and add tests

See [tests/README.md](https://github.com/Codeception/Codeception/blob/main/tests/README.md) for how to set up and run the tests, either locally or with Docker. Check the code style before committing:

```sh
composer cs-prod
composer cs-tests
```

### 6. Commit your changes

```sh
git add path/to/my/file.php
git commit
```

Use `git add -p` to select individual changes for the commit.

### 7. Push the branch and open a pull request

```sh
git push -u origin name-of-your-branch
```

Then open a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) against the `main` branch of Codeception/Codeception. Each pull request should contain a single change.

### 8. Keep your branch up to date

If `main` has moved on and your pull request has conflicts, rebase your branch and force-push it:

```sh
git fetch upstream
git rebase upstream/main
git push --force-with-lease
```