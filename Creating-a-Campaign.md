# Adding a Campaign to Axis Chronicles

A beginner-friendly guide for adding your own tabletop RPG campaign to the Axis Chronicles website using JSON files. You do **not** need to edit HTML, CSS, or JavaScript to add ordinary campaign content.

> **The golden rule:** copy a campaign folder (the `_template` folder is the easiest starting point), give it a new unique ID, then update the JSON files inside your copy. Do not edit another campaign's folder.

## 1. How the website is organized

Each campaign has its own folder under `campaigns/`. The website reads `campaigns/index.json` to discover campaigns, then reads that campaign's `campaign.json` to find its data and settings.

```text
campaigns/
├── index.json                         # Registry: which campaigns exist
├── _template/                         # Starter copy. Never register this one.
├── my-campaign/
│   ├── campaign.json                  # Campaign identity, tabs, colors, file paths
│   ├── manifest.json                  # Installable-app metadata
│   ├── data/
│   │   ├── characters.json
│   │   ├── quests.json
│   │   ├── locations.json
│   │   ├── sessions.json
│   │   ├── timeline.json              # Optional: the Timeline page
│   │   └── music.json
│   └── assets/
│       ├── map/                       # Optional map image
│       ├── characters/                # Character portrait images + manifest
│       └── branding/                  # Icons and social preview images
```

The file paths in `campaign.json` are relative to the folder containing that `campaign.json`. For example, `"data/quests.json"` points to `campaigns/my-campaign/data/quests.json`.

## 2. Create your campaign folder

1. Choose a short, URL-safe ID using lowercase letters, numbers, and hyphens, such as `curse-of-the-crown`. Avoid spaces and punctuation.
2. Copy `campaigns/_template/` (or an existing campaign folder such as `campaigns/project-crucible/`).
3. Rename the copied folder to your new ID.
4. Keep the same basic folder/file structure to start with.
5. Replace the copied campaign's name, descriptions, content, and artwork with your own.

Your campaign ID must match in **three places**:
- The folder name: `campaigns/curse-of-the-crown/`
- `campaign.json`'s `"id"` value
- The registry entry in `campaigns/index.json`

Do not reuse another campaign's ID. The ID is also used in the website URL, e.g. `?campaign=curse-of-the-crown`.

> The `_template` folder includes a `README.md` describing every supported option, plus sample data for every page. Its Timeline tab is switched off by default; turn it on in `campaign.json` if you want it.

## 3. Register the campaign

Open `campaigns/index.json`. Add one object to the `"campaigns"` array. Keep the existing entries and commas valid. Do **not** add `_template` itself.

```json
{
  "defaultCampaign": "breaking-the-axis",
  "campaigns": [
    {
      "id": "breaking-the-axis",
      "name": "Breaking the Axis",
      "master": "campaigns/breaking-the-axis/campaign.json"
    },
    {
      "id": "curse-of-the-crown",
      "name": "Curse of the Crown",
      "master": "campaigns/curse-of-the-crown/campaign.json"
    }
  ]
}
```

This is a shortened example: in your actual file, **keep all existing campaign entries** and add yours alongside them. `defaultCampaign` controls the fallback campaign for visitors who have not selected one; don't change it unless you intend to change the site's default.

- `id`: must exactly match the new folder and `campaign.json` ID.
- `name`: display name shown in the campaign picker.
- `master`: path to your campaign's `campaign.json`, from the website root.

## 4. Configure `campaign.json`

This is the campaign's master settings file. Start by editing the copied version rather than building one from scratch.

### Identity and social preview

```json
{
  "id": "curse-of-the-crown",
  "name": "Curse of the Crown",
  "shortName": "Curse of the Crown",
  "social": {
    "title": "Curse of the Crown | Axis Chronicles",
    "description": "A journal of the party's adventures.",
    "imageAlt": "Artwork for the Curse of the Crown campaign"
  }
}
```

These are examples of fields, not a complete replacement for the file. Keep the other settings described below when editing the full master file.

### Tabs

The `tabs` array controls which sections appear in the navigation. Supported tab IDs are:

- `quests` — quest log
- `characters` — character directory
- `map` — interactive map
- `calendar` — session calendar (also shows character birthdays, if enabled)
- `timeline` — chronological timeline of your world's own history (optional, see section 9)
- `music` — soundtrack / playlist page
- `archives` — campaign archive section, if configured by the site's existing archive behavior

