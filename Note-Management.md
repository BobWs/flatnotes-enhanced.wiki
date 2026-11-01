# 🗑️ Note Management

Flatnotes-Enhanced provides multiple ways to organize, preserve, and manage your notes across their lifecycle. Whether you're temporarily hiding notes, archiving long-term content, bookmarking favorites, or reusing templates, you have full control over your note collection.

## Overview

Flatnotes-Enhanced offers four note management systems:

| System | Purpose | Access | Recovery |
|--------|---------|--------|----------|
| **Trash** | Temporarily hide unwanted notes | Trash page | Full restoration |
| **Archive** | Long-term storage for completed work | Archive page | Full restoration |
| **Bookmarks** | Quick access to important notes | Bookmarks page | Immediate access |
| **Templates** | Reusable note templates | Templates page | Create new notes |

---

## 🗑️ Trash (Soft Delete)

Trash provides a safety net for deleted notes—nothing is permanently gone until you explicitly empty trash.

### Moving Notes to Trash

**Method 1: Single Note**
1. Open any note
2. Click the **trash/delete icon** in the toolbar
3. The note moves to trash and disappears from your regular views

**Method 2: Bulk Delete (from Folders Sidebar)**
1. Open the folder sidebar
2. Click the **checkbox icon** to enter selection mode
3. Check notes you want to delete
4. Click the **trash icon** that appears
5. Confirm in the dialog
6. All selected notes move to trash

**Method 3: From Bookmarks Page**
1. Go to **Bookmarks** page
2. Find the note you want to delete
3. Click the red **delete icon**
4. Confirm the action
5. Note moves to trash

### Viewing Trash

1. Click **Trash** in the main navigation menu (or in the menu dropdown)
2. The Trash page shows all soft-deleted notes
3. Notes are sorted by last modified date (newest first)
4. Shows note name, folder path, and deletion timestamp

### Restoring from Trash

**Restore Single Note:**
1. Go to **Trash** page
2. Find the note you want to restore
3. Click the **Restore** button
4. The note moves back to its original location
5. A success toast confirms the restoration

**Example:**
```
Trashed note: _trash/work/report
Restored to: work/report
```

### Permanently Deleting from Trash

> [!WARNING]
> **Warning**: This action cannot be undone!

**Delete One Note:**
1. Go to **Trash** page
2. Find the note
3. Click the red **Delete** button
4. Confirm in the dialog: "Permanently delete? This cannot be undone."
5. The note is permanently removed from Flatnotes-Enhanced

**Empty All Trash:**
1. Go to **Trash** page
2. Click **"Empty Trash"** button (top right, if trash has notes)
3. Confirm the dialog
4. All notes in trash are permanently deleted at once

### Special Behavior

- **Hidden from search**: Notes in trash don't appear in regular searches (unless you specifically filter for them)
- **Original folder preserved**: When restored, notes return to their original folder location
- **Folder structure maintained**: If the original folder no longer exists, it's recreated on restore
- **Multiple backups**: Each soft-deleted note is a separate entry—you can have multiple trashed notes with the same name from different times

---

## 📚 Archive (Long-term Storage)

Archive is for completed work, old projects, or notes you want to keep but don't need regular access to.

### Moving Notes to Archive

1. Open any note
2. Click the **archive icon** in the toolbar
3. The note moves to the `_archive` folder
4. System automatically adds `#archived` tag (visible in the note, but hidden from tag sidebar)
5. Note disappears from regular searches

**Example:**
```
Original location: work/projects/q4-report
Archived to: _archive/work/projects/q4-report
Tags added: #archived
```

### Viewing Archive

1. Click **Archive** in the main navigation menu
2. The Archive page shows all archived notes
3. Similar to Trash—displays name, folder, and date
4. Click any note to preview it
5. All archived notes are readable but protected from accidental changes

### Restoring from Archive

1. Go to **Archive** page
2. Find the note you want to restore
3. Click the **Restore** button
4. Confirm in the dialog
5. The note moves back to its original location
6. The `#archived` tag is automatically removed
7. Note reappears in regular searches

### Permanently Deleting from Archive

> [!WARNING]
> **Warning**: Cannot be undone!

**Delete One Note:**
1. Go to **Archive** page
2. Click the red **Delete** button
3. Confirm the dialog
4. Note is permanently deleted

