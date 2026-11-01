# Version Control

SolidCraft keeps **versions** of the parts and assemblies in a folder. When a part is ready, you **check it in**; SolidCraft remembers exactly how it was, who checked it in, when, and what you said changed. You can look at any older version, put one back, and mark a part's **revisions** (Rev A, Rev B…) for drawings and bills of materials.

It works the same for a single part and for an assembly with its parts. It only needs buttons: nothing to install, no command line.

> **Status:** this works on your own computer and is in testing. Sharing versions with the team is the next step: see [Team Sharing with GitHub](Team-Sharing-with-GitHub). Why it works this way: [How Version Control Works](How-Version-Control-Works).

## Find it

Open a part or assembly, then click the **turn-back arrow** at the top right of the Browser panel (its tooltip says **Show Versions**). The panel switches to **Versions**; the same button switches back to the Browser.

At the top, choose what you're looking at:

- **This part** (or **This assembly**: the assembly plus the parts it uses from the same folder)
- **Whole folder**: everything in the folder

## 1. Start keeping versions of a folder

The first time, the panel says your design isn't in a folder that keeps versions.

- Press **Keep Versions of "folder name"** to use the design's own folder, or
- **Keep Versions of Another Folder…** to choose a bigger one, such as the project's or the library's top folder.

Every SolidCraft design and STEP file in that folder and all its sub-folders now has a history. Meshes (STL), drawings, PDFs and other files are left alone.

## 2. Check in

1. Work on your part and **Save** it. (If the design has unsaved changes, the panel says so and offers **Save**.)
2. **My changes** lists every part that differs from its last version, marked *new*, *changed* or *deleted*. Untick anything you don't want in this check-in.
3. Type what you changed in the box, for example "Thicker frame plate, M6 holes". This is what everyone sees in the history.
4. Press **Check In**.

The panel says who you're checking in as. **Change Name** sets the name the history shows.

A file that iCloud Drive keeps only in the cloud shows *in iCloud*. Checking it in downloads it first.

## 3. Release a revision

With a single part open, tick **Release as Rev B** (SolidCraft suggests the next letter) before you press **Check In**. This:

- marks this version as **Rev B** in the part's history, permanently, and
- writes *Rev B* into the part's **Revision** property (File ▸ Design Properties…), so every bill of materials that uses the part shows it.

To release an earlier version instead, click it in the history and press **Release … as Rev X…**.

## 4. Look back and go back

**History** lists the versions, newest first, with the message, who and when, plus any revisions and names. Click one to see which parts it changed, then:

| Button | What it does |
|---|---|
| **Open This Version** | Opens a copy of the part as it was, in a new tab, to look at or measure. Nothing in your folder changes. |
| **Restore … to This Version…** | Puts the part back as it was. It then shows in **My changes**: check it in to keep it. The newer versions stay in the history, so you can always undo a restore by restoring again. |
| **Save as New Part…** | Saves that version as a new part beside the original, for a variant you want to keep separately. Its history notes where it came from. |

In **This assembly** or **Whole folder** you also get:

| Button | What it does |
|---|---|
| **Restore Whole Folder to This Version…** | Puts every part back as it was at that point. Parts added since stay. |
| **Name This Version…** | Names the whole folder at that point, such as *v1.3* or *Sea trial 2*, so you can find it again. |

## Turn it off

**Preferences ▸ Design ▸ Show the Versions tab in the Browser** removes the button. Your history is kept.

## Good habits

- Check in when something is *done*, not every save: "Battery tube end caps 32 mm" is a useful history entry.
- One check-in per change you'd want to undo on its own.
- Release a revision when a part goes to manufacture or to a customer.
- Name the whole folder's version before a sea trial or a design review.