Each tab entry has an `id`, `enabled` boolean, `label`, and `icon`. Keep the ID unchanged; customize the label and icon if desired. Set `enabled` to `false` to hide a tab. A tab that is missing from the list is hidden too, which is why campaigns written before the Timeline existed don't show it. Set `defaultPage` to an enabled tab ID so the campaign opens on a useful page.

```json
{ "id": "timeline", "enabled": true, "label": "Timeline", "icon": "⧖" }
```

### Theme

The `theme` object defines colors. Use CSS hex colors such as `"#171717"` or `"#d6b36a"`. Copy the full `theme` object from an existing campaign and change its values. Common keys include `background`, `backgroundDeep`, `panel`, `panelLight`, `panelHover`, `accent`, `accentLight`, `accentBright`, `text`, `textBright`, `muted`, `secondary`, `success`, `failure`, and border colors.

### Data and asset paths

The `data` object tells the site where each JSON file lives. The standard keys are:

```json
"data": {
  "quests": "data/quests.json",
  "characters": "data/characters.json",
  "locations": "data/locations.json",
  "sessions": "data/sessions.json",
  "music": "data/music.json",
  "calendar": "data/sessions.ics",
  "timeline": "data/timeline.json"
}
```

Only include `timeline` if you use the Timeline tab.

The `assets` object points to artwork and branding. Paths are relative to your campaign folder. Keep the keys your website code expects; if you do not have an image yet, you can usually leave the copied placeholder path in place until you replace it with a real file. Check the copied `campaign.json` to see the full list of expected keys, including `map`, `portraitManifest`, branding icons, `socialPreview`, and `selectionPreview`.

**Important:** a path in JSON must match the actual file name and capitalization. GitHub Pages runs on Linux, where `Portrait.webp` and `portrait.webp` are different names.

### Page text

The `text` object holds the headings and descriptions shown on each page, for example `text.calendar`, `text.map`, and `text.timeline`. Each is optional; sensible defaults are used when a value is missing.

## 5. Add characters — `data/characters.json`

This file is a JSON array (`[...]`) of character objects. Copy one object, change its values, and add it to the array.

```json
[
  {
    "id": "captain-vale",
    "name": "Captain Vale",
    "type": "player",
    "team": "team-one",
    "race": "Human",
    "class": "Swashbuckler",
    "description": "A charming captain with a questionable past.",
    "status": "Active",
    "birthday": "1196-03-14",
    "quote": null,
    "updateVersion": 1,
    "notes": [
      "Keeps a silver coin from every port."
    ]
  }
]
```

Field guide:

- `id`: stable, unique identifier in lowercase kebab-case. Other files use this ID to link to the character and their portrait.
- `name`: display name.
- `type`: category such as `player`, `friend`, `foe`, or `god`; use values consistent with the existing campaign and the character categories in `campaign.json`.
- `team`: the ID of the team this character belongs to. Existing data uses `team-one` and `team-two`; `campaign.json` may also define custom party teams. Use the IDs configured for your campaign.
- `location`: optional. A location's `name` or `id`, so the character appears at that place on the map.
- `race`, `class`: free-text labels displayed on the character page.
- `description`: short character introduction.
- `status`: free-text status such as `Active` or `RETURNED`.
- `birthday`: optional. See **Character birthdays** below.
- `quote`: a quote string or `null`.
- `updateVersion`: integer used for the “updated” indicator. Start at `1`; increase it when you want the site to flag meaningful new information for readers.
- `notes`: array of strings. Use `[]` if there are no notes.

### Character birthdays

Birthdays are an **optional** feature and are off unless you turn them on in `campaign.json`:

```json
"birthdays": {
  "enabled": true,
  "label": "Birthday",
  "icon": "✦"
}
```

- `enabled`: `true` to show birthdays. Defaults to `false`; while it is off, `birthday` values are ignored.
- `label`: the text shown on a birthday. Defaults to `"Birthday"`.
- `icon`: the symbol shown for characters without a portrait. Defaults to `"✦"`.

Then give any character a `birthday`, in one of two forms:

```json
"birthday": "03-14"
"birthday": "1196-03-14"
```

