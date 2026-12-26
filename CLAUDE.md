# Notes for agents working here

## Game installs (moved 2026-11-12)

The author moved Starmaker Story to a new place, under an
opaque folder name. Where it is now is in a single local file outside every repository, shared by all the SMS*
repos and never committed: `%USERPROFILE%\.sms\game.props` (`StarmakerGame` is the author's game; the
`Starmaker*Test` properties are the other repos' test copies).

- `SMSJosefStory.csproj` imports it: a Debug build goes into `$(StarmakerGame)\BepInEx\plugins\`, or into
  `bin\Debug\` on a machine without that file. If the game moves, change that file only.
- **Never write that path into a tracked file**, a commit message or anything pushed: name the property instead.
  Don't rename the folder.

## No game files in this repository (2026-12-26)

- `Libraries` and `SMSJosefStory/Reference Only (DO NOT MODIFY)` hold the game's own files. They were taken out of the
  public repository and are in `.gitignore`: never add them, or any other DLL or unpacked code of the game, again.
- The build reads the DLLs from the installed game (`$(StarmakerGame)`), BepInEx and Harmony from its `BepInEx\core`.
  `Libraries` is only the fallback on a PC without the game.
- Check a change with a Release build (`bin\Release\`). A Debug build puts the mod into the author's own game.

## Discord release posts

Every release posted on the Discord server follows one template shared by all of the author's projects:
`..\Discord posts\TEMPLATE.md` (beside this repository). In short: under 2000 characters, every change a player
could notice on its own line, said in the simplest words, the fixed headings and emoji, no code or internals. Write
the post as `..\Discord posts\posts\<Project> <version>.md`, check it with
`python "..\Discord posts\check_post.py" "<post>" --changes <number of changes>` until it passes (`--copy` puts it
on the clipboard), and hand it to the author, who posts it. The repo's CHANGELOG.md stays the detailed version.
