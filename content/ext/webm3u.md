+++
title = "mopidy-webm3u"

[extra]
type = "backend"

[extra.dev]
github = "mgoltzsche/mopidy-webm3u"

[extra.dev.github_actions]
workflow = "workflow.yml"

[extra.dist]
pypi = "mopidy-webm3u"

[extra.compat.mopidy4]
status = "unknown"
note = "Install `requests` too. Playlists play, but listing the items of a playlist does not work."
checked = 2026-12-28
+++

A backend for loading M3U playlists from an HTTP server.
For example it allows you to browse and listen to the playlists within your [Beets](https://beets.io/) music library, through Beets' [webm3u](https://github.com/mgoltzsche/beets-webm3u) plugin.