**Empty All Archive:**
1. Go to **Archive** page
2. Click **"Empty Archive"** button (if archive has notes)
3. Confirm the dialog
4. All archived notes are permanently deleted

### When to Use Archive vs Trash

| Use Archive for… | Use Trash for… |
|---|---|
| Projects marked as complete | Experimental drafts |
| Old quarterly reports | Notes you're unsure about |
| Finished client work | Notes to decide on later |
| Historical records | Quick cleanup |

---

## 📌 Bookmarks (Pinned Notes)

Bookmarks let you pin important notes for quick access. Bookmarked notes appear on their own dedicated page and in the main menu.

### Creating Bookmarks

**Method 1: Add #pin Tag**
1. Open any note
2. Add `#pin` tag to the note (anywhere in content)
3. Save the note
4. Note instantly appears in Bookmarks

**Method 2: From Bookmarks Page**
1. Technically you bookmark by tagging with `#pin`
2. But the Bookmarks page shows all pinned notes
3. Edit a note and add `#pin` to bookmark it

### Viewing Bookmarks

**From Main Menu:**
1. Click the **bookmark icon** in the top navigation (looks like a bookmark)
2. Direct shortcut to your pinned notes

**Or go to Bookmarks Page:**
1. Click **Bookmarks** in the main navigation menu
2. Shows all notes tagged with `#pin`
3. Each bookmark displays:
   - Note name
   - Folder path
   - Last modified date
4. Sort order: By last modified (newest first)

### Managing Bookmarks

**On Bookmarks Page, each note has:**

- **Edit button** - Opens the note in edit mode
- **Unpin button** - Removes the `#pin` tag (note still exists, just no longer pinned)
- **Delete button** - Moves note to trash

**Example Workflow:**
```
1. Working on important client project
2. Add #pin tag to critical notes
3. Notes appear in Bookmarks page
4. Quick reference for team meetings
5. After project ends, click Unpin
6. Notes remain safe, just not pinned
```

### The #pin Tag

- **Always orange** - Can't be customized (reserved color)
- **Auto-grouped** - All pinned notes show in one place
- **Combinable** - Use with other tags: `#pin #urgent #client-acme`
- **Wildcard searching** - Clicking `#pin` in tag sidebar shows all pinned notes

### Bookmark Count

- The main menu shows a badge with how many notes are pinned
- Useful for quickly seeing how many active bookmarks you have
- Count updates automatically when you pin/unpin

---

## 📋 Templates (Reusable Note Patterns)

Templates are pre-built notes stored in the `_templates` folder that you can use as starting points for new notes.

### Creating Templates

1. **Create a note with your template content**
   - Go to New Note and write your template structure
   - Include placeholder text, formatting, headings, etc.
2. **Move it to the _templates folder**
   - Use the folder sidebar to move the note to `_templates`
   - Or manually type the path: `_templates/Meeting Notes`
3. **Access via Templates page**
   - Go to **Templates** page
   - Your new template appears in the list

**Example Templates:**

```
_templates/Weekly Meeting
_templates/Project Proposal
_templates/Daily Standup
_templates/Bug Report
_templates/Decision Log
```

### Using Templates

**Method 1: From Templates Page**
1. Go to **Templates** page
2. Find the template you want
3. Click the **"Edit"** button (or template title)
4. A new note is created with the template content
5. Name and edit your new note
6. Save normally

**Method 2: From New Note Modal**
1. Click **"New Note"** button in top navigation
2. A modal appears showing available templates (if any)
3. Click a template to create from it
4. Edit and save the new note

**Method 3: Via Navigation**
1. Click **All Notes** → templates section (if setup in workflow)
2. Or use the New Note modal

### Example Template Workflow

```
Template: _templates/Project Proposal

Content:
---
# Project Proposal: [Project Name]

## Overview
[Brief description]

## Goals
- Goal 1
- Goal 2
- Goal 3

## Timeline
Start: [Date]
End: [Date]

## Resources Required
- [Resource 1]

## Status
#status/planning #project #proposal
---

When you create from this template:
1. New note created with all the structure
2. You fill in [bracketed placeholders]
3. Update tags as needed
4. Save as "Q1 Infrastructure Overhaul"
5. Original template remains unchanged
```

### Managing Templates

