---
name: dev-icon-ideas
description: Create a logo or app icon for a project as a review page of ideas, docs/icon-ideas.html. The page shows every idea as a live SVG at real sizes (16, 24, 32, 48 px), in a title bar and in a taskbar, with buttons that change the colours. Asks for the user's ideas and colours when they gave none, then adds at least 4 more image ideas and at least 3 more colour sets of its own. After the user picks one, it can change the pick and turn it into the real app icon. Use it whenever the user wants a logo, app icon, favicon, brand mark, desktop or taskbar icon, "icon ideas", "logo ideas", or says the app needs an icon or the icon looks bad, even if they do not say "skill" or "ideas page".
---

# Dev Icon Ideas

Make a page of icon ideas that the user can open, compare and pick from. A picture of an icon at 128 px
tells the user very little. An icon lives at 16 px in a title bar and 24 px in a taskbar, so the page shows
it there. The user picks with their eyes, not from a description.

The work has three stages. Stage 1 is always done. Stages 2 and 3 are done only when the user asks.

1. Make the ideas page.
2. Change the idea the user picked.
3. Make the real app icon from it.

## Stage 1: Make The Ideas Page

### 1. Learn the project

Read what tells you the name, the purpose and the look of the app. Good places: `CLAUDE.md`, `README.md`,
a design system doc, the theme CSS, the current icon. Find:

- The app name and what the app does, in one sentence.
- The accent colour and the fonts, if the project has them.
- An icon ideas page from before (`docs/icon-ideas.html`). If there is one, ask if the user wants new ideas
  added to it or a new page.

### 2. Get the user's ideas and colours

Look at the request first. The user often gives ideas ("a cup of coffee, some beans") and sometimes colours.

If the user gave no image ideas, or no colours, ask for them. Ask in plain prose, one short question, and give
your own suggestion so the user can say "yes" and move on. Do not use a pick-list or buttons. Example:

> Do you have ideas for the picture or the colours? If not, I will start from the name: a cup, a bean, and
> the app's blue.

If the user says "no" or "you pick", continue with your own ideas. Do not ask a second time.

### 3. Plan the ideas and the colours

- **Image ideas:** every idea the user gave, plus at least 4 of your own. A user with 2 ideas gets at least 6.
- **Colour sets:** every colour the user gave, plus at least 3 of your own. If the project has an accent
  colour, one of your sets uses it, so the user sees the icon in the app's own colour.

Make your own ideas different from each other and from the user's. Useful directions:

- The name, said plainly (the object in the name).
- What the app does (a card, a board, a pixel grid, a plot line).
- The name and the purpose in one shape. These are often the best. The Card Mug for MochaBoard is a note
  card that is also a mug.
- The first letter, with one small detail.
- One unusual idea that no other app has. Say what its risk is.

Pick one idea as your recommendation.

### 4. Write the page from the template

Copy `assets/icon-ideas-template.html` and change it. The template is the finished MochaBoard page, so it is
a full worked example. Keep its structure: the SVG symbols, the control bar, one card per idea, and the
script. Change these parts:

- The `<title>`, the `<h1>`, the lede sentence and the app name in both title bar mocks.
- The `<symbol>` list: one symbol per idea, ids `i1`, `i2`, and so on.
- `PRESETS`: one entry per colour set. The first entry is also the default in `:root` (`--tile`, `--mark`,
  `--pop`).
- `ICONS`: one entry per idea, with `id`, `name`, `tag`, `note`, and `pick: true` on your recommendation.
- The page fonts and the page accent colour, if the project has its own. Use local fonts only. Do not add
  a font link to a CDN.

Rules for each symbol. They exist because the icon must stay clear at 16 px and must work in every colour set.

- `viewBox="0 0 64 64"`. Start with the tile: `<rect class="ft" width="64" height="64" rx="14"/>`.
- Use only the paint classes, never a literal colour: `ft` `fm` `fp` fill with tile, mark and pop;
  `st` `sm` `sp` stroke with them. This is what makes the colour buttons work.
- Three colour roles only. The mark is the main shape. The pop is one small second colour.
- Bold, simple shapes. Strokes of 3 units or more. No gradients, no shadows, no text, no thin detail.
- Keep the picture inside about 8 to 56 on both axes, and centre its visual weight.

