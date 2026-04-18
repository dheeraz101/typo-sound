# Typo Sound

Typo Sound is an Obsidian plugin that plays a short sound after you press space and the previous word is marked by Obsidian spellcheck as a typo.

## What it does

- Uses Obsidian's built-in spellcheck markers
- Lets you enable or disable the sound
- Includes settings for delay, cooldown, and volume
- Bundles the audio into `main.js`, so releases do not depend on extra asset files

## Usage

1. Enable spellcheck in Obsidian.
2. Install and enable Typo Sound.
3. Type normally in a note.
4. When you press space after a misspelled word, the plugin plays a short sound.

## Development

```bash
npm install
npm run build
```

Release files:

- `manifest.json`
- `main.js`
- `versions.json`

## Publishing Notes

Before publishing to GitHub, make sure the repository includes source files plus the built release files listed above.

Before submitting to the Obsidian community plugin list, you will also want:

- a public GitHub repository
- a GitHub release whose tag matches the version in `manifest.json`
- the release assets `manifest.json` and `main.js`
