
# 🧭 GitHub Workflow & Contribution Policy

This document outlines our GitHub usage standards for code contributions, issue tracking, branching, commits, and pull requests.

---

## 📌 Table of Contents
- [1. Branching Strategy](#1-branching-strategy)
- [2. Commit Messages](#2-commit-messages)
- [3. Issues](#3-issues)
- [4. Pull Requests](#4-pull-requests)
- [5. Merging Policy](#5-merging-policy)
- [6. Tagging & Releases](#6-tagging--releases)
- [7. Best Practices](#7-best-practices)
- [8. Example Workflow](#8-example-workflow)
- [9. Resources](#9-resources)

---

## 1. 🌿 Branching Strategy

We follow a **feature branch workflow** with the following conventions:

| Branch             | Purpose                                     |
|--------------------|----------------------------------------------|
| `main`             | Production-ready, stable code only.          |
| `dev`              | Main integration branch for in-progress work. |
| `feature/<name>`   | New features (e.g. `feature/ticket-assignment`) |
| `bugfix/<name>`    | Bug fixes (e.g. `bugfix/login-error`)        |
| `hotfix/<name>`    | Emergency fixes that go directly into `main`. |

**Guidelines:**
- Never commit directly to `main`
- Always branch off `dev`
- Delete feature/bugfix branches after merging

---

## 2. ✏️ Commit Messages

Use [Conventional Commits](https://www.conventionalcommits.org/) for structured commit messages:

```bash
<type>: short description

# Optional longer description in body
```

**Common types:**
- `feat`: new feature
- `fix`: bug fix
- `docs`: documentation-only changes
- `style`: formatting (whitespace, etc.)
- `refactor`: code changes that neither fix a bug nor add a feature
- `test`: adding or updating tests
- `chore`: other changes like tooling or dependencies

**Examples:**
- `feat: add user profile editing form`
- `fix: correct issue with ticket status update`
- `docs: update GitHub policy`

---

## 3. 🐛 Issues

Track all work via Issues.

**Guidelines:**
- Clear title and description
- Include steps to reproduce (if bug)
- Use appropriate labels (`bug`, `enhancement`, `question`, etc.)
- Assign to responsible contributor

**Suggested format:**

```markdown
### Description
Brief summary of the issue.

### Steps to Reproduce
1. ...
2. ...

### Expected Result
...

### Priority
High / Medium / Low
```

---

## 4. 🔀 Pull Requests

All changes must go through Pull Requests (PRs).

**PR Requirements:**
- Descriptive title (use `feat:`, `fix:`, etc.)
- Link to relevant issue(s) (e.g. `Closes #15`)
- Keep changes focused (small PRs preferred)
- Use draft PRs for ongoing work
- Assign reviewers if applicable

**PR Checklist:**
- [ ] Code compiles and runs locally
- [ ] Follows project conventions
- [ ] Related issues linked
- [ ] No debug output or commented code

---

## 5. ✅ Merging Policy

| Role        | Can Merge Into   | Conditions                            |
|-------------|------------------|----------------------------------------|
| Admin       | `dev`, `main`    | After review, tests pass               |
| Contributor | PR to `dev` only | Self-reviewed or reviewed by admin     |

- **Squash & Merge** preferred to keep history clean
- Only merge `dev` → `main` for release-ready code
- Delete branches after merging

---

## 6. 📦 Tagging & Releases

We follow [Semantic Versioning](https://semver.org/):

```
<MAJOR>.<MINOR>.<PATCH>  e.g. v1.2.0
```

| Version Change | When to Use                                       |
|----------------|---------------------------------------------------|
| Major (`1.x`)  | Breaking changes                                  |
| Minor (`x.1`)  | New feature, backward compatible                  |
| Patch (`x.x.1`)| Bug fixes, no API/interface changes               |

**Tag Guidelines:**
- Create tags on `main` only
- Include release notes or changelog

**Example:**
```
v1.1.0 - Added ticket comments, updated profile editing
```

---

## 7. 💡 Best Practices

- Keep commits atomic (one logical change per commit)
- Write meaningful commit messages
- Use `.gitignore` to exclude secrets, logs, etc.
- Regularly pull from `dev` to stay in sync
- Document features and architectural decisions

---

## 8. 🧪 Example Workflow

1. Create issue: `Add ticket assignment form (#24)`
2. Create branch:
   ```bash
   git checkout -b feature/ticket-assignment
   ```
3. Make changes & commit:
   ```bash
   git commit -m "feat: add ticket assignment dropdown to update view"
   ```
4. Push to GitHub:
   ```bash
   git push origin feature/ticket-assignment
   ```
5. Open a pull request to `dev`, linking to `#24`
6. Review, squash, and merge after approval

---

## 9. 🔗 Resources

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [GitHub CLI](https://cli.github.com/)
- [GitHub Docs](https://docs.github.com/en)

---

_This policy should be reviewed and updated as the team or project evolves._