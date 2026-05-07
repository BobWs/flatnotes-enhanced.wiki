# 🏷️ Tags System

Flatnotes-Enhanced features a powerful tag system with nested hierarchy and custom color customization. Tags let you organize notes thematically across folder boundaries—great for cross-referencing projects, topics, and concepts.

## Quick Start

### Adding Tags to Notes

Tags are added directly in your note content using the hashtag (`#`) syntax:

```markdown
# Project Update

This is my Q4 project report.

#work #projects/q4 #completed
```

You can add tags:
- **Inline in text**: Anywhere in your note (beginning, middle, or end)
- **Multiple tags**: Separate by spaces: `#work #important #urgent`
- **Nested tags**: Use forward slashes: `#projects/infrastructure/server-migration`

### Viewing Tags

- Click the **Tag icon** (or press `Ctrl+Alt+T`) in the top navigation to open the tag sidebar
- The sidebar shows all tags organized hierarchically
- Tag counts appear next to each tag
- Tags in the editor appear as **colored chips** with nested path display

---

## Understanding the Tag Structure

### What Are Nested Tags?

Nested tags use forward slashes (`/`) to create a hierarchical relationship:

```
#work/
  ├── projects/
  │   ├── infrastructure/
  │   │   └── server-migration
  │   └── frontend
  ├── meetings
  └── notes/

#personal/
  ├── health
  ├── finance
  └── learning/
      ├── languages
      └── courses
```

When you write `#projects/infrastructure/server-migration`, you're creating:
- Parent: `projects`
- Child: `infrastructure`
- Grandchild: `server-migration`

### Tag Paths vs Display Names

- **Full path**: `projects/infrastructure/server-migration` (the complete tag)
- **Display name**: `server-migration` (the last part shown in the editor)
- **Breadcrumb**: `projects › infrastructure › server-migration` (shown in sidebar and previews)

---

## Managing Tags in the Sidebar

### Expand & Collapse

- Click the **chevron (>)** next to any tag to expand and see subtags
- When expanded, you see:
  - Nested tags (children)
  - Count of notes with that exact tag (not including children)
- A tag counts only its direct notes, not notes tagged with child tags

### Expand All / Collapse All

Click the **expand all icon** in the sidebar header to:
- First click: Expand all tags and show the complete hierarchy
- Second click: Collapse back to showing only top-level tags

### Filter Tags

Use the **search box** at the top of the sidebar to find tags:
1. Type part of a tag name
2. The list narrows to matching tags (searches the full path)
3. Matching parent tags expand automatically so you can see context
4. Click the **X** button to clear the filter

### Refresh

Click the **refresh icon** to reload the tag list from disk. Useful if:
- Tags were added/modified externally
- You want to see the latest tag counts
- The sidebar is out of sync with the backend

---

## Selecting & Filtering by Tags

### Click a Tag to Filter

1. Click any tag in the sidebar to filter notes by that tag
2. The tag background changes to your configured color
3. An "Active filters" indicator shows how many tags are selected
4. The search view updates to show only notes with that tag

### Click a Selected Tag to Deselect

1. Click the currently active tag again to deselect it
2. The background returns to normal
3. The filter is cleared and all notes reappear

### Clear All Filters

Click **"Clear all"** in the "Active filters" indicator to remove all selected tags at once.

### How Nested Tag Selection Works

When you click a parent tag like `#projects`:
- You get notes tagged with exactly `#projects`
- You also get notes tagged with any child: `#projects/q4`, `#projects/archive`, etc.
- This is called a "wildcard prefix" search

Example:
```
Notes tagged #projects → shown
Notes tagged #projects/q4 → shown ✓
Notes tagged #projects/q4/completed → shown ✓
Notes tagged #other → NOT shown
```

---

## Tag Colors

### Default Colors (Auto-generated)

Every tag gets a unique color automatically based on its name:
- Uses a deterministic hash function (so the same tag always gets the same color)
- Special case: `#pin` always gets **orange** (reserved for bookmarks)
- Colors work in both light and dark modes

### Custom Tag Colors

You can override the auto-generated color for any tag:

1. Go to **Settings** → **Tags tab**
2. Scroll to **"Per-tag color overrides"** section
3. Click **"Add row"** button
4. Enter the tag name (with parent/child hierarchy if nested)
5. Click the color picker to choose your color
6. Your custom color applies immediately in the sidebar and editor

#### Customizing Nested Tags

To customize a nested tag like `#projects/infrastructure`:

1. In the "Add row" section, there are two input fields:
   - **Parent field**: `projects`
   - **Child field**: `infrastructure`
2. Enter both parts and the system builds the full path: `projects/infrastructure`
3. Your custom color applies only to this exact tag (not its children)

#### Enabling/Disabling Custom Colors

- **Toggle at the top**: "Enable custom tag colors" checkbox
  - When ON: Custom colors override auto-generated colors
  - When OFF: All tags revert to auto-generated colors (but your custom settings are saved)

#### Example Color Setup

```
Global enable: ON

Per-tag overrides:
  #work      → #0084FF (blue)
  #personal  → #28A745 (green)
  #projects  → #6F42C1 (purple)
  #urgent    → #DC3545 (red)
```

