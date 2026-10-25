# 🔍 Search & Filtering

Flatnotes-Enhanced has powerful search capabilities powered by the Whoosh full-text search engine. This guide covers what actually works in the system.

---

## 📖 Opening Search

There are multiple ways to search:

| Method | Action |
|--------|--------|
| **Keyboard shortcut** | Press `/` from any page |
| **Search icon** | Click the magnifying glass in the navigation bar |
| **Search box** | Click the search field on the home page |

The search modal opens and displays a search input field.

---

## 🔎 Basic Search

Type any word or phrase to search through all notes:

| Query | Returns |
|-------|---------|
| `project` | Notes containing "project" in title or content |
| `python tutorial` | Notes containing both "python" AND "tutorial" |
| `*` | All notes (literal asterisk) |

**Search looks in:**
- Note titles (weighted higher—titles rank higher than content)
- Note content (body text)
- Note tags (unless your query includes quotes)

### Substring Search Toggle

An opt-in preference (Settings → Preferences) enables automatic substring matching:

- When ON: search terms are wrapped with wildcards (e.g. `alph` → `*alph*`).
- Works with tags, folders, saved searches, boolean operators, and quoted phrases.
- Preserves existing wildcards (`*`, `?`) and `tags:` prefixes.
- When OFF (default): exact-match behaviour.

> **Note:** Saved searches store the exact query string; they are not affected by the toggle.

---

## 🏷️ Tag Filtering

Search for notes with specific tags using the `tags:` prefix.

### Tag Search Syntax

```
tags:work          → Notes with #work tag (including #work/anything)
tags:urgent        → Notes with #urgent tag
tags:project/q4    → Notes with #project/q4 tag (including nested children)
```

### Nested Tag Matching

The `tags:` filter uses **prefix matching** with wildcard behavior:

```
If you have these tags:
  #projects/website
  #projects/api
  #projects/mobile

Query: tags:projects
Result: Shows ALL notes with ANY tag starting with #projects/
(i.e., #projects/website, #projects/api, #projects/mobile)
```

This is useful for finding all notes with a parent tag and all its children.

### Tag Filter Examples

```
tags:work                → #work, #work/projects, #work/meetings all match
tags:archived            → Only #archived tag
tags:client/acme         → #client/acme and #client/acme/invoices match
```

---

## Boolean Operators

Whoosh supports standard boolean operators for combining search terms:

### AND (explicit or implicit)

```
python AND tutorial
python tutorial         (these mean the same thing)
```

Returns notes containing **both** "python" **and** "tutorial".

### OR

```
python OR javascript
```

Returns notes containing **either** "python" **or** "javascript" (or both).

### NOT

```
project NOT archived
```

Returns notes containing "project" but **not** "archived".

### Combining Operators

```
(python OR javascript) AND tutorial
```

Returns notes with ("python" or "javascript") **and** "tutorial".

### Practical Examples

```
work AND deadline          → Notes about work with a deadline
meeting NOT scheduled      → Meeting notes that aren't scheduled
bug AND (urgent OR critical) → Urgent or critical bugs
```

---

## Advanced Search Features

### Phrase Search

Enclose multiple words in quotes to search for exact phrases:

```
"meeting notes"    → Exact phrase "meeting notes" (not "notes about meeting")
"project deadline" → Exact phrase only
```

⚠️ **Note**: When using quotes, tag fields are excluded from search (only title and content are searched).

### Combining Tag and Text Filters

```
tags:work python           → Notes with #work tag containing "python"
tags:urgent AND deadline   → Notes with #urgent tag AND containing "deadline"
tags:project OR sprint     → Notes with #project tag OR containing "sprint"
```

---

## Sorting Results

Click the sort dropdown in the search results to change how notes are ordered:

| Sort Option | Order |
|---|---|
| **Relevance** | Highest match score first (default) |
| **Title A–Z** | Alphabetical by note title |
| **Last modified** | Most recently updated first |

---

## Sort Order

Toggle between ascending and descending order:

| Order | Behavior |
|---|---|
| **Descending** | Default (highest to lowest) |
| **Ascending** | Lowest to highest |

---

## Search Results Display

Each search result shows:

- **Note title** - Highlighted if the search term appears in the title
- **Last modified date** - When the note was last edited
- **Content snippet** - Context around where your search term appears in the content
- **Matched tags** - Tags that matched your search (if searching for tags)

