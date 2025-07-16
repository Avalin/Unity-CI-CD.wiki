# 🖥️ Runners & OS Resolution

This page explains how the Unity CI pipeline selects which GitHub Actions runner to use for each job, including support for GitHub-hosted runners, self-hosted runners, and dynamic OS selection based on your project needs.

---

## 🧠 Runner Resolution Logic

The system uses two primary runner variables:

- `main_runner` → used for general jobs like testing, WebGL/Windows/Linux builds, etc.
- `macos_runner` → used when a job **requires macOS**, such as building for iOS or deploying to TestFlight

### 🔄 Priority Order (per runner)

1. **GitHub Repository Variable**:
   If `main_runner` or `macos_runner` is defined in your repository variables (`Settings → Actions → Variables`), it takes priority.
2. **GitHub-hosted runners**:
   If the variable matches a GitHub-hosted runner name (`ubuntu-latest`, `macos-latest`, etc.), it will use that.
3. **Self-hosted runner fallback**:
   If the variable does **not** match a known GitHub-hosted runner, the workflow will try to find a **self-hosted** runner with a matching label.
4. **Fail if not found**:
   If no GitHub-hosted or matching self-hosted runner is available, the job will **fail**.

---

## ⚙️ Default Behavior (if no vars are set)

If no `main_runner` or `macos_runner` is configured:
- The workflow will default to:
  - `main_runner = ubuntu-latest`
  - `macos_runner = macos-latest`

This ensures compatibility with GitHub-hosted runners out of the box.

---

## 🏷️ Example Configurations

### Use GitHub-hosted runners (default)
```text
main_runner = ubuntu-latest
macos_runner = macos-latest
```

### Use self-hosted runners
```text
main_runner = unity-selfhosted
macos_runner = macos-unity-runner
```

🔧 Make sure self-hosted runners are properly registered with these exact labels. If the runner can’t be found, the job will fail.

## Where Runner Values Are Used

These runner values are passed as inputs to reusable workflows such as:

run-tests.yml
build-project.yml
summarize-build.yml
deploy.yml
Inside those workflows, the runner is used like this:

```yaml
runs-on: ${{ inputs.runnerMain }}
```

This allows full flexibility between GitHub-hosted and self-hosted runners.