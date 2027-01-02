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
intro = """
Mopidy-Spotify 5.1 and newer needs your approval two times: one time for your
library and search, and one time for playback. Run these commands before you
start Mopidy, and follow the instructions:

```sh
mopidy spotify auth webapi
mopidy spotify auth playback
```

If Mopidy runs as a system service, replace `mopidy` with `sudo mopidyctl`. You
can run the commands over SSH, and open the links on any device.

See [the README](https://github.com/mopidy/mopidy-spotify#configuration) for
all the steps, and for what to do if it stops working.

### Mopidy-Spotify 5.0 and older

Older versions use our legacy authorization server for your library and search.
We recommend that you upgrade to 5.1 and use the commands above. If you cannot
upgrade, use the button below to get a `client_id` and a `client_secret`.
"""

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