**Edit a Template:**
1. Go to **Templates** page
2. Click the **Edit** button next to the template name
3. Opens the template note in edit mode
4. Make changes to the template
5. Save
6. Changes apply only to the template, not to notes already created from it

**Delete a Template:**
1. Go to **Templates** page
2. Click the red **Delete** button
3. Confirm deletion
4. Template is removed from `_templates` folder
5. Notes already created from this template are unaffected

**Viewing Template Metadata:**
- Last modified date shown on Templates page
- Date updates when you edit the template
- Sorted by most recently modified (first)

### Best Practices for Templates

**Organize by Category:**
```
_templates/work/meeting-notes
_templates/work/project-kickoff
_templates/personal/habit-tracker
_templates/personal/book-review
```

**Include Common Sections:**
```markdown
# Template: Sprint Planning

## Team Members
[Names]

## Sprint Goals
- [ ] Goal 1
- [ ] Goal 2

## Backlog Items
| Priority | Item | Owner |
|----------|------|-------|

## Tags
#sprint #planning #team
```

**Use Clear Naming:**
```
✅ _templates/daily-standup
✅ _templates/bug-report
✅ _templates/research-notes

❌ _templates/stuff
❌ _templates/template1
```

**Include Helpful Placeholders:**
```
✅ [Date], [Your Name], [Project Name]
❌ Actual dates/names baked into template
```

---

## Advanced Note Management

### Combining Systems

**Example: Complete Workflow**

```
1. Create new client project
   - Start from template: _templates/client-project
   - Name it: "Client Proposal: Acme Corp"
   - Add tags: #projects #client-acme #status/planning

2. Work on it actively
   - Pin it for quick access: add #pin tag
   - Appears in Bookmarks page
   - Update as project progresses

3. Project completes
   - Remove #pin tag (unpin from bookmarks)
   - Archive the project: archive button
   - Note moves to _archive/projects/client-acme
   - #archived tag added automatically

4. Later, need to reference it
   - Go to Archive page
   - Find old project
   - Restore if needed
   - Or view directly from archive
```

### Bulk Operations

**Move Multiple Notes to Archive:**
1. Select multiple notes (via folder sidebar selection mode)
2. Move to a special folder like `_archive-inbox`
3. Or archive them one by one

**Clean Up Workspace:**
1. Go to Trash page
2. Check which notes are truly no longer needed
3. Either restore important ones or empty trash
4. Keep workspace clean and focused

---

## Keyboard Shortcuts

Currently, note management uses button clicks. **Planned shortcuts:**

- `Ctrl+Delete` - Move to trash
- `Ctrl+Shift+A` - Archive note
- `Ctrl+P` - Toggle bookmark/pin

---

## Troubleshooting

### "I Can't Find a Deleted Note"

**Solution:**
1. Go to **Trash** page
2. Use Ctrl+F to search page for note name
3. If not in trash, check **Archive** (may have been archived instead)
4. If truly gone, check if note was permanently deleted (can't be recovered)

### "Template Doesn't Appear in New Note Modal"

**Problem**: Template created but doesn't show in the New Note template list

**Solutions**:
- Make sure note is in `_templates` folder (exact path: `_templates/NoteName`)
- Refresh the Templates page
- Reload the browser page
- Check that the folder name is exactly `_templates` (case-sensitive)

### "I Accidentally Archived a Note"

**Solution:**
1. Go to **Archive** page
2. Find the note
3. Click **Restore**
4. Note returns to its original location

### "Restored Note Is in Wrong Location"

**Problem**: Note restored but not where you expected

**Reason**: Flatnotes-Enhanced restores to the **original location** before archiving

**Solution**:
1. Restore the note
2. Use folder sidebar to move it to the correct location
3. Drag-and-drop or use the move function

---

## Limitations & Roadmap

- **Auto-delete trash**: Not yet available (planned: auto-delete after N days)
- **Archive organization**: Can't create sub-archives manually (use folder structure)
- **Template variants**: No built-in templating engine (use placeholders instead)
- **Bulk archive**: Coming soon (archive multiple notes at once)
- **Scheduled deletion**: Planned feature

---

## See Also

- [Folders & Organization](Folders-&-Organization) - Managing note locations
- [Tags System](Tags-System) - Using #pin, #archived, and other tags
- [Bookmarks Feature](Tags-System#pinning) - In-depth bookmark management
- [Search & Filtering](Search-&-Filtering) - Finding archived/trashed notes