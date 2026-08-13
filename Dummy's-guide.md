# Dummy's guide to ICL Light Stage

This page is intended to give a quick overview of the system, for those wanting to maintain or improve upon the light stage in future.

> [!NOTE]
> For researchers or anyone wanting to interact with the light stage, but not work on it directly, it may be more useful look at the documentation for the python connector, [pylightstage][pylightstage].

## Hardware

- Power Supplies: Philips PDS-70mr. [Datasheet][pds-70mr-datasheet].
- Fixtures: Philips iColor ([info][icolor-mr-g3-product-guide]) and iW mr gen3 ([info][iw-mr-g3-product-guide]).
  - These are 'Philips MR16', or more generically known as GU5.3 socket.

Each one of 12 logical 'arcs' has 14 colour and 14 white fixtures. The arcs are numbered 0-11, going clockwise around the sphere and starting opposite the door.

The fixtures making up an arc are 0-6 (top to bottom) on the vertical beams of the sphere, and 7-13 on the horizontal beams directly to the right (clockwise).

An arc has two power supplies (PDSs), one for colour and one for white fixtures, for a total of 24 PDSs.

### Networking & PDS Configuration

The PDSs communicate using the proprietary Philips [KiNET][kinet-whitepaper] v1 UDP protocol, sent over ethernet. For standard lighting packets, this protocol simply wraps DMX512 data with a small header, similar to for example artnet. KiNET has other commands too for power supply discovery, configuration and hearbeats, which we use a very small subset of.

The power supplies are assigned static IP addresses on `10.37.211.x/8`, as follows:

- Arc0C is `211.0`,
- Arc0W `211.1`,
- Arc1C `211.2`, etc.

Yes they start from zero, yes this is valid (because the subnet mask is `/8`), and yes I hate it.

> [!NOTE]
> The deterministic addressing isn't actually used by the new lsserver binary, as it discovers each PDS based on it's name (`ArcN[C/W]`) instead of it's IP address, so feel free to change these to no longer start from zero.

### Modifying configuration

To change the configuration of a PDS, or remap fixtures (after replacing a fixture, it needs to have its DMX address programmed), one must use the Philips QuickPlay Pro software. See [this page](Configuring-PDS-and-fixtures).

## Software

- Raspberry Pi 3b+

The pi runs the lsserver binary, which sends network packets to the PDSs, and provides various APIs for other tools to call into and control the light stage. Eg, our python connector, [pylightstage][pylightstage].

### Light Stage Modes

- **Demo**
  - a pleasant smooth colour fading pattern, useful for showing off the light stage and making people impressed
- **Manual**
  - Fixtures' colours are static, and can be updated via the api. Cameras can also be triggered at arbitrary times via the api.
  - This mode can be used for a 'streaming'-like interface. ie. `send frame -> trigger -> send frame -> trigger`. Possible for DSLRs, but timing will not be robust enough to synchronise frames for video recording / machine vision cameras.
  - Good for debugging or experimenting with the api or `pylightstage`.
- **Playback**
  - A sequence of frames is pre-calculated and uploaded to the server via the api, which will then run the sequence and trigger the cameras.
  - For example usage, see [pylightstage/examples/20_playback.py][examples_playback].
- **OLAT**
  - Batteries-included OLAT sequence. Very simple.

[pds-70mr-datasheet]: https://www.docs.colorkinetics.com/support/datasheets/PDS-70mr_24V_Product_Guide.pdf
[iw-mr-g3-product-guide]: https://www.docs.colorkinetics.com/support/datasheets/iW_MR_gen3_ProductGuide.pdf
[icolor-mr-g3-product-guide]: https://www.colorkinetics.com/b-dam/color-kinetics/products/icolormrgen3/downloads/icolor_mr_gen3_productguide.pdf
[kinet-whitepaper]: https://colorkinetics.helpdocs.io/article/umxjxmoc7a-ki-net-ethernet-protocol-whitepaper
[pylightstage]: https://github.com/lightstageurop/pylightstage
[examples_playback]: https://github.com/lightstageurop/pylightstage/blob/main/examples/20_playback.py