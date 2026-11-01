# Parts Library

A parts library is an ordinary folder of parts: on your computer, a shared drive, or a synced folder such as iCloud Drive or Google Drive. Its sub-folders are the categories:

```
ROV PARTS/
  THRUSTERS/
    BLUE ROBOTICS/
      T200_THRUSTER/
        T200.STEP
        T200.solidcraft
  CAMERAS/
  SUBSEA CONNECTORS/
```

You can have several libraries: the team's standard parts, your own parts, vendor downloads.

## Open it

Press **Library** in the toolbar, on the **Insert** tab (Library group) or the **Assemble** tab (Components group).

## Add a library

1. Press **Add Library…** and pick the library's top folder.
2. SolidCraft remembers it. **Remove Library** takes it off the list (the files stay where they are).
3. **Refresh** reads the folders again after parts were added.

## Find a part

- The **tree** on the left lists all libraries and their folders, with how many parts each holds. Pick one to see only its parts.
- **Pictures** or **List** switches between thumbnails and a list with part numbers, folders and file types.
- Type in the **search** box. Every word must appear somewhere in the part's name, folders, part number or description. `t200 thruster` finds `T200_THRUSTER`.

When a folder holds one part in several formats (`T200.STEP`, `T200.IGS`, `T200.STL`), it's listed once, preferring the SolidCraft part, then STEP, then IGES. Meshes, drawings, PDFs and SolidWorks files aren't listed.

## Insert a part

Pick it and press **Insert Part**, or double-click it. The part is **linked**, not copied: when the library part changes later, your assembly can bring the change in. See [Linked Parts](Linked-Parts).

## STEP parts become SolidCraft parts

The first time you insert a STEP part, SolidCraft saves a SolidCraft part beside it with the same name (`T200.STEP` → `T200.solidcraft`) and links that. From then on the library lists the SolidCraft part, and the STEP stays as the vendor's original. The new part gets:

- its name and description from the name the library shows,
- a part number found in the file or folder name, such as `BR-102909`,
- its picture, so everyone sees a thumbnail,
- and, if the STEP came from a program with Y pointing up (SolidWorks), a quarter turn so it stands upright.

### Convert a whole category

Pick a folder in the tree and press **Convert N to SolidCraft Parts…**. It works through them one at a time while you keep working, and **Stop** ends it. Converting again carries on where it stopped. Large parts take a while, and files only in the cloud are downloaded, so try a small category first.

## Pictures

SolidCraft parts show the picture saved in them. A STEP part's picture is drawn on your computer the first time you see it. Files that iCloud or Google Drive keep only in the cloud show a download sign until you click them, so browsing never downloads the whole library.

## Part numbers and descriptions

**File ▸ Design Properties…** sets a part's part number, description and revision. They show in the library, are searchable, and go into the bill of materials of every assembly that uses the part.

## Keep projects and libraries together

Linked parts are found by their position relative to the assembly, so keep your libraries and projects inside one top folder and move or sync that folder as a whole. If you rename a library folder, **Relink Source (All Instances)…** points the parts at the new place.
