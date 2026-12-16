# Berkah Suite for GLPI: released versions

`versions.json` lists the latest final release of each suite plugin, by its GLPI
plugin directory. The suite's shared settings page (ConfigTab r10 and later) reads it
at most every 12 hours to show "Up to date" or "Update available" next to the
installed version. Release candidates are never listed.

Format: `{"schema": 1, "updated": "YYYY-MM-DD", "plugins": {"<directory>": {"version": "x.y.z"}}}`

Earlier revisions (r7 to r9) read the same file from `teguh-umar/pgn-glpi-suite-versions`,
which receives the same `versions.json` until no installation uses them.