Rules for each colour set: the mark must stand out from the tile, and the pop must be visible on the tile
and on the mark. A pale pop on a white mark vanishes.

Rules for the words on each card:

- `name`: Title Case, 1 to 3 words.
- `tag`: `My Pick` for your recommendation, `Your Idea` for an idea from the user, or a 1 to 3 word label
  for the others (`Says "Board"`, `Letter`, `Most Unusual`).
- `note`: 2 to 4 short sentences. Say what it shows, what is good, and what is weak. Be honest about the
  weak point ("at 16 px it can look like a loading spinner"). The weak points are how the user decides.

### 5. Save the page

- If the project has a `docs` folder, save to `docs/icon-ideas.html`.
- If it has no `docs` folder, ask the user one question: save the page in the project, or put it in a temp
  folder only. Recommend the temp folder for a quick look and the project if they want to keep the ideas.
  Do not create a `docs` folder without a yes.
- A page saved in a repo is a change to the repo. Follow the project's branch rules before you write it.

### 6. Look at the page

Do not report before you see the page. SVG paths written by hand are often wrong in a way that only a
picture shows: a shape off the tile, a handle on the wrong side, a line too thin.

Make a picture with a headless browser, then read the picture. On Windows:

```powershell
$edge = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
& $edge --headless=new --disable-gpu --hide-scrollbars --window-size=1100,5200 "--screenshot=<temp>\icons.png" "file:///<path>/icon-ideas.html" | Out-Null
```

Chrome takes the same flags. Make the window tall enough for all the cards (about 500 px per card).
Put the picture in a temp folder, not in the project.

A number after `#` picks a colour set at load: `icon-ideas.html#2` shows the third set. Use it to check
every colour set, because a headless browser cannot click the buttons.

Fix what looks wrong and make the picture again.

### 7. Report

Tell the user the file path, the list of ideas with one line each, your pick with the reason, and that they
must open the file and tell you the idea and the colour they like. Say plainly what you did not check.

## Stage 2: Change The Pick

The user will ask for small changes: "shift it right 1 pixel", "add a third line", "the steam is too light",
"try the orange from the other set".

- Change the symbol or the colour set in the same page. Do not make a new file.
- "1 pixel" means 1 unit of the 64 grid unless the user says a size. Say this in the report, because at
  16 px one unit is a quarter of a pixel.
- To move the whole picture, wrap it in `<g transform="translate(x y)">` and leave the tile where it is.
- Make the picture again and look at it before you report.

## Stage 3: Make The Real App Icon

Do this only when the user asks ("make the real icon", "use this one"). It changes the app, so the project's
rules for code changes apply (branch, version, tests).

1. **Find every place that shows the icon.** Search first, do not guess. Usual places: the platform icon
   files (desktop, taskbar, Start menu), the installer file's own icon, the title bar or header inside the
   app, a favicon, and the design system doc that describes the mark. Tell the user the list.
2. **Write one source SVG.** Take the picked symbol and put the literal colours of the picked colour set in
   it (no CSS classes, no variables). Every other icon file comes from this one file. Put it where the app
   can also load it, so the in-app mark and the platform icons can never differ.
3. **Make the platform files with the project's own tool.** For Tauri: `npx tauri icon <source.svg>`, then
   delete or ignore the `android` and `ios` folders it makes if the app does not use them. For other stacks,
   use what the project already uses. If an old script drew the old icon, replace it and update the
   `icon` command.
4. **Set the installer icon.** It is a separate setting in most tools and keeps a default icon if you do
   nothing. For Tauri with NSIS: `bundle.windows.nsis.installerIcon`.
5. **Put the mark in the app** where the old one was. Use the source SVG file. Start at 24 px in a title
   bar; 16 px looks small next to text.
6. **Update the docs** that describe the old mark, and remove text that describes it.
7. **Check.** Look at one of the made files (the 128 px PNG). Run the project's lint and tests. If the user
   wants an installer, build it and read the icon out of the installer file to confirm it.
8. **Report.** Say that Windows keeps a copy of old icons, so the old one can show for a while.

## What Good Output Looks Like

- The page opens from the file with no server and no network.
- Every idea from the user is on the page, plus at least 4 more.
- Every colour from the user is a button, plus at least 3 more.
- Each idea is clear at 16 px, or its note says that it is not.
- One idea has the `My Pick` tag, and the note says why.
- You looked at a picture of the page before you reported.
