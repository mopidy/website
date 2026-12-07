+++
title = "mopidy-podcast"

[extra]
logo = "/media/ext/icon-podcast.svg"
type = "backend"

[extra.dev]
github = "tkem/mopidy-podcast"
github_actions = true
codecov = true

[extra.dist]
pypi = "mopidy-podcast"
apt-debian = "mopidy-podcast"
apt-mopidy = "mopidy-podcast"
arch-aur = "mopidy-podcast"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-podcast"

[extra.compat.mopidy4]
status = "supported"
since = "4.0.0"
checked = 2026-09-16
+++

Extension for browsing RSS feeds of podcasts and stream the episodes.

This extension lets you browse podcasts distributed as RSS feeds and play
individual episodes in a variety of audio formats. Podcasts are mapped to
albums, while podcast episodes are shown as tracks in Mopidy, with metadata
converted to Mopidy's native data model where applicable. OPML 2.0
subscription lists and directories are also supported for multi-level
browsing.
