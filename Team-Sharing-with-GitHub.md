# Team Sharing with GitHub

> **Status: not built yet.** This page describes how team sharing will work and what to set up for it. Today, [Version Control](Version-Control) keeps versions on one computer. Nothing on this page needs doing until the feature arrives in a test release.

## How it will work

The team's library and projects live in a **private repository on GitHub**: only people you invite can see it. Each person keeps a copy on their own computer, and SolidCraft keeps the copies in step:

```mermaid
flowchart LR
    gh[("GitHub<br/>private ROV library")]
    a["Your computer"] -- "Check In" --> gh
    gh -- "Get Latest" --> a
    b["Sam's computer"] -- "Check In" --> gh
    gh -- "Get Latest" --> b
```

- **Get Latest** brings everyone's checked-in work to your computer. Project parts in your open assemblies update; library parts offer **Update**.
- **Check In** sends your changes to GitHub for everyone.
- **Check-out**: the moment you start editing a part, it's checked out to you. The Versions panel shows **Checked out by others** with who and since when, and their parts open read-only for you. Checking in releases it.
- **Take Over Check-Out…**: the library owner can take a part from someone who's away. That person's unsaved changes stay on their computer.
- **Working offline**: you can keep editing without a connection. When you're back online SolidCraft checks out what you changed. If someone else changed the same part meanwhile, you choose **Keep Mine as a New Part** or **Drop My Changes**.
- **Library parts** can only be changed by the library maintainers.

STEP files are stored with **Git LFS** (GitHub's large-file storage), which keeps big vendor files out of the everyday history and makes downloads faster.

## What the owner sets up (once)

These are the steps for whoever owns the library. They're all on github.com, in the browser.

1. **Make sure everyone has a GitHub account.** Accounts are free: [github.com/signup](https://github.com/signup).
2. **Register SolidCraft with your GitHub account**, so it can show the **Sign in with GitHub** button:
   1. GitHub ▸ your picture ▸ **Settings ▸ Developer settings ▸ OAuth Apps ▸ New OAuth App**.
   2. Name: *SolidCraft ROV*. Homepage URL and callback URL: `https://github.com/kaztre/solidcraft`.
   3. Tick **Enable Device Flow**, then **Register application**.
   4. Copy the **Client ID** and send it to whoever builds SolidCraft. It isn't a secret, and no client secret is needed.
3. **Create the library.** SolidCraft will do this for you: **Versions ▸ Create Team Library** makes the private repository on your account and uploads the library's SolidCraft parts and STEP files.
4. **Invite the team**: on github.com, the repository ▸ **Settings ▸ Collaborators ▸ Add people**. Each person accepts the email invitation.
5. **Check the storage allowance.** Git LFS has a storage and download allowance per account; see GitHub ▸ Settings ▸ **Billing and plans**. Keeping the library to SolidCraft parts and STEP files (no meshes or PDFs) keeps it small.

## What each teammate does (once)

1. In SolidCraft: **Versions ▸ Connect Team Library ▸ Sign in with GitHub**.
2. Your browser opens github.com/login/device. Sign in and type the code SolidCraft shows.
3. Pick the library. SolidCraft downloads it into **Documents ▸ SolidCraft**, not into iCloud or Google Drive (see [why](How-Version-Control-Works#where-the-history-lives-and-why-not-in-your-folder)). It also becomes a library in the [Parts Library](Parts-Library).

## Privacy

- The repository is **private**: only invited people can see the parts.
- This wiki, the test releases and bug reports are on our **public** fork, so never put confidential parts, customer names or screenshots of them here.
