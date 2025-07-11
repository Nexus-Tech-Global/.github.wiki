

These are the standard commit and PR conventions used across all Nexus Tech Global development repositories.

---

## 📂 Commit Message Format

We follow the [Conventional Commits](https://www.conventionalcommits.org/) standard.

### ✅ Format

```
type(SCOPE): short description
```

### 🔹 Examples

```
feat(CHAT-101): add greeting intent fallback  
fix(CHAT-118): handle webhook timeout errors  
chore(deps): upgrade LangChain version  
refactor(CHAT-89): simplify response reducer  
```

### 🔹 Types

* `feat`: New feature
* `fix`: Bug fix
* `chore`: Internal tooling, dependencies
* `refactor`: Code change that doesn’t fix a bug or add a feature
* `docs`: Documentation only
* `test`: Adding or fixing tests

### ❌ Don't

* Do not include `Closes`, `Fixes`, or similar [keywords](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword) in commit messages or PR titles. Read more about the [keywords](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue#linking-a-pull-request-to-an-issue-using-a-keyword).
* Don’t write vague messages like `update` or `fix bug`

---

## 📋 Pull Request Guidelines

Each pull request should map to a single issue, follow a consistent format, and include a clear summary.

### 🔹 PR Title Format

```
feat(CHAT-101): Implement greeting intent fallback
```

### 🔹 PR Body Format

```markdown
Closes #101

### Summary
- Implemented fallback response for empty greeting intents
- Updated intent router to use default responses
- Covered edge cases in unit tests
```

> ✅ Use `Closes #issue` only in PR descriptions targeting the main branch
> ♻️ Use `Refs #issue` for partial work, intermediate PRs, or PRs targeting non-main branches

---

## ✅ Commit & Push Rules

* Each pull request must contain only one commit
* Always squash your commits locally before pushing
* Rebase your feature branch onto the latest version of the parent branch before pushing

---

## 📌 Environment Deployment Workflow

* Use the project timeline board to track issue progress and clearly note which pull requests have been merged into which environments. Example:

  ```
  Merged development/staging/production: [pull request link]
  ```

### 🔹 For issues with sub-issues:

* On the **development** environment, you may merge pull requests for each sub-issue independently. After merging, add a comment to either the sub-issue itself or the parent issue to update the status.

* When deploying to **staging**, **squash all commits** from the sub-issues into **a single commit** representing the main issue. Then **cherry-pick** that single commit onto the staging branch.

* From **staging to production**, continue cherry-picking that same commit to maintain consistency and ensure a clear, traceable change history.
