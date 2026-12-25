# The stack

```text
Integration layer      compositor glue · DRM/KMS · source capability query   (planned)
Driver-adjacent layer  FRL link training · TMDS bring-up                     plumbob · plumbob-async · spiritlevel · spiritlevel-async
Protocol layer         CEC · eARC                                            (planned)
Signaling layer        InfoFrames · SCDC                                     cartouche · culvert · culvert-async
Negotiation layer      enumeration · validation · ranking                    concordance
Parsing layer          EDID · DisplayID                                      piaf
Shared types           display vocabulary                                    display-types
Hardware abstraction   DDC bus · SCDC transport · PHY · time                 hdmi-hal · hdmi-hal-async · hdmi-hal-i2c-dev
Test support           simulated sink · conformance checks                   maquette
```

## How a link comes up

One HDMI 2.1 connection, from the first EDID read to video on the wire. "Your code" is the
part you write; it calls each crate in turn.

The DDC bus (hdmi-hal's `DdcBus`) carries the EDID reads and, through `ScdcOverDdc`,
culvert's SCDC reads and writes. The sink only answers: every exchange on it starts at the
source.

### 1–2. Read the sink and choose a configuration

```mermaid
sequenceDiagram
    autonumber
    participant APP as Your code
    participant PIAF as piaf
    participant CON as concordance
    participant SINK as HDMI sink

    loop until EdidReadPlan::next() returns None
        APP->>PIAF: EdidReadPlan::next()
        PIAF-->>APP: the next block to read
        APP->>SINK: read the EDID block over DDC
        SINK-->>APP: 128 bytes
        APP->>PIAF: EdidReadPlan::push(block)
    end

    APP->>PIAF: parse_edid
    PIAF-->>APP: ParsedEdidRef
    APP->>PIAF: capabilities_from_edid
    PIAF-->>APP: DisplayCapabilities

    APP->>APP: DisplayCapabilities → SinkCapabilities
    APP->>CON: negotiate(sink, source, cable)
    CON-->>APP: ranked NegotiatedConfigs, each with its ReasoningTrace
    APP->>APP: pick one: an FRL rate, or TMDS
```

### 3a. Train an FRL link

When the configuration has an FRL rate: plumbob, over culvert and the PHY's `FrlPhy`.

```mermaid
sequenceDiagram
    autonumber
    participant APP as Your code
    participant PLB as plumbob
    participant PHY as PHY
    participant CUL as culvert
    participant SINK as HDMI sink

    APP->>PLB: FrlTrainer::train(rates, config)

    Note over PLB,SINK: LTS:2
    PLB->>CUL: read Update_0 and<br/>Source_Test_Configuration
    CUL->>SINK: SCDC reads
    loop until FLT_ready is set, or the time limit
        PLB->>CUL: read FLT_ready
        CUL->>SINK: SCDC read
    end

    loop each rate in the caller's list, while the sink asks for a lower one (LTS:4)
        PLB->>CUL: clear FLT_update
        PLB->>PHY: set_frl_rate, adjust_equalization,<br/>send_ltp, set_frl_output(GapOnly)
        PLB->>CUL: write Config_0,<br/>write Config_1 (rate, FFE levels)
        CUL->>SINK: SCDC writes

        Note over PLB,SINK: LTS:3
        loop until the sink passes every lane or asks for a lower rate, or the time limit
            PLB->>CUL: read Update_0
            CUL->>SINK: SCDC read
            opt FLT_update is set
                PLB->>CUL: read the per-lane requests<br/>(Status_Flags_1/2)
                CUL->>SINK: SCDC read
                PLB->>PHY: send_ltp, adjust_equalization<br/>(each lane as asked)
                PHY->>SINK: link training patterns
                PLB->>CUL: clear FLT_update
            end
        end
    end

    Note over PLB,SINK: LTS:P
    PLB->>PHY: stop the patterns,<br/>set_frl_output(GapOnly)
    PLB->>CUL: clear FLT_update
    loop until FRL_start, or the time limit (FLT_update instead: retrain from LTS:3)
        PLB->>CUL: read Update_0
        CUL->>SINK: SCDC read
    end

    alt the sink set FRL_start
        PLB->>CUL: clear FRL_start
        PLB-->>APP: TrainingOutcome::<br/>Success { achieved_rate }
        APP->>PHY: set_frl_output(Active)
    else training failed at every rate it reached
        Note over PLB,SINK: LTS:L
        PLB->>PHY: stop the patterns,<br/>set_frl_rate(NotSupported)
        PLB->>CUL: write Config_1 with FRL off,<br/>clear FLT_update if set
        CUL->>SINK: SCDC writes
        PLB-->>APP: TrainingOutcome::<br/>FallbackRequired { reason }
        APP->>APP: take a configuration TMDS can carry,<br/>and go on to 3b
    else the sink is under compliance test (FLT_no_timeout)
        PLB-->>APP: TrainingOutcome::NoTimeoutHold { rate }:<br/>the link is left as it is
    end
```

### 3b. Bring up a TMDS link

When the configuration is TMDS, or FRL training fell back: spiritlevel, over culvert and
the PHY's `TmdsPhy`.

```mermaid
sequenceDiagram
    autonumber
    participant APP as Your code
    participant SPL as spiritlevel
    participant PHY as PHY
    participant CUL as culvert
    participant SINK as HDMI sink

    APP->>SPL: TmdsLinkParams::choose(rate, sink, source, policy)
    SPL-->>APP: clock ratio, scrambling, the sink's TMDS_Config
    APP->>SPL: TmdsLink::bring_up(params, video, config)

    SPL->>CUL: clear the FRL rate and FLT_update (a sink that declares FRL)
    SPL->>CUL: read Sink_Version, write Source_Version
    CUL->>SINK: SCDC reads and writes
    SPL->>PHY: stop_output
    SPL->>CUL: write TMDS_Config (clock ratio, scrambling)
    CUL->>SINK: SCDC write
    SPL->>PHY: configure, set_scrambling
    SPL->>SPL: wait out the time after the write
    SPL->>PHY: start_output
    PHY->>SINK: TMDS

    opt the link is scrambled
        loop until the sink reports scrambling, or the check window closes
            SPL->>CUL: read the scrambling status
            CUL->>SINK: SCDC read
        end
    end

    SPL-->>APP: BringUpOutcome: LinkUp, with typed warnings
```

### 4. Describe the configuration that came up

```mermaid
sequenceDiagram
    autonumber
    participant APP as Your code
    participant CART as cartouche
    participant PHY as PHY
    participant SINK as HDMI sink

    APP->>CART: AVI, Audio, HDR and HDMI Forum VSI InfoFrames, filled in by your code
    CART-->>APP: encoded InfoFrames
    APP->>PHY: hand them to the transmitter (platform code: hdmi-hal has no trait for it)
    PHY->>SINK: video, audio and InfoFrames
```

### Not there yet

- Reading the source's capabilities from DRM/KMS
- Turning the negotiated configuration into a DRM atomic modeset
- Building InfoFrames from the configuration, and validating them
- CEC, eARC and further PHY configuration

## Where policy lives

The parsing and protocol layers are judgment-free: they implement the standard and
report what they find. The negotiation layer is where opinions live — it ranks candidates
by a `NegotiationPolicy` you can override, and every accepted or rejected candidate carries
a reasoning trace explaining why.
