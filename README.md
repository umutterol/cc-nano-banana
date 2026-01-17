# 2D Game Assets

A Claude Code skill for generating 2D game assets using the Gemini CLI's nanobanana extension.

## Features

- **Pixel Art Generation** - Create 8-bit, 16-bit, 32-bit, and modern pixel art
- **Character Sprites** - Generate sprite sheets with animations and multiple directions
- **Tilesets** - Create seamless tiles for platformers, top-down RPGs, and more
- **Game UI** - Design health bars, buttons, dialog boxes, and HUD elements
- **Items & Objects** - Generate weapons, potions, collectibles, and powerups
- **Effects & Particles** - Create explosions, magic effects, and hit animations
- **Backgrounds** - Generate parallax layers and environment art

## Supported Art Styles

| Style | Description |
|-------|-------------|
| **8-bit Pixel** | Classic NES-era, limited palette |
| **16-bit Pixel** | SNES/Genesis era, richer colors |
| **32-bit Pixel** | Detailed sprites, larger palette |
| **Modern Pixel** | HD pixel art, any palette |
| **Isometric** | 2:1 ratio isometric view |
| **Hand-drawn** | Sketchy, organic lines |
| **Vector/Flat** | Clean shapes, solid colors |
| **Anime/Manga** | Japanese animation style |
| **Watercolor** | Soft edges, textured |
| **Chibi** | Cute, super-deformed characters |

## Prerequisites

1. **Gemini CLI** - Install from [gemini-cli](https://github.com/google-gemini/gemini-cli)
2. **Gemini API Key** - Get one from [Google AI Studio](https://aistudio.google.com/)
3. **nanobanana extension** - Installed via Gemini CLI

## Installation

### 1. Install the Gemini CLI

```bash
npm install -g @anthropic-ai/gemini-cli
```

### 2. Set your API key

```bash
export GEMINI_API_KEY="your-api-key"
```

### 3. Install the nanobanana extension

```bash
gemini extensions install https://github.com/gemini-cli-extensions/nanobanana
```

### 4. Install this skill

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/2d-game-assets
cp SKILL.md ~/.claude/skills/2d-game-assets/
```

Or clone this repository directly:

```bash
git clone https://github.com/your-username/cc-2d-game-assets ~/.claude/skills/2d-game-assets
```

## Usage

Once installed, Claude Code will automatically use this skill when you ask for game asset generation. Examples:

- "Create a 16-bit pixel art character sprite with walk animation"
- "Generate a forest tileset for a top-down RPG"
- "Make pixel art UI elements for my game"
- "Design some 8-bit style weapon icons"
- "Create an anime-style character portrait for a visual novel"

## Asset Categories

| Category | Examples |
|----------|----------|
| **Characters** | Sprite sheets, portraits, enemy sprites |
| **Tilesets** | Terrain, platforms, walls, decorations |
| **Items** | Weapons, armor, potions, keys, coins |
| **UI Elements** | Health bars, buttons, frames, menus |
| **Effects** | Explosions, magic, particles, impacts |
| **Backgrounds** | Parallax layers, skyboxes, environments |

## Common Sizes

| Asset Type | Recommended Sizes |
|------------|-------------------|
| Character sprites | 16x16, 32x32, 64x64, 128x128 |
| Tiles | 8x8, 16x16, 32x32, 64x64 |
| Icons | 16x16, 24x24, 32x32, 48x48 |
| Portraits | 96x96, 128x128, 256x256 |
| Backgrounds | 320x180, 640x360, 1280x720, 1920x1080 |

## Output

Generated assets are saved to `./nanobanana-output/` in your current working directory.

## License

MIT

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
