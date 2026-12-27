# Ashlar

**A display connection stack in Rust — HDMI 2.1 first.**

Ashlar takes a display link from raw capability bytes to a trained link: parse what the
sink can do, negotiate the best mode the source, sink and cable can all carry, describe it
in InfoFrames, and bring up the link over SCDC, with FRL training or over TMDS. Each layer
is its own crate — use one, or use them all.
[How a link comes up](stack.md) follows one connection through them.

An ashlar is a stone dressed to fit its neighbours exactly. The crates are built the same
way: each one is small, does one job completely, and meets the next layer at a typed,
documented boundary.

## The layers

| Layer                | What it covers                                        | Crates                     |
|----------------------|-------------------------------------------------------|----------------------------|
| Integration          | compositor glue, DRM/KMS, source capability query     | planned                    |
| Driver-adjacent      | FRL link training, TMDS bring-up                      | plumbob, spiritlevel       |
| Protocol             | CEC, eARC, HDCP link management                       | planned                    |
| Signaling            | InfoFrames, SCDC                                      | cartouche, culvert         |
| Negotiation          | enumeration, validation, ranking                      | concordance                |
| Parsing              | EDID, DisplayID                                       | piaf                       |
| Shared types         | display vocabulary                                    | display-types              |
| Hardware abstraction | DDC bus, SCDC transport, PHY, time                    | hdmi-hal, hdmi-hal-i2c-dev |
| Test support         | simulated sink, conformance checks                    | maquette                   |

hdmi-hal, culvert, plumbob and spiritlevel each have an `-async` companion.
[Crates](crates.md) lists every crate with its docs, and
[Getting started](getting-started.md) says which to add.

## What you bring

The stack is a set of libraries, not a driver. Where the operating system's display driver
brings up the link, as under a Linux compositor, you need only parsing and negotiation
(piaf and concordance), and you tell concordance the source's and the cable's limits. To
bring up a link yourself, your code supplies:

- **A PHY driver**, implementing hdmi-hal's `TmdsPhy` and, for FRL, `FrlPhy`. No hardware
  implementation ships: hdmi-hal-i2c-dev's `StubPhy` only passes each call to your
  callback.
- **PHY power**: a PHY with its own power control (`PhyPower`) is yours to power on before
  the link comes up; no crate does it for you.
- **The video itself**: the timing generator, pixel encoding, and deep colour or compression
  where the configuration uses them. hdmi-hal has no trait for these.
- **InfoFrame transmission**: handing the encoded packets to your transmitter, for which
  hdmi-hal has no trait.
- **The DDC bus**, as a `DdcBus`. On Linux userspace, hdmi-hal-i2c-dev provides one over
  `/dev/i2c-N`.
- **A clock and a delay.** hdmi-hal defines `Clock` and `Delay` and implements neither; its
  docs show a `Delay` over embedded-hal's.
- **The source's and the cable's limits**, as concordance's `SourceCapabilities` and
  `CableCapabilities`.
- **The sequencing**: hotplug detection, which rates to try, retries, and the order the
  crates are called in.

Not built yet, so for now also yours:

- Reading the source's capabilities from DRM/KMS
- Turning the negotiated configuration into a DRM atomic modeset
- Building InfoFrames from the configuration and validating them (cartouche encodes and
  decodes them)

CEC, eARC, HDCP link management and further PHY configuration are planned too; a link comes
up without them. HDCP's cryptography stays in hardware or firmware.

[Principles](principles.md) says what the crates hold to. All are open source under the
MPL-2.0 and published on [crates.io](https://crates.io/keywords/ashlar).
