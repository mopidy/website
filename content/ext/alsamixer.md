+++
title = "mopidy-alsamixer"

[extra]
type = "mixer"

[extra.dev]
github = "mopidy/mopidy-alsamixer"
github_actions = true
codecov = true
pep621 = true

[extra.dist]
pypi = "mopidy-alsamixer"
apt-debian = "mopidy-alsamixer"
apt-mopidy = "mopidy-alsamixer"
arch-aur = "mopidy-alsamixer"

[extra.compat.mopidy4]
status = "supported"
since = "3.0.0"
checked = 2026-09-16
+++

Extension for controlling volume on a Linux system using
[ALSA](https://www.alsa-project.org/).
