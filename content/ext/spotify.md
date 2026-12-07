+++
title = "mopidy-spotify"

[extra]
service = "Spotify"
logo = "/media/ext/icon-spotify.svg"
type = "backend"

[extra.dev]
github = "mopidy/mopidy-spotify"
github_actions = true
codecov = true
pep621 = true

[extra.dist]
pypi = "mopidy-spotify"
apt-mopidy = "mopidy-spotify"
arch-aur = "mopidy-spotify"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-spotify"

[extra.oauth]
endpoint = "https://auth.mopidy.com/spotify/"

[extra.oauth.button]
style = "background-color: #1ED760; color: #FFF"

[extra.oauth.button.logo]
url = "https://unpkg.com/simple-icons@latest/icons/spotify.svg"
style = "filter: invert(1); width: 1.2rem"

[extra.oauth.config]
spotify = ["client_id", "client_secret"]

[extra.compat.mopidy4]
status = "supported"
since = "5.0.0"
checked = 2026-09-16
+++

Extension for playing music from the [Spotify](https://spotify.com/) music
streaming service.
