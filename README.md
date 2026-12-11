# Dreamy

Dreamy is a private dream journal that runs entirely in your browser. There's no account, no server and no tracking. It's one HTML file.

## Features

- **Record** tonight's dream with a title, date, full description, mood, vividness, sleep quality, lucid/recurring/nightmare flags, tags and waking thoughts
- **Memory-jog prompts** to help you recall details
- **Auto-saved drafts**, so a half-written dream survives a closed tab
- **Journal**: browse past dreams, search the full text, filter by mood, tag or type, and sort
- **Calendar**: a month view showing which nights you recorded, with current and longest streaks. Click any day to read that night's dreams or add one
- **Insights**: a 6-month recall heatmap, mood breakdown, top tags, recurring words across dreams, and which nights you remember most
- **On this day**: dreams from the same date in earlier years
- **Backup**: export to JSON, import (merges with existing entries), or download everything as a readable Markdown file

Shortcut: **Ctrl/Cmd + Enter** saves while you're typing.

## Deploy on GitHub Pages

1. Create a new repository and upload everything in this folder, keeping the `icons/` folder as it is.
2. Go to **Settings → Pages**.
3. Under *Source*, choose **Deploy from a branch**, then pick `main` and `/ (root)`, then **Save**.
4. After a minute Dreamy is live at `https://<username>.github.io/<repo>/`.

## Add it to your phone

Open your Pages link on your phone, then choose **Share → Add to Home Screen** (iPhone) or **⋮ → Add to Home screen** (Android). Dreamy gets its moon-and-cloud icon and opens full screen like an app.

## Your data

Dreams are stored in your browser's `localStorage` for that site. That means:

- They stay on the device and browser you used. They don't sync between your phone and laptop.
- Clearing site data deletes them. **Export a backup now and then** from the Insights tab.
- To move dreams to another device, export there and import here.
- Anyone who can see the published page only sees an empty journal. Your entries never leave your browser.
