# Reprogramming PDS/fixture configuration with QuickPlay Pro (2)

## Shit Philips software

- **QuickPlay Pro 2** is what you want to use to edit Fixtures and PDS configuration.
- **Management Tool** allows you to edit PDS configuration, and is slightly less shit in doing so than QuickPlay, but it can't do much else.
- **ColorPlay/iPlayer** are irrelevant to us.

## Overview

- Each fixture knows its own DMX address.
  - If you switch out a fixture, you must program it to have the correct new address.
- Other fixture settings _should_ be correct out of the box (16b per channel, linear)
- PDSs have very little configuration actually.
  - The label is used and must be correct. Follow the format `Arc[0-11] {C/W}`.
  - IP addresses actually don't matter a whole lot, the new `lsserver` discovers PDSs based on label, not IP address. Provided no addresses overlap, and everything is in the range `10.37.0.0/16`, it should be fine.
- Fixture and PDS configuration can be modified with QuickPlay Pro 2. 

## Management Tool

- bit broken, but in different ways to QuickPlay Pro.
- sometimes it claims to have discovered 999 lights. just keep retrying eventually it works correctly. or give up.
- load the `.map` file instead of trying to rediscover all the lights every time, because it takes forever thanks to above point.