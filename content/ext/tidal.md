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
status = "in-progress"
note = "Mopidy 4 starts with this extension, but not everything works."
links = ["https://github.com/EbbLabs/mopidy-tidal/issues/152"]
checked = 2026-09-16
+++

Extension for playing music from the
[TIDAL](https://tidal.com/) music streaming service.