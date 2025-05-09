# 🔗 Supported Platforms

This page lists the currently supported build and deploy targets in the **Unity-CI-Templates** pipeline.

> ✅ **Note:** Some deploy targets are fully tested, while others are available but still experimental.

---

## 🛠 Supported Build Targets

| Platform    | Status        | Notes                                  |
|-------------|---------------|----------------------------------------|
| WebGL       | ✅ Supported  | Fully tested, works with GitHub Pages, itch.io, Firebase |
| Android     | ✅ Supported  | Requires Android SDK setup             |
| iOS         | ✅ Supported  | Requires Apple Developer setup + TestFlight |
| macOS       | ✅ Supported  | Requires macOS runners (self-hosted or hosted) |
| Windows     | ✅ Supported  | Available, runs on hosted Windows runners |
| Linux       | ✅ Supported  | Available, runs on Ubuntu runners      |

---

## 🌍 Supported Deploy Targets

| Deploy Target     | Status        | Notes                                  |
|-------------------|---------------|----------------------------------------|
| GitHub Pages      | ✅ Tested     | For WebGL builds, deploys to `gh-pages` |
| itch.io           | ⚠ Experimental | Uses Butler CLI for uploads            |
| Firebase Hosting  | ⚠ Experimental | Requires Firebase token and project setup |
| AWS S3           | ⚠ Experimental | Requires AWS credentials + bucket      |
| Steam (SteamCMD)  | ⚠ Experimental | Needs Steam credentials + app setup    |
| App Center        | ⚠ Experimental | Requires App Center API token and app setup |
| TestFlight        | ⚠ Experimental | Requires Apple API key and private key |
| Custom Server (SCP/Rsync) | ✅ Supported  | Uploads to user-provided servers over SSH |

---

## 🚀 Adding New Platforms

If you want to add support for a new platform or deploy target:
1. Open a [discussion](https://github.com/avalin/unity-ci-templates/discussions) to suggest or propose it.
2. Check if there’s a community-contributed extension.
3. Fork the repo and try implementing it — contributions are welcome!

---

## 🏗 Requirements by Platform

| Platform         | Special Requirements                             |
|------------------|-------------------------------------------------|
| Android          | Set up Android SDK + configure signing if needed |
| iOS / TestFlight | macOS runner, Apple Developer account, API keys |
| Steam           | SteamCMD, valid Steam credentials, depot setup   |
| AWS S3          | AWS CLI, access key + secret key, target bucket  |
| itch.io         | Butler CLI, itch.io account + project name       |

---

> 💡 **Tip:** Always test deploy targets in a safe sandbox environment before pushing to production.

