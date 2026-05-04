# Codex Pets

A small farm of custom pets and avatars for Codex.

Want to add a pet? See [CONTRIBUTING.md](CONTRIBUTING.md).

## Pets

| Pet | Description | Install folder |
| --- | --- | --- |
| [Bolt](pets/bolt) | A cheerful yellow Labrador-style Codex pet. | `pets/bolt` |

![Bolt action preview](previews/bolt-actions-contact.png)

## Install A Pet

Download a pet folder and place it in your Codex pets directory:

```text
~/.codex/pets/<pet-id>/
```

For Bolt, the final folder should look like this:

```text
~/.codex/pets/bolt/
  pet.json
  spritesheet.webp
```

Restart Codex after copying the folder, then select the pet from the custom pets list.

## Download

The ready-to-install Bolt zip is available at:

```text
dist/bolt-codex-pet.zip
```

Unzip it and move the `bolt` folder into `~/.codex/pets/`.

For the Codex VS Code extension, use:

```text
dist/bolt-codex-avatar.zip
```

Unzip it and move the `bolt` folder into `~/.codex/avatars/`.

## Pet Format

Each pet folder contains:

- `pet.json`: pet metadata used by Codex.
- `spritesheet.webp`: a `1536x1872` transparent spritesheet with 8 columns and 9 action rows.

VS Code avatar folders use the same spritesheet format and metadata shape, but the manifest file is named `avatar.json` and lives under `~/.codex/avatars/<avatar-id>/`.
