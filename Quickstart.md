## 🚀 Overview

This system is split into **five main stages**:

| Stage               | Purpose                                                      |
|---------------------|-------------------------------------------------------------|
| **Dispatcher**      | Entry point for triggering builds, from manual or auto triggers |
| **CI/CD Pipeline**  | Main workflow that handles test, build, release, deploy, notify |
| **Redeployer**      | Redeploy artifacts from an existing GitHub Release            |
| **Step Workflows**  | Modular `workflow_call` templates for each stage             |

## 🚀 Getting Started

1️⃣ Make sure your Unity project is in a GitHub repository<br/>
2️⃣ Copy the required GitHub Actions workflows from the [CICD_Workflows folder](https://github.com/Avalin/Unity-CI-Templates/tree/main/CICD_Workflows)<br/>
2️⃣ Add it to your repository at path: **.github** → **workflows** (create folders if they're missing)<br/>
3️⃣ Configure the needed secrets and variables<br/>
4️⃣ Review the wiki pages here to understand the versioning, deployment, and customization options<br/>