+++
title = "mopidy-raspberry-gpio"

[extra]
logo = "/media/ext/icon-raspberry-gpio.svg"
type = "frontend"

[extra.dev]
github = "pimoroni/mopidy-raspberry-gpio"
circleci = true
codecov = true

[extra.dist]
pypi = "mopidy-raspberry-gpio"

[extra.compat.mopidy4]
status = "unknown"
note = "Mopidy 4 starts with this extension. It is not tested on a Raspberry Pi."
checked = 2026-12-28
+++

Frontend for controlling Mopidy from GPIO signals on a Raspberry Pi.

This plugin is used by Pimoroni's
[Pirate Audio](https://shop.pimoroni.com/collections/pirate-audio) DACs
to play/pause, skip track, and adjust volume.
