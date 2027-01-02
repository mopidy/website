+++
title = "mopidy-soundcloud"

[extra]
service = "SoundCloud"
logo = "/media/ext/icon-soundcloud.svg"
type = "backend"

[extra.dev]
github = "mopidy/mopidy-soundcloud"
github_actions = true
codecov = true
pep621 = true

[extra.dist]
pypi = "mopidy-soundcloud"
apt-debian = "mopidy-soundcloud"
apt-mopidy = "mopidy-soundcloud"
arch-aur = "mopidy-soundcloud"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-soundcloud"

[extra.oauth]
endpoint = "https://secure.soundcloud.com/connect?client_id=93e33e327fd8a9b77becd179652272e2&scope=non-expiring&response_type=code_and_token&redirect_uri=https://www.mopidy.com/soundcloud_callback"
origin = "https://mopidy.com"
intro = """
**Warning: SoundCloud authentication is broken.** SoundCloud has changed how
apps authenticate, so the button below no longer gives you a working token.
Tokens that worked before can also be rejected. See
[mopidy-soundcloud#138](https://github.com/mopidy/mopidy-soundcloud/issues/138)
for details.
"""

[extra.oauth.button]
style = "background-color: #FF3300; color: #FFF"

[extra.oauth.button.logo]
url = "https://unpkg.com/simple-icons@latest/icons/soundcloud.svg"
style = "filter: invert(1)"

[extra.oauth.config]
soundcloud = ["auth_token"]

[extra.compat.mopidy4]
status = "supported"
since = "4.0.0"
checked = 2026-09-16
+++

A backend for playing music from the
[SoundCloud](https://soundcloud.com/) service.
