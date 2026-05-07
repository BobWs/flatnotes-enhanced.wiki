# ⚙️ Settings & Customization

Flatnotes-Enhanced gives you complete control over the look and feel of your note-taking experience. The Settings page is organized into six tabs, each handling a specific aspect of customization: callouts, appearance, advanced styling, tags, task icons, and personal preferences.

## Accessing Settings

1. Click **Settings** in the main navigation menu (hamburger/gear icon)
2. Or navigate directly to the Settings page
3. Choose a tab at the top to customize that aspect
4. Changes are saved with the **Save** button for each section

---

## 📢 Callouts Tab

Callouts are highlighted blocks that draw attention to important information. They use Obsidian-style syntax and can be fully customized.

### What Are Callouts?

Callouts are special formatted boxes with custom icons and colors:

```markdown
> [!note]
> This is a note-type callout with an icon and custom color.

> [!warning]
> This is a warning — appears in the custom warning color.

> [!custom-type] Title
> Custom callout with your defined styling.
```

### Built-in Callout Types

Flatnotes-Enhanced comes with these pre-configured types:

| Type | Default Color | Icon | Description |
|------|---|---|---|
| `note` | Blue | Info circle | General information |
| `warning` | Orange | Warning triangle | Important warning |
| `danger` | Red | Exclamation | Critical alert |
| `info` | Cyan | Information | Additional details |
| `success` | Green | Checkmark | Success or completed |

Built-in types can be recolored but cannot be deleted.

### Creating Custom Callouts

1. Go to **Settings → Callouts** tab
2. Click **"Add callout"** button
3. Enter the following details:
   - **Type**: Unique identifier (lowercase, no spaces, e.g., `tip`, `pro`, `gotcha`)
   - **Label**: Display name (e.g., "Pro Tip", "Gotcha!")
   - **Color**: Click the color square or enter a hex code (e.g., `#6F42C1`)
   - **Icon**: Click the "Icon" button to choose from 100+ Material Design icons

4. See the **live preview chip** update as you customize
5. Click **"Save callouts"** when done

### Editing Existing Callouts

1. Modify the fields for any callout
2. The preview updates live
3. Custom callouts can be deleted (click the trash icon)
4. Built-in callouts show a lock icon—they can't be deleted
5. Click **"Save callouts"** to apply changes

### Using Custom Callouts in Notes

Once saved, use your custom callouts with the syntax:

```markdown
> [!type]
> Your content here

> [!type] Optional Title
> Your content here
```

**Example:**
```markdown
> [!pro]
> Use keyboard shortcuts to work faster!

> [!gotcha] Watch Out!
> This feature doesn't work with mobile devices.
```

### Callout Design Tips

- **Use descriptive types**: `how-to`, `quick-win`, `heads-up` are clearer than `x`, `y`, `z`
- **Color for meaning**: Red for critical, green for success, blue for information
- **Limited callouts**: 5-10 is plenty; too many dilutes the impact
- **Consistent naming**: Stick to a naming convention (e.g., all lowercase, hyphens not underscores)

---

## 🎨 Appearance Tab

Customize how headings and text highlights appear in your notes.

### Header Colors (H1-H6)

Make your headings more visually distinct with custom colors.

#### Enabling Header Colors

1. Go to **Settings → Appearance** tab
2. Toggle **"Enable custom header colors"** ON
3. A list of H1 through H6 heading levels appears
4. Each heading can be colored individually or disabled

#### Customizing Individual Headings

For each heading level (H1, H2, H3, H4, H5, H6):

1. **Color picker**: Click the square to choose a color visually
2. **Hex input**: Or enter a hex color code directly (e.g., `#0066FF`)
3. **Live preview**: See how the heading looks with the chosen color
4. **Per-heading toggle**: Enable/disable that specific heading's color

**Workflow:**
```
H1 Heading      → #0066FF (Blue)        → ✓ Enabled
H2 Heading      → #28A745 (Green)       → ✓ Enabled
H3 Heading      → #FFC107 (Yellow)      → ✓ Enabled
H4 Heading      → #DC3545 (Red)         → ✗ Disabled
H5 Heading      → #6F42C1 (Purple)      → ✓ Enabled
H6 Heading      → #20C997 (Teal)        → ✓ Enabled
```

#### Design Best Practices

- **Use a consistent hierarchy**: Darker colors for high-level headings (H1, H2)
- **High contrast**: Ensure colors work in both light and dark themes
- ** 3-6 colors max**: Too many colors looks cluttered
- **Test in both modes**: Colors may look different in light/dark theme

