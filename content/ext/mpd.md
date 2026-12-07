+++
title = "mopidy-mpd"

[extra]
logo = "/media/ext/logo-mpd.png"
type = "frontend"

[extra.dev]
github = "mopidy/mopidy-mpd"
github_actions = true
codecov = true
pep621 = true

[extra.dist]
pypi = "mopidy-mpd"
apt-debian = "mopidy-mpd"
apt-mopidy = "mopidy-mpd"
arch-aur = "mopidy-mpd"
fedora = "mopidy-mpd"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-mpd"

[extra.compat.mopidy4]
status = "supported"
since = "4.0.0"
checked = 2026-09-16
+++

Frontend that provides a full MPD server implementation
to make Mopidy available from MPD clients.
