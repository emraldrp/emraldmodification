# Emrald Modification

The example addon to customize [Emrald](https://tryemrald.com), the roleplay gamemode for s&box.

It holds the default content of an Emrald server: its jobs, teams and their texts. Copy it, change what you want,
and publish it as your own addon to give your server its own jobs.

## Contents

Everything is in `Assets/addons/emraldmodification/`: every addon keeps its files in its own folder under
`addons/`, so they never collide with the game's or another addon's.

| Folder (in `Assets/addons/emraldmodification/`) | What |
|---|---|
| `data/jobs/` | Jobs (`.job`): team, salary, slots, access, weapons, outfits |
| `data/teams/` | Teams (`.team`): the groups of jobs shown in the job menu; a team with a parent (the police) shows in its parent's group (the public services) |
| `localization/emraldmodification.lang` | Titles and descriptions of the jobs and teams, every language in one file (s&box `.lang` format: key, then one text per language code) |

A definition's key is its file name (`police_officer.job` is the job `police_officer`). Doors reserved to a job,
spawn points and other addons refer to jobs and teams by these keys, so keep the names when you edit a file.

Special jobs are recognised by their flags, not their names: `default` (the job players start in), `mayor`,
`police`, `police_chief`, `hitman`, `medic`, `mechanic`. A server with no job flagged `default` starts players in a
built-in citizen job.

## Making your own

1. Copy this repository and open `emraldmodification.sbproj` in the s&box editor.
2. Change the project's organisation and ident to yours, and rename `Assets/addons/emraldmodification/` to your
   addon's name (update the path in the project's Resources too).
3. Edit, add or remove jobs and teams, and their texts in `localization/`.
4. Publish the addon and add it to your server.

## License

[MIT](LICENSE)
