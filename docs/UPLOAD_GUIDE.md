# Publish to GitHub

This folder contains the complete standalone project. Publish this folder's **contents**, not the portfolio's other four projects, and not the ZIP itself.

## Recommended: GitHub CLI on your Windows computer

Open the extracted EvidenceLens-GitHub folder in VS Code. Open the PowerShell terminal. If Git and GitHub CLI are not installed, install them from their official sites (https://git-scm.com/ and https://cli.github.com/).

Authenticate yourself using the secure GitHub CLI flow; do not paste passwords or token secrets into public chat:

```powershell
gh auth login
gh auth status
```

Confirm the intended GitHub account is shown. Then run:

```powershell
git init -b main
git add .
git status --short
git commit -m "Build EvidenceLens RAG knowledge workspace"
gh repo create evidencelens-rag --public --source=. --remote=origin --push --description "Document-grounded RAG knowledge assistant with hybrid retrieval, source citations and evaluation."
```

If Git asks for a user identity, configure your own Git name and GitHub-associated email (or GitHub noreply address) locally. Do not commit sensitive email or API credentials unnecessarily. If the repository name is already taken in your own account, use the existing project only if you intentionally want to edit it; otherwise choose a new name. Do not force-push an existing unrelated repository.

Add the topics in REPO_METADATA.md from the GitHub repository's About panel. The README banner is embedded directly and the project overview PDF is linked. A software license is optional and separate from public visibility.

## Alternative: Git clone/push

Create an empty public repository called `evidencelens-rag` using https://github.com/new. Do not pre-initialize it with a README if pushing your existing local project. Then execute:

```powershell
git init -b main
git add .
git status --short
git commit -m "Build EvidenceLens RAG knowledge workspace"
git remote add origin https://github.com/YOUR_USERNAME/evidencelens-rag.git
git push -u origin main
```

Use your exact repository URL. Complete Git Credential Manager's GitHub sign-in prompt on your computer if asked.

Review the new repository's main branch, source tree, README cover and Actions tab. Pin it to your profile once you are comfortable explaining its architecture. Check README/VALIDATION.md for the distinction between actual tests and unverified external integrations.