Example palette:
```
H1: #1e40af (Dark blue)
H2: #2563eb (Medium blue)
H3: #0891b2 (Teal)
H4: #059669 (Green)
H5: #d97706 (Orange)
H6: #9333ea (Purple)
```

### Highlight Colors

Customize colors used when highlighting text in your notes.

#### Managing Highlight Colors

1. Toggle **"Enable custom highlights"** (if needed—usually always on)
2. Click **"Add color"** to add a new highlight color
3. For each color, set:
   - **Color picker**: Choose the color visually
   - **Name**: Label for the color (e.g., "Important", "Review", "Question")
   - **Hex code**: Edit directly if needed
   - **Enabled toggle**: Turn highlight on/off without deleting
   - **Default button**: Mark one color as the default (used when clicking the toolbar highlight button)

#### Setting Default Highlight Color

- Only one color can be default
- The default is used when you click the highlight button in the editor toolbar
- Clicking "Default" on a color makes it the new default
- Built-in colors can't be deleted but can be recolored

#### Highlight Color Best Practices

```
Yellow     #FFFF00    → General emphasis
Green      #90EE90    → Completion/approved
Blue       #87CEEB    → Questions/review needed
Red        #FFB6C6    → Critical/urgent
Orange     #FFD700    → Important notice
Purple     #DDA0DD    → Custom/special note
```

---

## 🔧 Advanced Tab

Fine-tune how tables and blockquotes render in your notes.

### Table Styling

Make tables in your notes more readable with custom header colors and row striping.

#### Enabling Table Styling

1. Go to **Settings → Advanced** tab
2. Toggle **"Enable custom table styling"** ON
3. Two options appear: header color and zebra striping

#### Table Configuration

**Header Color:**
- Click the color picker to choose the header background color
- Enter a hex code directly for exact color control
- Preview shows the header with your chosen color and white text

**Zebra Striping:**
- Toggle ON to alternate row background colors
- Improves readability of large tables
- OFF means all rows have the same background

#### Table Example

```markdown
| Project | Status | Owner |
|---------|--------|-------|
| Website | In progress | Alice |
| API | Complete | Bob |
| Mobile | Planned | Charlie |
```

With styling enabled:
- **Header**: Custom color (e.g., dark blue) with white text
- **Row 1**: Light background (zebra)
- **Row 2**: Normal background
- **Row 3**: Light background (zebra)

#### Design Tips

- **Header color**: Use your brand color or a strong, dark color
- **Contrast**: Ensure white or light text shows clearly on header color
- **Zebra striping**: Very helpful for tables with many rows (10+)
- **Not too bold**: Zebra colors should be subtle (light gray, not bright colors)

### Quote Styling

Customize how blockquotes appear in your notes. Separate styling for light and dark themes.

#### Enabling Quote Styling

1. Go to **Settings → Advanced** tab
2. Scroll to **"Quote Styling"** section
3. Toggle **"Enable custom quote styling"** ON
4. Three color options appear:
   - **Border color**: Left border of the quote
   - **Light background**: Background in light theme mode
   - **Dark background**: Background in dark theme mode (with opacity control)

#### Quote Configuration

**Border Color:**
- The left border of blockquotes (visual accent)
- Typically a bold color to make quotes stand out

**Light Mode Background:**
- Background color when viewing in light theme
- Usually a light tint (pale blue, cream, etc.)
- White text typically shows clearly

**Dark Mode Background:**
- Background color when viewing in dark theme
- Use opacity control to make it subtle or prominent
- **Opacity**: 0% = fully transparent, 100% = fully opaque
- Helpful tip: Lower opacity (10-30%) often looks better in dark mode

#### Quote Styling Example

```markdown
> This is an important quote that deserves
> visual emphasis and a custom appearance.
```

With custom styling:
- Left border: `#0084FF` (blue)
- Light background: `#E7F0FF` (pale blue)
- Dark background: `#1e40af` at 20% opacity (subtle blue overlay)

#### Best Practices

- **Border + background match**: Use complementary colors (same hue)
- **Readability**: Ensure text is readable on the background
- **Subtle in dark mode**: Lower opacity preserves the dark theme feel
- **Test both themes**: Preview shows the current theme; test both if applicable

---

## 🏷️ Tags Tab

Customize tag colors for the entire application.

### Global Tag Color Control

#### Enabling Custom Tag Colors

1. Go to **Settings → Tags** tab
2. Toggle **"Enable custom tag colors"** ON/OFF
   - **ON**: Use your custom colors + system defaults
   - **OFF**: All tags use the default auto-generated colors (settings are preserved)

#### Default Tag Color

