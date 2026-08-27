# How to Submit a Soundtrack

You can add a missing soundtrack link, or correct an existing one, entirely in the browser — no Git install, no command line.

## 1. Find or start your file

- **Check [`missing/`](https://github.com/OSTDB/soundtracks/tree/main/missing) first.** It's auto-populated with a placeholder file per game that has no soundtrack yet, named `missing/<igdb_id>-<name>.json`, with the IGDB ID and game name already filled in. Use GitHub's file search (press `t` on the repo page, or use the search box in the `missing/` folder) to find your game quickly.
- **If your game isn't in `missing/`** — either it already has a soundtrack, or it hasn't been scanned in yet — start from [`submissions/TEMPLATE.json`](https://github.com/OSTDB/soundtracks/blob/main/submissions/TEMPLATE.json) instead.

## 2. Edit the file

Click the **pencil (✎) icon** in the top right of the file view.

- If you started from `missing/`, edit that file directly.
- If you started from `TEMPLATE.json`, GitHub will ask you to name the new file when you commit — rename it to something like `submissions/1234-example-game.json` (IGDB ID + short name).

Fill in the fields:

| Field | Required | Description |
|---|---|---|
| `igdb_id` | yes | The game's numeric IGDB ID (already filled in if you started from `missing/`) |
| `game_name` | yes | Game name |
| `album_name` | yes | Soundtrack/album name |
| `spotify_url` | at least one of these three | Spotify album URL |
| `apple_music_url` | at least one of these three | Apple Music album URL |
| `album_link_url` | at least one of these three | [album.link](https://album.link) URL |
| `album_cover_url` | yes | Album cover art URL (the soundtrack's own cover, not the game's box art — that's fetched automatically from IGDB) |

Leave a field as `""` if it doesn't apply — don't delete it. Delete the `_readme` line before committing; it's just a note.

**Don't know the IGDB ID?** Find the game on [ostdb.net](https://ostdb.net), open its page, click **"Submit soundtrack for `<game>`"** — the number after `?igdb=` in that URL is your `igdb_id`. If the game isn't on ostdb.net at all, use the [website submit form](https://ostdb.net/submit) instead, or just fill in the name and open the PR anyway — an admin can resolve the ID during review.

## 3. Open the pull request

Scroll down to "Commit changes," choose **"Create a new branch and start a pull request,"** click **Propose changes**, then **Create pull request**.

An automated check (**Submission validation**) runs on your PR and tells you right away if a required field is missing or a URL is malformed — fix and push again to the same branch if it fails.

## 4. What happens after

- A maintainer reviews and merges the PR.
- The file is picked up automatically and added to the review queue on [ostdb.net](https://ostdb.net) — it is **not published immediately**. An admin still approves it, same as a submission made through the website.
- Only after approval does a bot remove your file from `missing/` or `submissions/` in a follow-up commit. Until then, the file staying there is expected, not an error.

## Adding another soundtrack, or correcting one that already exists

You don't need any internal ID for this — just match on `igdb_id` and `album_name`:

- **Same `igdb_id`, new `album_name`** → adds a new soundtrack alongside existing ones (e.g. a second volume or a DLC OST).
- **Same `igdb_id`, same `album_name`** (character-for-character, matching an existing approved entry) → treated as a correction to that entry instead of a duplicate.

Always create a **new** file in `submissions/` for this (copy `TEMPLATE.json`, name it however you like) — never edit an already-merged submission file, since those get deleted by the bot right after they're processed. A game that already has a soundtrack won't have a file in `missing/`, so use `TEMPLATE.json` for additions/corrections.

See [SUBMITTING.md](https://github.com/OSTDB/soundtracks/blob/main/SUBMITTING.md) in the repo for the full reference version of these instructions.
