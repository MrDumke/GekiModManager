# Making mods

Press **Create package**, choose the folder with your files and fill in the form. Leave the update address empty if you do not host updates.

![Creating a package](images/create.png)

## Files

Each file is named after the asset it replaces: eight hexadecimal digits, then anything after a dot, dash, underscore or space.
These are all considered equivalent.

- `99CA9AA4.mesh`
- `99CA9AA4_body.mesh`
- `0x99CA9AA4.mesh`
- `0001F3E399CA9AA4.mesh`
- `00008462_0001F3E399CA9AA4.mesh` 

The contents must be the finished game file, neither compressed nor encrypted. Pictures, text files and model sources (`.png`, `.jpg`, `.txt`, `.md`, `.json`, `.gltf`, `.bin`, `.blend`) are ignored.

The manager refuses a package that:

- replaces the same asset twice. If you offer variants, make one package for each.
- replaces the game's table of contents, its list of files or another file its updater relies on.
- replaces a file with a different kind of file.

## mod.json

```json
{
  "id": "masked-saiyan",
  "name": "Masked Saiyan",
  "version": "1.0",
  "author": "Your name",
  "description": "Replaces Bardock's outfit in his base form.",
  "website": "https://example.com/masked-saiyan",
  "updateUrl": "https://example.com/masked-saiyan/update.json"
}
```

| Field | Needed | Notes |
| --- | --- | --- |
| `id` | Recommended | Up to 60 lowercase letters, digits, `.`, `-` or `_`. **Never change it**: a package with the same id updates the installed mod. Made from the name if missing. |
| `name` | Yes | Shown in the list |
| `version` | Recommended | Compared number by number, so 1.10 is newer than 1.9, and 1.0 is newer than 1.0-beta. `1.0` if missing. |
| `author`, `description`, `website` | No | Shown beside the list |
| `updateUrl` | No | See below |

Without a `mod.json` the file or folder name becomes the mod's name.

## Offering updates

Put a small JSON file at the `updateUrl` address and change it for each release:

```json
{
  "version": "1.1",
  "url": "https://example.com/masked-saiyan/masked-saiyan-1.1.gekimod",
  "sha256": "64 hexadecimal digits",
  "notes": "Fixes the colour of the belt."
}
```

- Both addresses must start with `https://`. They may redirect, but only to another `https://` address.
- The package may be at most 500 MB. Players can still install a larger one from a file.
- `version` must be higher than the one in the player's installed mod, and should match the `version` in the new package's `mod.json`.
- `sha256` is required. The download is thrown away if it does not match. Get it again each time you rebuild the package:

```powershell
(Get-FileHash masked-saiyan-1.1.gekimod).Hash
```

- The package must contain the same `id`.
- `notes` is optional. Players see it before they download.