- Used as fallback when custom colors aren't set
- Click the color picker to choose
- Shown as a preview chip on the right
- This color appears for any unassigned tag

### Per-Tag Color Overrides

When custom colors are enabled, you can assign specific colors to individual tags.

#### Adding Tag Colors

**Method 1: Add Row Button**
1. Click **"Add row"** button
2. Enter tag name (support for nested: `projects/infrastructure`)
3. Choose color from picker
4. Toggle enabled/disabled
5. See live preview chip

**Method 2: Click a Tag from List**
1. Scroll to **"Your tags"** section at the bottom
2. Shows all tags currently in your notes
3. Click any tag to add a color override for it
4. Set the color and enable it

#### Nested Tag Support

For nested tags, Flatnotes-Enhanced provides two input fields:

```
Parent field:  projects
Child field:   infrastructure
Result:        #projects/infrastructure
```

To customize `#work/projects/urgent`:
- **Parent**: `work`
- **Child**: `projects/urgent`

#### Managing Tag Colors

Each row has:
- **Tag name input**: Edit the tag path
- **Color picker**: Visual color selection
- **Hex input**: Enter color code directly
- **Preview chip**: Live preview showing tag with color
- **Enabled toggle**: Turn color on/off without deleting
- **Delete button**: Remove the override

#### Example Tag Color Setup

```
#work            → #0084FF (Blue)      ✓ Enabled
#personal        → #28A745 (Green)     ✓ Enabled
#urgent          → #DC3545 (Red)       ✓ Enabled
#projects        → #6F42C1 (Purple)    ✓ Enabled
#archived        → #6B7280 (Gray)      ✓ Enabled
```

#### Design Tips

- **Color psychology**: Red for urgent, green for done, blue for work
- **Consistency**: Use the same colors across all notes
- **Limit palette**: 5-8 distinct colors is usually enough
- **Accessible colors**: Use colors with good contrast ratios
- **Test both themes**: Colors may look different in light/dark mode

---

## 🔲 Task Icons Tab

Customize colors for Obsidian-style task markers.

### What Are Task Icons?

Task icons are visual markers for different task states:

```markdown
- [x] Completed task
- [ ] Pending task
- [>] In progress
- [!] Important/urgent
- [?] Question/uncertain
- [-] Cancelled
```

### Enabling Custom Task Icons

1. Go to **Settings → Task Icons** tab
2. Toggle **"Enable custom task icons"** ON
3. Task markers render as colored icons instead of plain text
4. When OFF, markers display as plain text `[x]`, `[>]`, etc.

### Customizing Task Icon Colors

For each available task marker:

1. **Icon visual**: See the rendered icon
2. **Syntax**: Shows how to use it (e.g., `- [x] text`)
3. **Label**: Task type name (e.g., "Complete")
4. **Color picker**: Click to choose color
5. **Hex input**: Or enter color code directly
6. **Reset button**: Revert to default color

#### Available Task Icons

| Marker | Label | Default Color | Use Case |
|--------|-------|---|---|
| `x` | Complete | Green | Done/finished |
| `[ ]` | Pending | Gray | Not started |
| `>` | In progress | Blue | Currently working |
| `!` | Important | Red | Urgent/critical |
| `?` | Question | Yellow | Uncertain/review |
| `-` | Cancelled | Gray | Abandoned/skipped |
| `<` | Deferred | Cyan | Postponed |

...and 10+ more Obsidian-compatible markers.

### Using Task Icons in Notes

```markdown
## My Tasks

- [x] Finish project proposal
- [ ] Review client feedback
- [>] Implement new feature
- [!] Fix critical bug
- [?] Clarify requirements
- [-] Old deprecated task
```

With custom colors enabled, each marker displays as a colored icon.

### Bulk Reset

- Click **"Reset all colors"** to revert all task icon colors to defaults
- Useful if you've customized many and want to start over

---

## 👤 Preferences Tab

Personal account and behavior settings.

### Display Name

- **Field**: Text input for your name
- **Display location**: Shown in the app header/navbar
- **Leave blank**: App shows default text
- **Use case**: Multi-user scenarios or branded installations

### Avatar

**Upload an Image:**
1. Click **"Upload image"** button
2. Select an image file (JPG, PNG, GIF, etc.)
3. Avatar displays as a circular profile picture in the header
4. Click **"Remove avatar"** to delete it and revert to icon

**Tips:**
- Small file size recommended (100KB or less)
- Square images work best (auto-cropped to circle)
- PNG for transparency, JPG for photos

### Default Note Sort

How notes appear in search results and list views.

