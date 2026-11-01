# Linked Parts

When you put a part into an assembly with **Insert Part** (from the [Parts Library](Parts-Library)) or **Insert Design**, the assembly **links** to the part's file. It also keeps a copy, so the assembly still opens if the file can't be found.

## When a linked part changes

While an assembly is open, SolidCraft checks its linked parts every couple of seconds, and again whenever you switch designs. What happens next depends on where the part lives:

| The part is… | What happens |
|---|---|
| A **project part** (your own design, outside the Parts Library folders) | The new version comes into the assembly by itself, as one step that **Undo** takes back. The status line names the parts that updated. |
| A **library part** (inside one of your Parts Library folders) | Nothing changes until you choose. An **Update available** card lists the part, with **Update** and **Not Now**. |

The idea: your own parts should always show your latest work, but a vendor's new revision or a change to a standard part should never sneak into a finished design.

**Not Now** leaves the part until its file changes again. Nothing updates while a dialog, sketch or tool is open; it waits.

## Turning it off

**Preferences ▸ Design ▸ Update changed linked parts automatically**. Off, every changed part waits for **Update**, and **Update Links** still brings everything in at once.

## Opening a linked part

Right-click it ▸ **Open Linked Design** opens the part in its own tab. Change it, **Save**, and switch back to the assembly to see it update.

## Older links

A part linked by an older build has no record of the file it was read from, so changes aren't noticed until it has been updated once. Press **Update Links** once in an older assembly to start watching its parts.
