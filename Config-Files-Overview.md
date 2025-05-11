# 🛠 Configuration Files Overview

The Unity CI/CD pipeline reads four primary configuration files from `.github/config/` to dynamically control build behavior, targets, and deployment strategies. See the ones defined in this project [here](https://github.com/Avalin/Unity-CI-Templates/tree/main/.github/config).

---

## 📁 File Structure

```
.github/config/
├── build-profiles.json
├── build-targets.json
├── defaults.json
└── deploy-targets.json
```

---

## 🔧 `build-profiles.json`

Defines **Unity Build Profile names** to be used with `-buildProfile` for Unity 6000+ (Unity 6) versions.

Each entry maps a Unity `buildTarget` to a profile name per build type.

```json
"StandaloneLinux64-Server": {
  "preview": "CI-LinuxServer-Preview",
  "release_candidate": "CI-LinuxServer-RC",
  "release": "CI-LinuxServer-Release"
}
```

### 🧠 Used for:

* Injecting `-buildProfile ...` in Unity 6+
* Ensures correct config for client vs server, debug vs release

---

## 🧮 `build-targets.json`

Specifies OS requirements and minimum allowed build types per platform.

```json
"StandaloneOSX": {
  "os": "macos-latest",
  "minimumBuildType": "preview"
}
```

### 🧠 Used for:

* Validating inputs
* Determining runner matrix (e.g., macOS for iOS, Linux for Android)

---

## ⚙️ `defaults.json`

Global fallback settings, including:

* Unity version
* Default build & deploy targets
* CI behavior flags

```json
"pipeline": {
  "quietMode": false,
  "excludeUnityTests": false,
  "forceCombineArtifacts": false
}
```

### 🧠 Used for:

* Resolving values when not passed as workflow inputs or repo vars
* Controlling test skipping, Git LFS usage, etc.

---

## 🚀 `deploy-targets.json`

Defines all supported **deployment destinations**, required OS runners, and artifact requirements.

```json
"firebase": {
  "os": "ubuntu-latest",
  "requiresCombinedArtifact": true,
  "minimumBuildType": "release",
  "compatibleBuildTargets": ["WebGL"]
}
```

### 🧠 Used for:

* Filtering deploy targets by compatibility
* Assigning correct runners to deploy jobs
* Determining if combined artifacts are required

---

## 📌 Tips

* The `defaults.json` config can be overridden at runtime using workflow inputs or repo variables.
* New targets or platforms can be added by editing the relevant config.
* CI will skip incompatible targets based on `minimumBuildType`, `os`, or other criteria.
