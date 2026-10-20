# Adding a Campaign to Axis Chronicles

A beginner-friendly guide for adding your own tabletop RPG campaign to the Axis Chronicles website using JSON files. You do **not** need to edit HTML, CSS, or JavaScript to add ordinary campaign content.

> **The golden rule:** copy an existing campaign folder, give it a new unique ID, then update the JSON files inside your copy. Do not edit another campaign's folder.

## 1. How the website is organized

Each campaign has its own folder under `campaigns/`. The website reads `campaigns/index.json` to discover campaigns, then reads that campaign's `campaign.json` to find its data and settings.

```text
campaigns/
├── index.json                         # Registry: which campaigns exist
├── my-campaign/
│   ├── campaign.json                  # Campaign identity, tabs, colors, file paths
│   ├── manifest.json                  # Installable-app metadata
│   ├── data/
│   │   ├── characters.json
│   │   ├── quests.json
│   │   ├── locations.json
│   │   ├── sessions.json
│   │   └── music.json
│   └── assets/
│       ├── map/                       # Optional map image
│       ├── characters/                # Character portrait images + manifest
│       └── branding/                  # Icons and social preview images
```

The file paths in `campaign.json` are relative to the folder containing that `campaign.json`. For example, `"data/quests.json"` points to `campaigns/my-campaign/data/quests.json`.

## 2. Create your campaign folder

1. Choose a short, URL-safe ID using lowercase letters, numbers, and hyphens, such as `curse-of-the-crown`. Avoid spaces and punctuation.
2. Copy an existing campaign folder such as `campaigns/project-crucible/`.
3. Rename the copied folder to your new ID.
4. Keep the same basic folder/file structure to start with.
5. Replace the copied campaign's name, descriptions, content, and artwork with your own.

Your campaign ID must match in **three places**:
- The folder name: `campaigns/curse-of-the-crown/`
- `campaign.json`'s `"id"` value
- The registry entry in `campaigns/index.json`

Do not reuse another campaign's ID. The ID is also used in the website URL, e.g. `?campaign=curse-of-the-crown`.

## 3. Register the campaign

Open `campaigns/index.json`. Add one object to the `"campaigns"` array. Keep the existing entries and commas valid.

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

The `tabs` array controls which sections appear in the navigation. Existing supported tab IDs are:

- `quests` — quest log
- `characters` — character directory
- `map` — interactive map
- `calendar` — session calendar
- `music` — soundtrack / playlist page
- `archives` — campaign archive section, if configured by the site's existing archive behavior

Each tab entry has an `id`, `enabled` boolean, `label`, and `icon`. Keep the ID unchanged; customize the label and icon if desired. Set `enabled` to `false` to hide a tab. Set `defaultPage` to an enabled tab ID so the campaign opens on a useful page.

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
  "calendar": "data/sessions.ics"
}
```

The `assets` object points to artwork and branding. Paths are relative to your campaign folder. Keep the keys your website code expects; if you do not have an image yet, you can usually leave the copied placeholder path in place until you replace it with a real file. Check the copied `campaign.json` to see the full list of expected keys, including `map`, `portraitManifest`, branding icons, `socialPreview`, and `selectionPreview`.

**Important:** a path in JSON must match the actual file name and capitalization. GitHub Pages runs on Linux, where `Portrait.webp` and `portrait.webp` are different names.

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
- `type`: category such as `player`, `friend`, or `god`; use values consistent with the existing campaign and the site's filters.
- `team`: the ID of the team this character belongs to. Existing data uses `team-one` and `team-two`; `campaign.json` may also define custom party teams. Use the IDs configured for your campaign.
- `race`, `class`: free-text labels displayed on the character page.
- `description`: short character introduction.
- `status`: free-text status such as `Active` or `RETURNED`.
- `quote`: a quote string or `null`.
- `updateVersion`: integer used for the “updated” indicator. Start at `1`; increase it when you want the site to flag meaningful new information for readers.
- `notes`: array of strings. Use `[]` if there are no notes.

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

- `id`: unique stable ID. Use it for references only if you understand that changing it later can break those links.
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

- `id`: stable ID used by quests, characters, and other locations. Must be unique in this file.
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

This is a JSON array of scheduled or recorded session entries:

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

## 9. Add music — `data/music.json`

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

## 10. Branding and installable-app files

Your copied `campaign.json` and `manifest.json` may reference:
- `assets/branding/favicon.png`
- `assets/branding/app-icon-180.png`, `app-icon-192.png`, and `app-icon-512.png`
- `assets/branding/discord-preview.png`
- `assets/map/...`
- `assets/characters/...`

Replace copied artwork with your own campaign artwork when ready. `manifest.json` supplies installable-app name, description, colors, start URL, and icons. Update its campaign ID in `start_url`, for example `../../?campaign=curse-of-the-crown`, and keep paths correct. Branding images are optional for getting started, but leaving another campaign's art in place will show that art for yours.

## 11. JSON rules (read this if the page breaks)

JSON is strict. The most common mistakes are:

- **No comments:** JSON does not allow `// comments`.
- **Use double quotes:** `"name"` is valid; `'name'` is not.
- **No trailing commas:** the last property in an object or the last item in an array must not have a comma after it.
- **Correct value types:** use `true`, `false`, and `null` without quotes. Numbers should not be quoted unless the example shows a string.
- **Every ID must match exactly:** references are case-sensitive.
- **Escape quotes inside strings:** write `\"` if a text value contains a double quote.
- **Keep brackets balanced:** each `{` needs a matching `}`, and each `[` needs a matching `]`.

A structurally valid JSON file can still have incorrect fields or mismatched IDs. The current validation script checks whether JSON files parse; it does not check every field, reference, or image path.

## 12. Test and publish

1. Open every edited JSON file in VS Code. Formatting it (`Shift+Alt+F` on Windows, depending on your keybindings) often reveals missing commas or brackets.
2. Run the repository's JSON validator from the project root:

   ```bash
   python scripts/validate-json.py
   ```

   It checks all `.json` files under `campaigns/` for valid JSON syntax.

3. Check that the new campaign is in `campaigns/index.json` and that all three IDs/paths agree.
4. Confirm every file path and image filename matches exact capitalization.
5. Preview your campaign using an IDE such as Visual Studio Code.
6. Commit/push your changes using the repository's normal workflow. GitHub Actions deploys when the configured owner pushes to `main` (or when the workflow is manually dispatched). A friend adding a campaign should coordinate the pull request/commit with the repository owner; deployment permissions are intentionally restricted in the current workflow.

## 13. Recommended first-time workflow

For your first campaign, keep it simple:

1. Copy `project-crucible` or another working campaign.
2. Change the folder ID, registry entry, `campaign.json` identity, and `manifest.json` start URL.
3. Disable tabs you are not ready to use.
4. Replace `characters.json` and `quests.json` first.
5. Add locations/map, sessions, and music when ready.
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
| A tab is missing | Its `enabled` value is `false`, or `defaultPage` points to a disabled tab |
| The page fails after editing JSON | Check quotes, commas, braces, brackets, and `true`/`false`/`null` spelling |
| My session appears in the calendar but not in the subscription | Regenerate and commit `data/sessions.ics` after editing `sessions.json` |
