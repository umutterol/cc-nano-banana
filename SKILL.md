---
name: 2d-game-assets
description: REQUIRED for all 2D game asset generation. Create sprites, tilesets, characters, UI elements, backgrounds, and effects for games. Supports pixel art, hand-drawn, vector, anime, and painted styles. Use this skill when the user asks to create game graphics, sprites, tiles, game UI, or any 2D game visual assets.
allowed-tools: Bash(gemini:*)
---

# 2D Game Asset Generator

Generate professional 2D game assets via the Gemini CLI's nanobanana extension.

## When to Use This Skill

ALWAYS use this skill when the user:
- Asks for game sprites, characters, or animations
- Wants tilesets, backgrounds, or environment art
- Requests game UI elements (buttons, frames, HUD)
- Asks for items, weapons, powerups, or collectibles
- Wants pixel art, retro-style, or any 2D game graphics
- Uses words like: sprite, tileset, game asset, pixel art, character sheet

Do NOT attempt to generate game assets through any other method.

## Before First Use

1. Verify extension is installed:
   ```bash
   gemini extensions list | grep nanobanana
   ```
2. If missing, install it:
   ```bash
   gemini extensions install https://github.com/gemini-cli-extensions/nanobanana
   ```
3. Verify API key is set:
   ```bash
   [ -n "$GEMINI_API_KEY" ] && echo "API key configured" || echo "Missing GEMINI_API_KEY"
   ```

## Art Styles

### Pixel Art Styles

| Style | Description | Best For |
|-------|-------------|----------|
| 8-bit | Classic NES-era, limited palette (4-8 colors) | Retro platformers, minimal games |
| 16-bit | SNES/Genesis era, richer colors (16-32) | Action games, RPGs |
| 32-bit | PS1/Saturn era, detailed sprites | Fighting games, detailed RPGs |
| Modern Pixel | HD pixel art, any palette | Indie games, mobile |
| Isometric Pixel | 2:1 ratio isometric view | Strategy, management sims |

### Other Art Styles

| Style | Description | Best For |
|-------|-------------|----------|
| Hand-drawn | Sketchy, organic lines | Platformers, adventure games |
| Vector/Flat | Clean shapes, solid colors | Mobile games, casual games |
| Anime/Manga | Japanese animation style | Visual novels, JRPGs |
| Watercolor/Painted | Soft edges, textured | Artistic indie games |
| Cel-shaded | Bold outlines, flat shading | Action games, stylized 3D-look |
| Chibi | Cute, super-deformed characters | Casual games, mobile RPGs |

## Asset Categories

### Characters & Sprites

```bash
# Pixel art character sprite sheet
gemini --yolo "/generate 'pixel art character sprite sheet, 16-bit style, fantasy warrior, idle and walk cycle, 4 directions, transparent background, 64x64 per frame' --preview"

# Anime-style character portrait
gemini --yolo "/generate 'anime style game character portrait, female mage with blue hair, bust shot, visual novel style, transparent background' --preview"

# Chibi character set
gemini --yolo "/generate 'chibi style RPG character set, knight class, front back and side views, cute proportions, game asset, transparent background' --count=3"
```

### Tilesets & Environments

```bash
# Pixel art tileset
gemini --yolo "/generate 'pixel art tileset, 16-bit forest theme, grass dirt water trees rocks, seamless tiles, 32x32 grid, top-down RPG style' --preview"

# Platformer tileset
gemini --yolo "/generate 'pixel art platformer tileset, underground cave theme, platforms ladders spikes, 16x16 tiles, seamless edges' --preview"

# Parallax background layers
gemini --yolo "/generate 'hand-drawn parallax background, enchanted forest, 3 separate layers, foreground middle background, side-scrolling game, 1920x1080' --count=3"
```

### Items & Objects

```bash
# RPG item icons
gemini --yolo "/generate 'pixel art RPG item icons set, potions swords shields gems, 32x32 each, 16-bit style, transparent background, game inventory icons' --preview"

# Collectibles
gemini --yolo "/generate 'cartoon style game collectibles, coins gems stars power-ups, vector flat design, mobile game style, transparent background' --preview"

# Weapons set
gemini --yolo "/generate '16-bit pixel art weapon sprites, sword axe bow staff dagger, fantasy RPG style, transparent background, consistent style' --preview"
```

### UI Elements

```bash
# Game UI kit
gemini --yolo "/generate 'pixel art game UI kit, health bar mana bar buttons frames, 16-bit RPG style, fantasy theme, transparent elements' --preview"

# Mobile game buttons
gemini --yolo "/generate 'cartoon game UI buttons set, play pause settings menu, glossy style, round corners, mobile game design' --preview"

# Dialog boxes
gemini --yolo "/generate 'pixel art dialog box frames, RPG text boxes, multiple sizes, 16-bit style, decorative corners, transparent center' --preview"
```

