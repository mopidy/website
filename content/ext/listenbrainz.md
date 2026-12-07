+++
title = "mopidy-listenbrainz"

[extra]
type = "frontend"
logo = "/media/ext/listenbrainz.svg"

[extra.dev]
github = "suaviloquence/mopidy-listenbrainz"
github_actions = true

[extra.dist]
pypi = "mopidy-listenbrainz"
arch-aur = "mopidy-listenbrainz"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-listenbrainz"

[extra.compat.mopidy4]
status = "supported"
since = "0.4.0"
checked = 2026-09-16
+++

Extension for recording song listens to [ListenBrainz](https://listenbrainz.org), a libre alternative to
Last.fm.  It also provides ListenBrainz-generated recommendation playlists to Mopidy.