- `"MM-DD"` is just a month and day.
- `"YYYY-MM-DD"` adds a **fictional** birth year from your world. It can be any whole number, including `0` or a negative year such as `"-120-03-14"`. It is never checked against the real calendar.

**How birthdays are shown:**

- On the **Calendar** page, a birthday appears on that month and day every year, and clicking it opens the character's profile. The Calendar is the real calendar, so it shows the month and day **only**. A year in `birthday` is never displayed there, and ages are not calculated. The same goes for the birthday row on a character's profile.
- A birthday that includes a year also places the character's **birth on the Timeline** (see section 9), and the profile gets a **View on timeline** button.
- A February 29 birthday is shown on February 28 in real-calendar years without a leap day.
- Invalid values are skipped and reported by the validator.

> **Upgrading from an older version?** The `showAge` setting and the old behavior of showing "Turns 27" or a year on the Calendar have been removed. You can delete `showAge` from `birthdays` in `campaign.json`; if it is still there it is ignored. Existing `"YYYY-MM-DD"` birthdays keep working, but the year is now treated as a fictional timeline year.

### Character portraits

Put portrait images in `assets/characters/`. Use the character's ID as the image filename, for example:

```text
assets/characters/captain-vale.webp
```

The deployment workflow generates `assets/characters/portrait-manifest.json` from image files. The manifest maps character IDs to image filenames, so the image basename should match the character ID. Supported portrait processing is automated during deployment; follow the repository's existing image conventions and keep images reasonably sized. If you run the local `prepare.bat`, it also runs image-size processing.

## 6. Add quests — `data/quests.json`

This file is a JSON array of quest objects. Example:

```json
[
  {
    "id": "find-the-crown",
    "title": "Find the Crown",
    "team": "shared",
    "type": "main",
    "status": "active",
    "updateVersion": 1,
    "description": "Discover who stole the royal crown.",
    "objectives": [
      {
        "text": "Question the royal guard.",
        "completed": false
      },
      {
        "text": "Search the old chapel.",
        "completed": false
      }
    ],
    "characters": ["captain-vale"],
    "locations": ["old-chapel"],
    "developments": [
      {
        "session": "Chapter 1 - The Missing Crown",
        "text": "The party learned that the chapel was locked from the inside."
      }
    ]
  }
]
```

Field guide:

- `id`: unique stable ID. Use it for references only if you understand that changing it later can break those links. The Timeline also links to quests by this ID.
- `title`, `description`: quest heading and summary.
- `team`: use `shared` for the whole party or a team ID configured for your campaign.
- `type`: existing examples use `main`, `side`, and `companion`. Use one of these values for the expected category styling/filtering.
- `status`: existing quests use `active`; follow existing values in your copy for completed/failed quests.
- `updateVersion`: increase it when you add a meaningful quest update.
- `objectives`: array of `{ "text": "...", "completed": false }` objects. `completed` must be `true` or `false`, not a quoted string.
- `characters`: array of character IDs from `characters.json`. Use `[]` if none.
- `locations`: array of location IDs from `locations.json`. Use `[]` if none.
- `developments`: chronological notes with a `session` label and `text`. Use `[]` if none.

Links depend on exact IDs. A quest's `"characters": ["captain-vale"]` will not link properly if the character ID is actually `"captain-vale-1"`.

## 7. Add locations and configure the map — `data/locations.json`

This file is a JSON array. Each location needs a unique `id`, `name`, `type`, and `description`. The map uses `x` and `y` coordinates when a map image is available. Everything else is optional, so you can start with the basics and add detail over time.

```json
[
  {
    "id": "old-chapel",
    "name": "Old Chapel",
    "type": "Landmark",
    "region": "Kingdom of Aster",
    "x": 42,
    "y": 67,
    "description": "A ruined chapel overlooking the eastern road."
  }
]
```

### Required fields

- `id`: stable ID used by quests, characters, the timeline, and other locations. Must be unique in this file.
- `name`: displayed location name.
- `type`: category label, for example `Region`, `Settlement`, or `Landmark`. Regions get a star marker on the map. The map's Type filter groups entries as Regions, Settlements, Landmarks, and "Other locations" (any other type, such as `Fort` or `Trench`).
- `x`, `y`: map positions expressed as percentages from `0` to `100`. Adjust them by previewing the map; `x: 50, y: 50` is near the center. A location with missing or out-of-range coordinates is not drawn on the map.
- `description`: location details. Use `\n\n` for a paragraph break.

