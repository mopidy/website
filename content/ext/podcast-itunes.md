+++
title = "mopidy-podcast-itunes"

[extra]
logo = "/media/ext/icon-podcast-itunes.svg"
type = "backend"

[extra.dev]
github = "tkem/mopidy-podcast-itunes"
github_actions = true
codecov = true

[extra.dist]
pypi = "mopidy-podcast-itunes"
apt-debian = "mopidy-podcast-itunes"
apt-mopidy = "mopidy-podcast-itunes"
arch-aur = "mopidy-podcast-itunes"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-podcast-itunes"

[extra.compat.mopidy4]
status = "supported"
since = "4.0.0"
checked = 2026-09-16
+++

This is an extension to the [mopidy-podcast](/ext/podcast/) backend that lets
you search and browse podcasts on [Apple Podcasts](https://podcasts.apple.com/),
using the [iTunes Search API](https://performance-partners.apple.com/search-api).
