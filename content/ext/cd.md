+++
title = "mopidy-cd"

[extra]
logo = "/media/ext/icon-cd.svg"
type = "backend"

[extra.dev]
github = "antosart/mopidy-cd"

[extra.dist]
pypi = "mopidy-cd"
arch-aur = "mopidy-cd-git"

[extra.compat.mopidy4]
status = "unsupported"
note = "Mopidy 4 does not load this extension. It needs an older Python version."
checked = 2026-09-16
+++

Backend for playing audio CDs. Track metadata is looked up via
[MusicBrainz](https://musicbrainz.org/).
