+++
title = "mopidy-bandcamp"

[extra]
type = "backend"
logo = "/media/ext/icon-bandcamp.svg"

[extra.dev]
github = "impliedchaos/mopidy-bandcamp"
codecov = true

[extra.dev.github_actions]
workflow = "CI.yml"

[extra.dist]
pypi = "mopidy-bandcamp"
arch-aur = "mopidy-bandcamp"

[extra.compat.mopidy4]
status = "unreleased"
note = "Albums come up empty."
links = ["https://github.com/impliedchaos/mopidy-bandcamp/issues/26"]
checked = 2026-09-16
+++

A backend for searching, browsing, and playing the free 128kbps MP3 streams from
[bandcamp](https://www.bandcamp.com/).