### Optional fields

| Field | Format | What it shows |
| --- | --- | --- |
| `region` | Region ID or region name | The parent region. It is shown on the location (and is clickable) and is used by the Region filter. |
| `status` | text, e.g. `"Visited"` | A gold badge, useful for tracking discovery. |
| `tagline` | text | A short italic line under the name. |
| `tags` | list of text | Small badges, for example `["Trade hub", "Contested"]`. |
| `image` | file name, a path, or an `https://` URL | A banner image (see below). |
| `imageAlt` | text | Alt text for the image. Defaults to the location name. |
| `imageCaption` | text | A caption under the image. |
| `facts` | list of `{ "label", "value" }` | A key-facts table, for example population, ruler, or climate. |
| `landmarks` | list of text or `{ "name", "description" }` | A list of notable places within the location. |
| `sections` | list of `{ "title", "text" }` | Titled lore blocks such as History or Rumors. |
| `notes` | list of text | A bulleted list of short notes. |
| `connections` | list of location IDs, or `{ "location", "note" }` | Clickable links to related places, with optional travel notes. |
| `characters` | list of character IDs | Characters shown as present at this location. |

All text is displayed as plain text, so HTML is not interpreted.

### A fully detailed example

```json
{
  "id": "kjerne",
  "name": "Kjerne",
  "type": "Settlement",
  "region": "verdant-expanse",
  "x": 50,
  "y": 50,
  "description": "A city built around an enormous tree.",
  "tagline": "The living heart of the island",
  "status": "Visited",
  "tags": ["Festival city"],
  "image": "kjerne.webp",
  "imageAlt": "The Great Tree at dusk",
  "imageCaption": "The Great Tree at dusk",
  "facts": [
    { "label": "Population", "value": "About 12,000" },
    { "label": "Patron", "value": "Vae'Saron" }
  ],
  "landmarks": [
    "Canopy Market",
    { "name": "Whispering Garden", "description": "A quiet garden at the base of the tree." }
  ],
  "sections": [
    {
      "title": "Rumors",
      "text": ["The roots are growing toward Chord.", "Something stirs beneath the garden."]
    }
  ],
  "notes": ["The party stayed at The Root & Branch."],
  "connections": [
    { "location": "wigston", "note": "Two days east along the trade road" },
    "chord"
  ],
  "characters": ["quill"]
}
```

### Field details

- **`region`** can be the region's `id` or its exact `name`. Either way, the parent region is shown on the location and in the Region filter.
- **`image`**: a bare file name such as `"kjerne.webp"` is loaded from `assets/locations/` inside your campaign folder. A value containing `/` is treated as a path relative to the campaign folder, for example `"assets/map/detail.webp"`. A full `https://` URL also works. If the file is missing, the image is simply left out. Keep images reasonably small (WebP is recommended).
- **`facts`** can also be written as an object, for example `{ "Population": "About 12,000", "Exports": ["Ore", "Arms"] }`. A list value is joined with commas.
- **`landmarks`**: if a landmark's name matches another location's `name` or `id`, it becomes a link to that location. To link to a differently named location, use `{ "name": "Display Name", "location": "other-id" }`.
- **`sections`**: `text` can be a single string or a list of paragraphs. `title` is optional.
- **`connections`**: entries can use a location `id` or `name`. Unknown or duplicate entries are ignored.
- **`characters`**: entries are character `id` values from `characters.json`.

### Things filled in automatically

You do not need to write these yourself:

- **Region contents:** a region lists every location whose `region` points to it.
- **Characters:** a character also appears at a location if that character's own `location` field in `characters.json` equals the location's `name` or `id`. Clicking a character opens their profile.
- **Quests:** quests that list the location's `id` in their `locations` array appear under **Current Quests** while active, and under **Past Quests** once they are no longer active.
- **Search:** the Map page's search box also searches `status`, `tagline`, `tags`, `facts`, `landmarks`, `sections`, and `notes`.
- **Older landmark style:** if a description ends with a blank line followed by `Notable Landmarks: A, B, C`, it is shown as a landmark list. This keeps older files working, but new entries should use the `landmarks` field.

