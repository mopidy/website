+++
title = "mopidy-subidy"

[extra]
logo = "/media/ext/logo-subidy.png"
type = "backend"

[extra.dev]
github = "Prior99/mopidy-subidy"
circleci = true
codecov = true

[extra.dist]
arch-aur = "mopidy-subidy"
pypi = "mopidy-subidy"

[extra.compat.mopidy4]
status = "unknown"
note = "Mopidy 4 starts with this extension if you install `setuptools<81` too. Playing music is not confirmed."
checked = 2026-12-28
+++

A backend for playing music from a
[Subsonic-compatible Music Server](http://www.subsonic.org/pages/api.jsp).

Software compatible with the Subsonic API includes:

- [Subsonic](http://www.subsonic.org)
- [Airsonic](https://github.com/airsonic/airsonic)
- [Navidrome](https://github.com/deluan/navidrome)
- [Funkwhale](https://funkwhale.audio) (also see mopidy-funkwhale)
