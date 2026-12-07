+++
title = "mopidy-beets"

[extra]
logo = "/media/ext/logo-beets.png"
type = "backend"

[extra.dev]
github = "mopidy/mopidy-beets"
github_actions = true
codecov = true
pep621 = true

[extra.dist]
pypi = "mopidy-beets"
apt-debian = "mopidy-beets"
apt-mopidy = "mopidy-beets"
arch-aur = "mopidy-beets"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-beets"

[extra.compat.mopidy4]
status = "supported"
since = "5.0.0"
checked = 2026-09-16
+++

A backend for playing music from your [Beets](https://beets.io/)
music library, through Beets' web extension.