### Renaming section headings

Section headings can be changed per campaign under `text.map` in `campaign.json`. All keys are optional:

```json
"text": {
  "map": {
    "landmarksLabel": "Points of Interest",
    "notesLabel": "Notes",
    "regionPlacesLabel": "Places in this Region",
    "connectionsLabel": "Connected Places",
    "charactersLabel": "Characters Here",
    "questsLabel": "Current Quests",
    "pastQuestsLabel": "Past Quests"
  }
}
```

### Map image

Place your map image at the path referenced by `campaign.json`'s `assets.map` (the existing convention is `assets/map/...webp`). The locations JSON stores points, not the map image itself. If your campaign has no map, disable the `map` tab and avoid relying on map interactions.

### Checking your work

Run `python scripts/validate-json.py` (the preparation script also runs it). Besides checking that every JSON file is valid, it prints warnings, without failing, for a `region` that is not a known region, a `connections` entry that is not a known location, a `characters` entry that is not in `characters.json`, and coordinates outside `0`–`100`.

## 8. Add sessions — `data/sessions.json`

This is a JSON array of scheduled or recorded session entries. Sessions use **real-world** dates, because they are your actual game nights. (Your world's own dates belong on the Timeline, section 9.)

```json
[
  {
    "id": "chapter-1",
    "date": "2026-11-07",
    "time": "19:00",
    "duration": 180,
    "team": "shared",
    "chapter": 1,
    "title": "Chapter 1 - The Missing Crown"
  }
]
```

- `id`: unique session ID.
- `date`: date in `YYYY-MM-DD` format.
- `time`: local start time in 24-hour `HH:MM` format.
- `duration`: length in minutes.
- `team`: `shared` or the ID of the relevant team.
- `chapter`: chapter/session number as a number.
- `title`: display title.

The calendar `.ics` file is generated from `sessions.json` by the repository's Python script during the local preparation process. Do not hand-edit the generated `sessions.ics`; edit `sessions.json` and regenerate instead. Deployment currently validates JSON and generates portrait manifests/share pages, but does not run the local `prepare.bat` calendar generation step. If you change sessions, follow the repository's current calendar-generation workflow and make sure the generated `data/sessions.ics` is committed.

## 9. Add a timeline — `data/timeline.json`

The Timeline page is a chronological record of your world using its own **fictional years** instead of real dates. It is optional. To use it:

1. Add the `timeline` tab to `tabs` in `campaign.json` (see section 4).
2. Add `"timeline": "data/timeline.json"` to the `data` object.
3. Create `data/timeline.json`. An empty list (`[]`) is fine to start.

The file is a JSON array of events:

```json
[
  {
    "id": "the-long-war",
    "title": "The Long War",
    "year": 1120,
    "month": 3,
    "day": 9,
    "endYear": 1134,
    "category": "conflict",
    "importance": "major",
    "summary": "One line shown on the card.",
    "description": "Longer text shown when the card is opened.\n\nBlank lines start a new paragraph.",
    "characters": ["captain-vale"],
    "locations": ["old-chapel"],
    "quests": ["find-the-crown"]
  }
]
```

### Event fields

| Field | Meaning |
| --- | --- |
| `id` | Unique ID. Needed if you want to link to or edit the event later. |
| `title`, `year` | **Required.** `year` is a whole number and may be `0` or negative. |
| `month`, `day` | Optional. `month` is `1`-`12` (or the number of months in your custom calendar). `day` needs a `month`. |
| `endYear`, `endMonth`, `endDay` | Optional. Makes the event span a period, shown as a range. |
| `category` | A category ID (see below). Defaults to `history`. |
| `importance` | `"major"` gives the event a larger marker and card. Anything else is normal. |
| `summary` | One line shown on the card. |
| `description` | Longer text shown when the card is opened. Blank lines start a new paragraph. |
| `characters`, `locations`, `quests` | IDs from the matching data files. They appear as clickable links on the event. An ID that doesn't exist is shown as plain text. |

### Timeline settings

Optional settings go in a `timeline` object in `campaign.json`:

```json
"timeline": {
  "yearPrefix": "",
  "yearSuffix": "AE",
  "currentYear": 1220,
  "showBirths": true,
  "spacing": "time",
  "pixelsPerYear": 6
}
```

| Setting | Meaning |
| --- | --- |
| `yearPrefix`, `yearSuffix` | Text around every year. `"yearSuffix": "AE"` shows `1220 AE`. |
| `currentYear` | The present year in your world. Adds a "present day" marker and shows a character's age on their birth event. `null` turns both off. |
| `showBirths` | `true` (default) adds a birth event for every character whose `birthday` includes a year. `false` hides them. |
| `spacing` | `"time"` (default) spaces events by how much time passed between them, including month and day. Very long gaps are capped and labelled, for example "678 years pass". `"even"` spaces events evenly. |
| `pixelsPerYear` | With `"time"` spacing, how much room one year takes. Defaults to `6`. |
| `months` | A custom calendar, for example `[{ "name": "Frostfall", "days": 30 }, ...]`. Defaults to the 12 standard months. A birthday's `MM` is used as the month number. |
| `categories` | Your own list of `{ "id", "label", "icon", "color" }`. Defaults to History, Conflict, Campaign, and Discovery (IDs `history`, `conflict`, `story`, `discovery`). A `birth` category is added automatically for births. |

The page heading comes from `text.timeline` (`eyebrow`, `title`, `description`).

### How birthdays and the timeline connect

A character with `"birthday": "1196-03-14"` appears on the **Calendar** every 14 March (month and day only) and as "Captain Vale is born" on **14 March 1196** on the **Timeline**. The birth card links to the character's profile, and the profile's birthday row has a **View on timeline** button. Births are generated automatically and appear as small, compact cards so they leave room for your own events. They are never written into `timeline.json`.

### Using the page

Visitors can search events (including people, places, and years), filter by category, and switch between oldest-first and newest-first order. Clicking a card opens its details and links.

### Adding events from the page (local only)

When the site is opened from your own computer (for example with VS Code's Live Server at `http://127.0.0.1:5500`), the Timeline page shows **+ Add event**, **Edit**, and **Export** controls. They are **hidden on the deployed website**, and any drafts are ignored there.

Events you add are saved as *drafts* in your browser only. To publish them:

1. Click **Export**.
2. Copy or download the result.
3. Replace `data/timeline.json` with it.
4. Commit and push.

After the file is published you can use **Clear drafts** in the Export window. Editing a published event creates a draft copy that overrides it until you export.

## 10. Add music — `data/music.json`

Music is configured as one object with a title, description, and a `sections` array. Each section contains a title, description, and playlist URL.

```json
{
  "title": "Campaign Music",
  "description": "Music for the world and its adventures.",
  "sections": [
    {
      "title": "Campaign Inspiration",
      "description": "Songs that inspired the campaign.",
      "playlist": "https://open.spotify.com/embed/playlist/YOUR_PLAYLIST_ID"
    }
  ]
}
```

Use an embeddable playlist URL if possible. If you do not want a music page, disable the `music` tab in `campaign.json`.

## 11. Branding and installable-app files

Your copied `campaign.json` and `manifest.json` may reference:
- `assets/branding/favicon.png`
- `assets/branding/app-icon-180.png`, `app-icon-192.png`, and `app-icon-512.png`
- `assets/branding/discord-preview.png`
- `assets/map/...`
- `assets/characters/...`

Replace copied artwork with your own campaign artwork when ready. `manifest.json` supplies installable-app name, description, colors, start URL, and icons. Update its campaign ID in `start_url`, for example `../../?campaign=curse-of-the-crown`, and keep paths correct. Branding images are optional for getting started, but leaving another campaign's art in place will show that art for yours.

## 12. JSON rules (read this if the page breaks)

JSON is strict. The most common mistakes are:

- **No comments:** JSON does not allow `// comments`.
- **Use double quotes:** `"name"` is valid; `'name'` is not.
- **No trailing commas:** the last property in an object or the last item in an array must not have a comma after it.
- **Correct value types:** use `true`, `false`, and `null` without quotes. Numbers should not be quoted unless the example shows a string. Timeline `year`, `month`, and `day` are numbers; a birthday is a string such as `"1196-03-14"`.
- **Every ID must match exactly:** references are case-sensitive.
- **Escape quotes inside strings:** write `\"` if a text value contains a double quote.
- **Keep brackets balanced:** each `{` needs a matching `}`, and each `[` needs a matching `]`.

A structurally valid JSON file can still have incorrect fields or mismatched IDs. The validator first checks that every JSON file parses (and fails if one doesn't). It then prints **warnings**, which never cause a failure, for the things listed in section 13. It does not check image paths or every field.

## 13. Test and publish

1. Open every edited JSON file in VS Code. Formatting it (`Shift+Alt+F` on Windows, depending on your keybindings) often reveals missing commas or brackets.
2. Run the repository's JSON validator from the project root:

   ```bash
   python scripts/validate-json.py
   ```

   It fails if any `.json` file under `campaigns/` is not valid JSON. It also prints warnings, without failing, for:
   - a location `region` that is not a known region, a `connections` entry that is not a known location, a location `characters` entry that is not in `characters.json`, and map coordinates outside `0`–`100`
   - a character `birthday` that is not a valid `MM-DD` or `YYYY-MM-DD` date
   - timeline events with no title or a non-whole-number year, duplicate IDs, a month or day that doesn't exist, an `endYear` before `year`, and `characters`, `locations`, or `quests` IDs that aren't in the matching data file

3. Check that the new campaign is in `campaigns/index.json` and that all three IDs/paths agree.
4. Confirm every file path and image filename matches exact capitalization.
5. Preview your campaign using an IDE such as Visual Studio Code (for example with the Live Server extension). The Timeline's editing controls appear only in this local preview.
6. Commit/push your changes using the repository's normal workflow. GitHub Actions deploys when the configured owner pushes to `main` (or when the workflow is manually dispatched). A friend adding a campaign should coordinate the pull request/commit with the repository owner; deployment permissions are intentionally restricted in the current workflow.

## 14. Recommended first-time workflow

For your first campaign, keep it simple:

1. Copy `_template` (or a working campaign such as `project-crucible`).
2. Change the folder ID, registry entry, `campaign.json` identity, and `manifest.json` start URL.
3. Disable tabs you are not ready to use.
4. Replace `characters.json` and `quests.json` first.
5. Add locations/map, sessions, timeline, and music when ready.
6. Add portrait files named after character IDs.
7. Validate the JSON and preview the campaign.
8. Ask the repository owner to review and publish it.

You can leave optional arrays empty (`[]`) and use `null` for a missing character quote. Copy the existing working shape for each file rather than guessing new fields.

## Troubleshooting

| Problem | Likely cause |
|---|---|
| My campaign does not appear in the picker | Missing registry entry, invalid JSON, or incorrect `master` path |
| Selecting my campaign opens another campaign | ID mismatch or fallback caused by a typo |
| A character portrait is missing | Image filename does not match the character ID, or the file is in the wrong folder |
| A quest's character/location links are missing | IDs in `characters` or `locations` do not exactly match their data files |
| The map points are in the wrong place | Adjust the location `x`/`y` percentages |
| A tab is missing | Its `enabled` value is `false`, it isn't in the `tabs` list, or `defaultPage` points to a disabled tab |
| The page fails after editing JSON | Check quotes, commas, braces, brackets, and `true`/`false`/`null` spelling |
| My session appears in the calendar but not in the subscription | Regenerate and commit `data/sessions.ics` after editing `sessions.json` |
| Birthdays don't show on the Calendar | `birthdays.enabled` is not `true`, or the `birthday` isn't a valid `MM-DD` or `YYYY-MM-DD` value (run the validator) |
| The Calendar doesn't show a birthday's year or age | Intentional. The Calendar is the real calendar; fictional years appear only on the Timeline |
| The Timeline tab is missing | The `timeline` tab isn't in `tabs` or is set to `enabled: false` |
| The Timeline says "The ages are unwritten" | `data/timeline.json` is empty or missing, or `data.timeline` doesn't point to it |
| A character's birth isn't on the Timeline | Their `birthday` has no year, `showBirths` is `false`, or the month/day doesn't exist in your custom `months` |
| An event is missing from the Timeline | It has no `title` or a non-whole-number `year` (the page skips it; check the validator and browser console) |
| I don't see Add event / Edit / Export | They only appear when the site is opened from your own computer (localhost / 127.0.0.1), never on the deployed site |
| Events I added on the Timeline aren't on the live site | They are local drafts until you Export, replace `data/timeline.json`, and commit |
