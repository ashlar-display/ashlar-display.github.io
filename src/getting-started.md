# Getting started

Pick the layers you need. Each crate's README has a worked example; this page tells you
which crates to start from.

| You are building…                                                     | Start with                                                                                                                                                         |
|-----------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A tool that reads and explains a display's EDID                       | [piaf](https://docs.rs/piaf)                                                                                                                                       |
| Mode selection: "what can I drive on this display?"                   | [piaf](https://docs.rs/piaf) + [concordance](https://docs.rs/concordance)                                                                                          |
| InfoFrame and data island packet generation or inspection             | [cartouche](https://docs.rs/cartouche)                                                                                                                             |
| HDMI 2.1 link bring-up on your own hardware                           | [hdmi-hal](https://docs.rs/hdmi-hal) + [culvert](https://docs.rs/culvert) + [plumbob](https://docs.rs/plumbob), with [spiritlevel](https://docs.rs/spiritlevel) for the TMDS fallback |
| The same, on an async executor                                        | the `-async` companions of the four above                                                                                                                          |
| TMDS link bring-up: clock ratio, scrambling, the sink's `TMDS_Config` | [spiritlevel](https://docs.rs/spiritlevel), with culvert for SCDC; on an async executor, [spiritlevel-async](https://docs.rs/spiritlevel-async) with culvert-async |
| Experiments against a real sink from Linux userspace                  | [hdmi-hal-i2c-dev](https://docs.rs/hdmi-hal-i2c-dev) under culvert, plumbob and spiritlevel                                                                                |
| Tests of code over hdmi-hal's traits, against a simulated sink        | [maquette](https://docs.rs/maquette), as a dev-dependency                                                                                                          |

Add crates individually:

```sh
cargo add piaf concordance
```

or through the facade, one feature per crate:

```sh
cargo add ashlar --features piaf,concordance
```

For `no_std` targets, disable the default features of `display-types`, `piaf`,
`concordance`, `cartouche` and the `ashlar` facade, which enable `std`. The `hdmi-hal`,
`culvert`, `plumbob` and `spiritlevel` crates, async ones included, are `no_std` as they
come; keep the defaults of `spiritlevel` and `spiritlevel-async`, which add the conversion
from a sink's EDID data. `hdmi-hal-i2c-dev` needs `std`. Each crate's README lists what
remains available with `alloc` and without it.

## Connecting the crates

plumbob and spiritlevel do not depend on culvert. Each defines what it needs from SCDC
(`ScdcClient` for link training, `TmdsScdc` for TMDS bring-up), and a feature makes
culvert's client provide it. Without the feature, the crates do not fit together and the
build fails. The feature sits on culvert for training and on spiritlevel for TMDS:

```sh
# FRL link training
cargo add plumbob
cargo add culvert --features plumbob

# TMDS link bring-up
cargo add culvert
cargo add spiritlevel --features culvert

# FRL link training, async
cargo add plumbob-async
cargo add culvert-async --features plumbob-async

# TMDS link bring-up, async
cargo add culvert-async
cargo add spiritlevel-async --features culvert-async
```

Through the facade, enabling the crates together connects them:

```sh
cargo add ashlar --features hdmi-hal,culvert,plumbob,spiritlevel
```

culvert reaches the sink through hdmi-hal's `ScdcTransport`. If what you have is a DDC
bus (`DdcBus`), `ScdcOverDdc` makes a transport of it, in hdmi-hal and hdmi-hal-async
alike.

The minimum Rust version, and how it is raised, is on
[Supported Rust versions](rust-versions.md).

An end-to-end walkthrough — EDID bytes in, a ranked configuration, its InfoFrames and a
link-training plan out — is on its way.
