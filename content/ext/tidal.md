+++
title = "mopidy-tidal"

[extra]
service = "Tidal"
logo = "/media/ext/icon-tidal.svg"
type = "backend"

[extra.dev]
github = "EbbLabs/mopidy-tidal"
codecov = true

[extra.dev.github_actions]
workflow = "test.yml"

[extra.dist]
pypi = "mopidy-tidal"
arch-aur = "python-mopidy-tidal"

[extra.compat.mopidy4]
status = "supported"
since = "0.3.14"
checked = 2026-12-28
+++

Extension for playing music from the
[TIDAL](https://tidal.com/) music streaming service.