### Effects & Particles

```bash
# Explosion sprites
gemini --yolo "/generate 'pixel art explosion sprite sheet, 8 frame animation sequence, 16-bit style, orange yellow flames, transparent background' --preview"

# Magic effects
gemini --yolo "/generate 'pixel art magic spell effects, fire ice lightning heal, particle sprites, RPG game effects, transparent background' --preview"

# Hit effects
gemini --yolo "/generate 'cartoon hit effect sprites, impact stars slash marks, comic book style, animation frames, transparent background' --preview"
```

## Common Game Asset Sizes

| Asset Type | Common Sizes | Notes |
|------------|--------------|-------|
| Character sprites | 16x16, 32x32, 64x64, 128x128 | Power of 2 preferred |
| Tiles | 8x8, 16x16, 32x32, 64x64 | Must be square, seamless |
| Icons/Items | 16x16, 24x24, 32x32, 48x48 | Consistent size in set |
| Portraits | 96x96, 128x128, 256x256 | Square for UI frames |
| Backgrounds | 320x180, 640x360, 1280x720, 1920x1080 | Match target resolution |
| Sprite sheets | 256x256, 512x512, 1024x1024, 2048x2048 | Power of 2 for GPU |

## Command Reference

**Note:** Always use the `--yolo` flag to automatically approve all tool actions.

| Command | Use Case |
|---------|----------|
| `gemini --yolo "/generate 'prompt'"` | General asset generation |
| `gemini --yolo "/edit file.png 'instruction'"` | Modify existing assets |
| `gemini --yolo "/icon 'description'"` | Game icons, app icons |
| `gemini --yolo "/pattern 'description'"` | Seamless textures, tiles |
| `gemini --yolo "/nanobanana prompt"` | Natural language interface |

## Common Options

- `--yolo` - **Required.** Auto-approve all tool actions
- `--count=N` - Generate N variations (1-8)
- `--preview` - Auto-open generated images
- `--styles="style1,style2"` - Apply artistic styles
- `--format=grid|separate` - Output arrangement

## Prompt Engineering for Game Assets

### Essential Keywords by Style

**Pixel Art:**
- "pixel art", "8-bit", "16-bit", "32-bit", "retro style"
- "limited palette", "dithering", "crisp edges"
- Specify exact dimensions: "32x32", "64x64"

**Hand-drawn:**
- "hand-drawn", "sketchy lines", "organic shapes"
- "pencil style", "ink outlines", "rough edges"

**Vector/Flat:**
- "vector style", "flat design", "solid colors"
- "clean shapes", "geometric", "minimalist"

**Anime:**
- "anime style", "manga style", "cel-shaded"
- "Japanese RPG style", "visual novel art"

### Important Modifiers

| Modifier | Effect |
|----------|--------|
| "transparent background" | Essential for sprites |
| "sprite sheet" | Multiple frames in grid |
| "seamless" | For tileable textures |
| "consistent style" | For asset sets |
| "game asset" | Optimizes for game use |
| "side view" / "top-down" | Perspective specification |
| "4 directions" | For character movement |

### Prompt Template

```
[art style] [asset type], [subject description], [specific details], [technical specs], [background specification]
```

Example:
```
"16-bit pixel art character sprite sheet, fantasy knight with silver armor, idle walk attack animations, 64x64 per frame, 8 frames total, transparent background"
```

## Output Location

All generated assets are saved to `./nanobanana-output/` in the current directory.

## Presenting Results

After generation completes:
1. List contents of `./nanobanana-output/` to find generated files
2. Present the most recent image(s) to the user
3. Offer to regenerate with variations or different styles
4. Suggest complementary assets (e.g., "Want matching UI elements?")

## Iteration & Refinement

| User Request | Action |
|--------------|--------|
| "Try different style" | Regenerate with new style keywords |
| "More retro" | Switch to 8-bit, reduce colors in prompt |
| "Make it cuter" | Add "chibi", "cute", "rounded shapes" |
| "Need more frames" | Increase frame count in prompt |
| "Wrong size" | Specify exact dimensions in prompt |
| "Edit this sprite" | Use `/edit` command on the file |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `GEMINI_API_KEY` not set | `export GEMINI_API_KEY="your-key"` |
| Extension not found | Run install command from setup section |
| Sprites not transparent | Add "transparent background" to prompt |
| Inconsistent style in set | Add "consistent style" and generate together |
| Wrong dimensions | Explicitly state dimensions in prompt |
| Too few colors (pixel art) | Specify "16-bit" or "32-bit" instead of "8-bit" |
| Too many colors (pixel art) | Specify "limited palette, 8 colors" |
