# Contributing Pets

Thanks for helping grow the Codex Pets farm. This repo is for custom Codex pets and avatars that other people can download, install, and use.

## How To Contribute

1. Fork this repo.
2. Create a new branch for your pet.
3. Add your pet under `pets/<pet-id>/`.
4. Add an avatar version under `avatars/<avatar-id>/` if it should work in the Codex VS Code extension.
5. Add a preview image under `previews/` if you have one.
6. Add a ready-to-install zip under `dist/` if you want users to download one file.
7. Update the root `README.md` pet table.
8. Open a pull request.

## Folder Structure

Each pet gets its own folder:

```text
pets/<pet-id>/
  pet.json
  spritesheet.webp
  README.md
```

VS Code avatars use a parallel folder:

```text
avatars/<avatar-id>/
  avatar.json
  spritesheet.webp
  README.md
```

Example:

```text
pets/bolt/
  pet.json
  spritesheet.webp
  README.md
```

If you include a zip, it should unzip into the pet folder itself:

```text
bolt-codex-pet.zip
  bolt/
    pet.json
    spritesheet.webp
    README.md
```

VS Code avatar zips should unzip into the avatar folder itself:

```text
bolt-codex-avatar.zip
  bolt/
    avatar.json
    spritesheet.webp
    README.md
```

## Pet ID Rules

Use a short, unique, lowercase folder name:

- Good: `bolt`, `pixel-pup`, `tiny-duck`
- Avoid spaces, uppercase letters, and special characters.
- The folder name should match the `id` in `pet.json`.

## pet.json Format

Use this shape:

```json
{
  "id": "your-pet-id",
  "displayName": "Your Pet Name",
  "description": "A short one-sentence description.",
  "spritesheetPath": "spritesheet.webp"
}
```

Requirements:

- `id` must be unique in this repo.
- `displayName` should be human-readable.
- `description` should be short and suitable for public display.
- `spritesheetPath` should normally be `spritesheet.webp`.

## avatar.json Format

VS Code custom avatars use the same metadata shape, but the file must be named `avatar.json` and live under `~/.codex/avatars/<avatar-id>/`.

```json
{
  "id": "your-avatar-id",
  "displayName": "Your Avatar Name",
  "description": "A short one-sentence description.",
  "spritesheetPath": "spritesheet.webp"
}
```

## Spritesheet Requirements

The spritesheet must be Codex-compatible. These requirements apply to both pets and avatars:

- File name: `spritesheet.webp`
- Size: `1536x1872`
- Format: WebP
- Mode: RGBA
- Background: transparent
- Layout: 8 columns by 9 rows
- Cell size: `192x208`

Rows should follow this order:

| Row | Action |
| --- | --- |
| 0 | `idle` |
| 1 | `running-right` |
| 2 | `running-left` |
| 3 | `waving` |
| 4 | `jumping` |
| 5 | `failed` |
| 6 | `waiting` |
| 7 | `running` |
| 8 | `review` |

Unused cells should be transparent.

## Pet README

Each pet should include a `README.md` with:

- Pet name
- Short description
- Preview image if available
- Install instructions

Basic install instructions:

```text
Copy this folder into ~/.codex/pets/<pet-id>/
Restart Codex.
Select the pet from Codex -> Settings -> Appearance -> Pets -> Custom Pets.
```

VS Code avatar install instructions:

```text
Copy this folder into ~/.codex/avatars/<avatar-id>/
Restart VS Code or refresh custom avatars.
Select the avatar from Codex extension -> Settings -> Appearance -> Avatar -> Custom avatars.
```

## Preview Images

Preview images are encouraged. Put them in `previews/` and link them from the root README and the pet README.

Use clear file names:

```text
previews/<pet-id>-actions-contact.png
previews/<pet-id>-preview.gif
```

## Content Rules

Only submit pets you have the right to share.

Allowed:

- Original characters
- Pets based on your own animals
- Public-domain or permissively licensed art, if the license allows redistribution
- AI-generated art that you have the right to publish

Do not submit:

- Copyrighted characters you do not own
- Brand mascots, logos, or trademarked characters you do not have permission to use
- Real people without permission
- Offensive, hateful, sexual, or harassing content
- Malware, scripts, executables, or files unrelated to the pet

## Pull Request Checklist

Before opening a PR, check:

- The pet has a unique folder under `pets/`.
- `pet.json` exists and matches the expected format.
- If included, the avatar has a unique folder under `avatars/`.
- If included, `avatar.json` exists and matches the expected format.
- `spritesheet.webp` exists and is `1536x1872`.
- The spritesheet has transparent background.
- The pet has a `README.md`.
- The root `README.md` pet table includes the new pet.
- Any zip in `dist/` unzips into the correct pet folder.

## Review Notes

Maintainers may ask for changes if:

- The pet does not load in Codex.
- The spritesheet format is wrong.
- The pet ID conflicts with an existing pet.
- The contribution includes unclear ownership or copyrighted material.
- The folder or zip structure makes installation confusing.
