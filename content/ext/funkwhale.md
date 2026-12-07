+++
title = "mopidy-funkwhale"

[extra]
logo = "/media/ext/logo-funkwhale.svg"
type = "backend"

[extra.dev.gitlab]
instance = "https://dev.funkwhale.audio"
repo = "funkwhale/mopidy"

[extra.dist]
pypi = "mopidy-funkwhale"

[extra.compat.mopidy4]
status = "unsupported"
note = "This extension cannot be installed on the Python version that Mopidy 4 needs."
checked = 2026-09-16
+++

A backend for playing music from a
[Funkwhale Server](https://funkwhale.audio/) library.