Click any result to open the note.

---

## Excluding Archive & Trash

By default, search **excludes** archived and trashed notes.

To include them in your search:

**Include archived notes:**
- This happens automatically when accessing the Archive page
- Use the Archive page link to browse archived notes

**Include trashed notes:**
- This happens automatically when accessing the Trash page  
- Use the Trash page link to browse trashed notes

**In regular search:** Archived and trashed notes are hidden from results.

---

## Search Limitations & Reality Check

Here's what **doesn't** work (based on the actual code):

| ❌ Doesn't Work | Reason |
|---|---|
| Path/folder search | No `folder:` prefix implemented |
| Date range search | No date range syntax supported |
| Fuzzy search | No approximate matching |
| Wildcards in middle of words | Only literal matching and stemming |
| Regex search | Not supported |
| AND/OR operators in tag filters | `tags:work AND tags:urgent` won't work as expected |

---

## Search Best Practices

### Effective Searches

✅ **Do this:**
- Use simple terms: `meeting` not `meeting-discussion-notes`
- Use tag filters for consistent results: `tags:urgent`
- Use boolean operators for complex queries: `python AND (tutorial OR guide)`
- Search for what's actually in your notes

### Ineffective Searches

❌ **Avoid this:**
- Searching for short words that appear everywhere: `the`, `a`, `it`
- Expecting folder filtering (use folder sidebar instead)
- Complex regex patterns (not supported)
- Unusual capitalization (search is case-insensitive)

---

## Example Searches

### Work-Related

```
tags:work                       → All work notes
tags:work python                → Work notes about Python
tags:client/acme deadline       → Acme client notes mentioning deadline
project AND (urgent OR critical) → Urgent/critical projects
```

### Personal

```
tags:personal finance           → Personal finance notes
health AND doctor               → Health notes mentioning doctor
tags:learn/python               → Python learning notes
```

### Finding Specific Content

```
password                        → Find password-related notes
todo AND NOT completed          → Incomplete TODOs
"Q4 2024"                       → Exact phrase match
```

### Cleanup & Organization

```
tags:review                     → Notes marked for review
draft                           → Draft notes
template                        → Template notes (usually in _templates folder)
```

---

## Keyboard Navigation

Once search results appear, you can use keyboard navigation:

- **Arrow keys** - Move between results (if supported by browser)
- **Enter** - Open the selected result
- **Escape** - Close the search modal

---

## Search Performance

- **Instant search** - Results update as you type
- **All notes searched** - Even if you have 1000+ notes
- **No limit** - All matching results are shown (within browser memory)

---

## Troubleshooting Search

### No Results Found

**Problem:** Search returns nothing

**Solutions:**
- Check spelling and capitalization (search is case-insensitive, but spelling matters)
- Try searching for part of the word: `project` not `projects` (stemming helps)
- Use simpler terms: `work` instead of `work-related-stuff`
- Use tag search: `tags:work` instead of searching for the word "work"

### Too Many Results

**Problem:** Search returns hundreds of notes

**Solutions:**
- Use boolean operators to narrow down: `AND`, `NOT`
- Use tag filters: `tags:work AND urgent`
- Use phrase search for exact matches: `"exact phrase"`
- Use the sort options to find most relevant

### Tags Not Showing in Results

**Problem:** Searched for tags but results don't show tag matches

**Note:** Tag results only show if you use the `tags:` prefix explicitly. Typing a tag name without `tags:` prefix searches for it as regular text.

**Solution:**
- Use `tags:your-tag-name` syntax
- Or use the tag sidebar instead of search

---

## Tips for Better Searching

1. **Use the tag sidebar** for browsing by tag (easier than tag: syntax)
2. **Use the folder sidebar** for browsing by folder
3. **Use tag: search** when combining tags with text: `tags:urgent project`
4. **Use NOT operator** to exclude unwanted results: `meeting NOT scheduled`
5. **Combine searches** - Search first, then click folder/tag sidebar to further filter

---

## See Also

- [Home Page & Navigation](Home-Page-&-Navigation) - Opening search with keyboard shortcut
- [Folders & Organization](Folders-&-Organization) - Organizing by folder
- [Tags System](Tags-System) - Understanding tag structure
- [Note Management](Note-Management) - Finding archived/trashed notes