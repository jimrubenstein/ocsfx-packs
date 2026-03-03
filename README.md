# OpenCode SFX Theme Packs

Sound theme packs for [OpenCode SFX](https://github.com/jimrubenstein/opencode-sfx).

## Install a theme pack

Requires [OpenCode SFX](https://github.com/jimrubenstein/opencode-sfx) to be installed first.

### One-liner

```bash
opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/marine.tgz
```

Replace `marine` with any theme name from the list below.

### Then reload in your AI coding agent

```
/sfx reload
/sfx change marine
```

Or just `/sfx change` with no argument to randomly pick one of your installed themes.

## Available Packs

### StarCraft

| Theme | Unit | Install |
|-------|------|---------|
| `marine` | Terran infantry | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/marine.tgz` |
| `ghost` | Psionic operative | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/ghost.tgz` |
| `siege-tank` | Arclite siege tank | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/siege-tank.tgz` |
| `battlecruiser` | Capital ship | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/battlecruiser.tgz` |
| `wraith` | Terran starfighter | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/wraith.tgz` |
| `scv` | Construction vehicle | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/scv.tgz` |
| `firebat` | Flame trooper | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/firebat.tgz` |
| `goliath` | Assault walker | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/goliath.tgz` |
| `vulture` | Hoverbike rider | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/vulture.tgz` |
| `dropship` | Transport pilot | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/dropship.tgz` |
| `science-vessel` | Research vessel | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/science-vessel.tgz` |
| `advisor` | Base announcements | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/advisor.tgz` |
| `raynor` | Jim Raynor | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/raynor.tgz` |
| `kerrigan` | Sarah Kerrigan | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/kerrigan.tgz` |
| `duke` | General Duke | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/duke.tgz` |
| `comedy` | Annoyed unit quotes | `opencode-sfx install https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/comedy.tgz` |

### Install all StarCraft themes

```bash
for theme in marine ghost siege-tank battlecruiser wraith scv firebat goliath vulture dropship science-vessel advisor raynor kerrigan duke comedy; do
  opencode-sfx install "https://github.com/jimrubenstein/ocsfx-packs/raw/main/starcraft/$theme.tgz"
done
```

## Theme pack format

A theme pack is a `.tgz` (or `.zip`) archive containing:

```
themes/<key>.yaml     Theme definition (sounds, names, descriptions)
sounds/*.mp3          Sound files referenced by the theme
INSTALL.md            Install instructions (optional)
```

The `opencode-sfx install` command handles downloading, extracting, placing sounds in the correct directory, rewriting YAML references, and clearing the theme cache.

## Creating your own theme packs

1. Create a theme YAML and gather sound files
2. Package them:

```bash
mkdir -p mytheme/themes mytheme/sounds
cp mytheme.yaml mytheme/themes/
cp *.mp3 mytheme/sounds/
cd mytheme && tar czf ../mytheme.tgz themes/ sounds/
```

3. Host the `.tgz` file anywhere (GitHub, S3, your own server)
4. Install with: `opencode-sfx install <url>`