Now in your notes:
- `#work` always appears in blue
- `#urgent` always appears in red
- Child tags like `#work/projects` inherit the parent color styling

---

## Special Tags

### #pin (Bookmarks)

The `#pin` tag is reserved for bookmarking important notes:

- **Always orange** (can't be customized)
- Click the **Bookmarks** page link to see all pinned notes
- Add `#pin` to any note to bookmark it instantly
- Often used with: `#important`, `#favorite`, `#quick-reference`

Example:
```markdown
# My Daily Dashboard

Dashboard of critical info I check every morning.

#pin #important #daily
```

### #archived

Automatically added when you archive a note:

- Added by the system (you don't need to type it)
- Used internally to identify archived notes
- See [Note Management](Note-Management) for archiving details

---

## Tag Best Practices

### Naming Conventions

**Use lowercase, hyphens, underscores:**
```
✅ #project-alpha
✅ #team_meetings
✅ #client_2024
❌ #Project Alpha (spaces not allowed)
❌ #Client 2024 (spaces not allowed)
```

**Keep names short and meaningful:**
```
✅ #projects/infrastructure
✅ #finance/receipts
❌ #this-is-a-very-long-and-descriptive-tag-name
```

### Choosing Between Folders & Tags

| Use Folders for… | Use Tags for… |
|---|---|
| Hierarchical file organization | Thematic categorization |
| Notes that belong in ONE location | Notes that fit MULTIPLE categories |
| Sequential/time-based structure | Cross-cutting concerns |
| Example: `Work/Projects/Q4` | Example: `#work #projects #q4` |

**Best practice**: Use both!
- **Folders**: Organize by context (Work, Personal, Projects)
- **Tags**: Cross-reference themes (`#urgent`, `#client-name`, `#needs-review`)

### Designing Your Tag Hierarchy

**Flat structure** (simple):
```
#work #personal #health #finance
#urgent #important #review
#client-a #client-b
```

**Nested structure** (more organized):
```
#projects/website #projects/api #projects/mobile
#clients/acme #clients/widgets #clients/sprockets
#learn/python #learn/javascript #learn/golang
```

**Hybrid** (recommended):
```
#work #personal
  work/projects work/meetings work/clients
  personal/health personal/finance personal/hobbies
```

### Tag Naming Strategies

**By Priority:**
```
#priority/critical
#priority/high
#priority/medium
#priority/low
```

**By Status:**
```
#status/backlog
#status/in-progress
#status/review
#status/completed
```

**By Client:**
```
#client/acme
#client/widgets
#client/sprockets
```

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+Alt+T` | Toggle tag sidebar (mutually exclusive with folder sidebar) |
| Search mode | Click a tag to filter; click again to deselect |

---

## Troubleshooting

### Tags Not Showing in Sidebar

**Problem**: You added `#tag` to notes but don't see it in the sidebar

**Solutions**:
- **Refresh the sidebar** - Click the refresh icon to reload
- **Save the note** - Make sure you've saved your note (auto-save may be delayed)
- **Check tag syntax** - Use lowercase, hyphens instead of spaces: `#my-tag` not `#My Tag`
- **Reload the page** - Full refresh may help sync the backend

### Tag Color Not Changing

**Problem**: Custom color set but tag still shows old color

**Solutions**:
- **Verify custom colors are enabled** - Check the "Enable custom tag colors" toggle at the top
- **Check the tag name** - Must match exactly (lowercase, full path for nested: `#work/projects`)
- **Clear browser cache** - Colors are cached; try a hard refresh (`Ctrl+Shift+R`)
- **Save settings** - Make sure you clicked "Save" after adding the color row

### Can't Add Tags with Special Characters

**Problem**: Tag won't save with certain characters

**Valid characters**:
- Lowercase letters: ✅ `a-z`
- Numbers: ✅ `0-9`
- Hyphens & underscores: ✅ `my-tag`, `my_tag`
- Forward slashes (for nesting): ✅ `parent/child`

**Invalid characters** ❌:
- Spaces: `my tag` (use hyphens: `my-tag`)
- Uppercase: `MyTag` (auto-converted to lowercase)
- Special chars: `my@tag`, `my#tag`, `my!tag`

### Nested Tags Not Grouping Correctly

**Problem**: Child tags appear at top level instead of under parent

**Solution**: Ensure consistent naming:
```
❌ Wrong (inconsistent):
#projects
#project/website

✅ Right (consistent):
#projects
#projects/website
```

The system builds hierarchy based on exact path matches.

---

## Limitations & Roadmap

- **Bulk tag operations**: Can't rename or move multiple tags at once
- **Tag limits**: No hard limit, but performance may degrade with 1000+ unique tags
- **Tag autocomplete**: Planned for next release

---

## See Also

- [Folders & Organization](Folders-&-Organization) - File structure vs thematic tags
- [Search & Filtering](Search-&-Filtering) - Advanced tag filtering with boolean operators
- [Settings & Customization](Settings-&-Customization) - Customizing tag colors and appearance
- [Note Management](Note-Management) - Using special tags like `#pin` and `#archived`