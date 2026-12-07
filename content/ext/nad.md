+++
title = "mopidy-nad"

[extra]
logo = "/media/ext/logo-nad.png"
type = "mixer"

[extra.dev]
github = "mopidy/mopidy-nad"
github_actions = true
codecov = true
pep621 = true

[extra.dist]
pypi = "mopidy-nad"

[extra.dist.homebrew]
tap = "mopidy/mopidy"
formula = "mopidy-nad"

[extra.compat.mopidy4]
status = "supported"
since = "4.0.0"
checked = 2026-09-16
+++

Mixer for controlling volume using an [NAD](https://nadelectronics.com/) amplifier.
Developed and tested with a NAD C355BEE.
