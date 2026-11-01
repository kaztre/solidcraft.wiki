# How Version Control Works

This page explains the thinking behind [Version Control](Version-Control): what SolidCraft actually stores, and why it's built this way.

## The big picture

Each **check-in** saves a snapshot of the folder: the parts you checked in as they are now, and every other part as it was in the previous version. Snapshots form a line, newest on top:

```mermaid
flowchart BT
    v1["Version 1<br/>First parts<br/>Rev A: Frame plate"] --> v2["Version 2<br/>Thicker frame plate"]
    v2 --> v3["Version 3<br/>Battery tube end caps<br/>named: Sea trial 2"]
    v3 --> v4["Version 4<br/>M6 holes<br/>Rev B: Frame plate"]
```

Nothing in the line is ever changed or deleted. Going back to an old version doesn't remove the newer ones: it adds a new version on top that happens to look like the old one. That's why a restore can always be undone.

## Under the hood it's git

SolidCraft stores versions in **git's format**, the system almost all software teams use, and the one GitHub is built on. We picked it because:

- It's proven and keeps every version safe with a fingerprint, so damage is detected rather than silently passed on.
- GitHub can host it, which gives us team sharing, access control and off-site backup without running our own server.
- Any git tool can read our history, so we're never locked in.

You never see any of this. SolidCraft has git built in (written in Rust as part of SolidCraft itself), so there's nothing to install, and the buttons use plain words instead of git's: *check in* rather than *commit*, *version* rather than *revision hash*.

## What is kept

**SolidCraft designs and STEP files only.** Everything else in the folder (STL meshes, IGES copies, drawings, PDFs, SolidWorks files) is ignored.

- A SolidCraft part is the source of truth for our own parts; a STEP file is the source for a vendor's part. Meshes and drawings can be made again from these.
- It keeps the history small. A library of a few gigabytes stays a few gigabytes, which matters once it's shared over the internet.

Each file's contents are stored once, however many versions contain it. A version that changes one part adds only that part.

## How SolidCraft notices changes

SolidCraft first looks at each file's size and date, which costs almost nothing. Only when those changed does it read the file and compare its fingerprint with the last version. That's why **My changes** is quick even for a big library.

A file that iCloud Drive keeps only in the cloud is never downloaded just to check it. It shows as changed when its size or date changed, and it's downloaded when you check it in.

## Where the history lives, and why not in your folder

The history is kept **on your computer, in SolidCraft's own data folder**, not inside the folder you're versioning (on a Mac: your Library ▸ Application Support ▸ SolidCraft ▸ versions).

That's deliberate. Folders synced by iCloud Drive, Google Drive or OneDrive are a common place for parts, and those services are known to damage git histories: they sync the history's thousands of small files one at a time, out of order, and sometimes keep two copies. Keeping the history outside means your synced folder is never touched by it.

The catch: until team sharing is built, the history is only on the computer that made it. If a folder already has its own git history (a `.git` folder from a git clone), SolidCraft uses that instead.

## Versions, revisions and names

| | What it is | Who decides | Example |
|---|---|---|---|
| **Version** | Every check-in | Automatic | "Thicker frame plate", by Sam, yesterday |
| **Revision** | A release of one part | You, when it goes to manufacture | Frame plate **Rev B** |
| **Name** | A label on the whole folder at one point | You, before a milestone | **v1.3**, **Sea trial 2** |

A revision is also written into the part's **Revision** property, so bills of materials show it. Revisions and names never move once given.

## Copies instead of branches (for now)

Sometimes you want a variant: a longer tube for the deep-water version. Today that's **Save as New Part…** from any version: a new, separate part whose history starts with "Copied from…". Use it in the assemblies that need it.

**Branches** (trying out an idea on a side line, then merging it back or throwing it away) are planned for later, once everyday check-in and sharing are settled.

## Why parts are checked out, not merged (team sharing)

Software teams often edit the same file at once and let git merge the edits. That works for text, where a line can be combined with another line. It doesn't work for CAD: two people changing the same part's features can't be combined safely, and one person's work would be lost.

So when sharing is built, a part you start editing is **checked out** to you automatically. Your teammates see it's yours and can't change it until you check it in. Different people can still work on different parts of one assembly at the same time. See [Team Sharing with GitHub](Team-Sharing-with-GitHub).

## How this fits with linked parts

[Linked parts](Linked-Parts) follow the same thinking:

- **Project parts** are work in progress, so an assembly always shows the latest saved version, including a teammate's after **Get Latest**.
- **Library parts** are released, standard parts, so an assembly stays on the version it was built with until you press **Update**.
