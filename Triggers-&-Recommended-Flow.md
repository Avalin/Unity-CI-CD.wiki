## 🚦 Trigger Matrix

| Trigger                  | What It Runs                                                            |
|--------------------------|------------------------------------------------------------------------|
| `pull_request`           | 🧪 Runs unit tests only (EditMode / PlayMode) for early validation      |
| `push` with `v*.*.*` tag | 🧪 + 🛠️ + 📦 Full CI: tests, multi-platform builds, GitHub Release     |
| `workflow_dispatch`      | 🧪 + 🛠️ Manual preview build (inputs used, no release)                  |

---

## 🍥 Recommended Workflow

1. 🔀 **Open a Pull Request**  
   Triggers unit tests to catch issues early.

2. 🧪 **Tests Pass & PR Approved**  
   Merge to `main` or your release branch.

3. 🎼 **Create a Git Tag (e.g., `v1.2.3`)**  
   Triggers full CI/CD: tests → builds → GitHub Release.

```bash
git tag v1.2.3
git push origin v1.2.3
```

> 🛠️ Curious how the dispatcher sets everything up?  
> [See full explanation of inputs & workflow orchestration →](./Trigger-Architecture-&-Input-Config)

