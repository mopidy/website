+++
title = "mopidy-pandora"

[extra]
logo = "/media/ext/icon-pandora.svg"
type = "backend"

[extra.dev]
github = "mopidy/mopidy-pandora"
github_actions = true
codecov = true
pep621 = true

[extra.dist]
pypi = "mopidy-pandora"
arch-aur = "mopidy-pandora"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-pandora"

[extra.compat.mopidy4]
status = "supported"
since = "2.0.0"
checked = 2026-09-16
+++

A backend for playing music from the
[Pandora](https://www.pandora.com/) music streaming and radio service.