| Option | Behavior |
|--------|----------|
| App default | Server-determined sort order |
| Last modified | Newest modified notes first |
| Title A–Z | Alphabetical by title |
| Relevance | Search score (most relevant first) |

**Best choice depends on your workflow:**
- **Last modified**: Good for active projects (always see what you just edited)
- **Title**: Good for reference notes (organized alphabetically)
- **Relevance**: Good for search-heavy workflows

### Note Preview on Hover

**When enabled:**
- Click the eye icon next to notes in the sidebar
- A popup preview appears showing the note content
- Preview includes all formatting (highlights, callouts, tables, etc.)

**When disabled:**
- Eye icon doesn't appear
- Saves visual space in the sidebar

**Toggle**: Checkbox in Preferences tab

### Button Labels

**When enabled:**
- Buttons show both icon and text label (e.g., "Edit", "Delete", "Restore")

**When disabled:**
- Buttons show only icons (saves space, assumes you know the icons)

**Best for:**
- **Enabled**: New users, users with accessibility needs
- **Disabled**: Power users, mobile/smaller screens

### Custom Home Note

Set any note as your personal landing page when Flatnotes-Enhanced opens.

#### Setting a Custom Home Note

1. Go to **Settings → Preferences** tab
2. Toggle **"Enable custom home note"** ON
3. Enter the note title (e.g., `Daily Dashboard` or `Welcome/Home`)
4. Click **"Save preferences"**
5. Next time you open Flatnotes-Enhanced, this note appears instead of the default home page

#### Use Cases

- **Dashboard**: Daily checklist, quick links to important projects
- **Welcome**: Introduction to your note system
- **Weekly planner**: Current week's overview
- **Quick reference**: Frequently accessed information

#### Example Custom Home Note Setup

```markdown
# 📋 My Daily Dashboard

## Today's Focus
- [ ] Check emails
- [ ] Team standup at 10am
- [ ] Review PR #42
- [ ] Update status report

## Quick Links
#urgent #meetings #projects

## Recent Important Notes
- [[Board Meeting Notes]]
- [[Q1 Planning]]
```

---

## 💾 Saving Settings

Each tab has its own **"Save"** button. After customizing:

1. Review your changes in the live preview
2. Click the **"Save [Feature]"** button
3. A status message appears:
   - ✓ **Green**: Successfully saved
   - ✗ **Red**: Save failed (check your connection)
4. Settings persist across sessions

---

## Best Practices & Tips

### Consistent Theme

Use a unified color scheme across all customizations:
- Pick a primary color family (e.g., blues)
- Use complementary colors for contrasts
- Keep the color palette to 5-8 main colors

### Accessibility

- Ensure sufficient color contrast (WCAG AA standard)
- Don't rely on color alone to convey information (use text labels)
- Test in both light and dark modes

### Mobile-Friendly

- Simpler color schemes work better on small screens
- Avoid too many customizations—they may be harder to manage
- Test settings on your phone/tablet

### Iteration

Settings are not permanent:
- Try different color schemes
- Save, test, then adjust if needed
- Build your perfect setup over time

---

## Troubleshooting

### Changes Not Saving

**Problem**: Clicked Save but settings reverted

**Solutions**:
- Check your internet connection
- Try saving again
- Refresh the page and modify again
- Check browser console for errors (F12 → Console tab)

### Colors Look Different Than Preview

**Problem**: Saved colors don't match what you saw

**Cause**: Your browser may have cached the old styles
**Solution**: Hard refresh the page (`Ctrl+Shift+R` or `Cmd+Shift+R`)

### Can't Find a Setting

**Problem**: Looking for a specific customization

**Solutions**:
- Check the correct tab (use tab names as guide)
- Some features may be in different tabs than expected

### Saved Settings Reset

**Problem**: Settings disappeared after logout

**Reason**: Settings are per-user (stored with your account)

---

## Keyboard Shortcuts

**Settings page has no dedicated shortcuts**, but you can use:
- `Tab` - Navigate between fields
- `Shift+Tab` - Navigate backwards
- `Enter` - Activate buttons
- `Space` - Toggle checkboxes

---

## Limitations & Roadmap

- **Settings sync across instances**: Not available (each instance has separate settings)
- **Settings export/import**: Not Planned!
- **More theme presets**: Not Planned!
- **Font customization**: Not Planned!

---

## See Also

- [Callout Blocks](Tags-System#callouts) - Using callouts in your notes
- [Tags System](Tags-System) - Understanding tag colors in context
- [Enhanced Editor](Enhanced-Editor) - Using highlights in the editor
- [Search & Filtering](Search-&-Filtering) - How sort order affects search results