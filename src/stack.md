# How a link comes up

One HDMI 2.1 connection, from the first EDID read to video on the wire. "Your code" is the
part you write; it calls each crate in turn.

The DDC bus (hdmi-hal's `DdcBus`) carries the EDID reads and, through `ScdcOverDdc`,
culvert's SCDC reads and writes.

## 1–2. Read the sink and choose a configuration

concordance's conversion and ranked `negotiate` need `alloc`. Without it, `is_config_viable`
checks one configuration at a time.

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

    APP->>CON: sink_capabilities_from_display
    CON-->>APP: SinkCapabilities, and warnings
    APP->>CON: negotiate(sink, source, cable)
    CON-->>APP: ranked NegotiatedConfigs,<br/>each with its ReasoningTrace
    APP->>APP: pick one: an FRL rate,<br/>or TMDS
```

## 3a. Train an FRL link

When the configuration has an FRL rate: plumbob, over culvert and the PHY's `FrlPhy`. Its
arrows to the sink are SCDC reads and writes, through culvert. A time limit that runs out
never lowers the rate: training skips to the outcomes at the bottom.

```mermaid
sequenceDiagram
    autonumber
    participant APP as Your code
    participant PLB as plumbob
    participant PHY as PHY
    participant SINK as HDMI sink

    APP->>PLB: FrlTrainer::train(rates, config)

    Note over PLB,SINK: LTS:2
    PLB->>SINK: read Update_0 and<br/>Source_Test_Configuration
    loop until FLT_ready is set, or the time limit
        PLB->>SINK: read FLT_ready
    end

    loop each rate in the caller's list, while the sink asks for a lower one (LTS:4)
        PLB->>SINK: clear FLT_update
        PLB->>PHY: set_frl_rate,<br/>adjust_equalization,<br/>send_ltp,<br/>set_frl_output(GapOnly)
        PLB->>SINK: write Config_0, Config_1<br/>(rate, FFE levels)

        Note over PLB,SINK: LTS:3
        loop until the sink passes every lane or asks for a lower rate, or the time limit
            PLB->>SINK: read Update_0
            opt FLT_update is set
                PLB->>SINK: read the per-lane requests<br/>(Status_Flags_1/2)
                PLB->>PHY: send_ltp,<br/>adjust_equalization<br/>(each lane as asked)
                PHY->>SINK: link training patterns
                PLB->>SINK: clear FLT_update
            end
        end
    end

    Note over PLB,SINK: LTS:P
    PLB->>PHY: stop the patterns,<br/>set_frl_output(GapOnly)
    PLB->>SINK: clear FLT_update
    loop until FRL_start, or the time limit (FLT_update instead: retrain from LTS:3)
        PLB->>SINK: read Update_0
    end

    alt the sink set FRL_start
        PLB->>SINK: clear FRL_start
        PLB-->>APP: TrainingOutcome::<br/>Success { achieved_rate }
        APP->>PHY: set_frl_output(Active)
    else a time limit ran out, or the sink asked for a retrain or a lower rate and none was left
        Note over PLB,SINK: LTS:L
        PLB->>PHY: stop the patterns,<br/>set_frl_rate(NotSupported)
        PLB->>SINK: write Config_1 with FRL off,<br/>clear FLT_update if set
        PLB-->>APP: TrainingOutcome::<br/>FallbackRequired { reason }
        APP->>APP: take a configuration<br/>TMDS can carry,<br/>go on to 3b
    else the sink set FLT_no_timeout (compliance test) and the longer time limit ran out
        PLB-->>APP: TrainingOutcome::<br/>NoTimeoutHold { rate }:<br/>the link is left as it is
    end
```

## 3b. Bring up a TMDS link

When the configuration is TMDS, or FRL training fell back: spiritlevel, over culvert and
the PHY's `TmdsPhy`. Its arrows to the sink are SCDC reads and writes, through culvert. The
diagram shows the default settings. A sink without SCDC gets only the PHY steps, and no
SCDC access.

```mermaid
sequenceDiagram
    autonumber
    participant APP as Your code
    participant SPL as spiritlevel
    participant PHY as PHY
    participant SINK as HDMI sink

    APP->>SPL: TmdsLinkParams::choose<br/>(rate, sink, source, policy)
    SPL-->>APP: clock ratio, scrambling,<br/>the sink's TMDS_Config
    APP->>SPL: TmdsLink::bring_up<br/>(params, video, config)

    SPL->>SINK: clear the FRL rate and FLT_update<br/>(a sink that declares FRL)
    SPL->>SINK: write Source_Version
    SPL->>PHY: stop_output
    SPL->>SINK: update TMDS_Config<br/>(clock ratio, scrambling)
    SPL->>PHY: configure, set_scrambling
    SPL->>SPL: wait out the time<br/>after the write
    SPL->>PHY: start_output
    PHY->>SINK: TMDS

    opt the link is scrambled
        loop until the sink reports scrambling, or the check window closes
            SPL->>SINK: read the scrambling status
        end
    end

    SPL-->>APP: BringUpOutcome: LinkUp,<br/>with typed warnings
```

## 4. Describe the configuration that came up

```mermaid
sequenceDiagram
    autonumber
    participant APP as Your code
    participant CART as cartouche
    participant PHY as PHY
    participant SINK as HDMI sink

    APP->>CART: AVI, Audio, HDR and HDMI Forum VSI<br/>InfoFrames, filled in by your code
    CART-->>APP: encoded InfoFrames
    APP->>PHY: hand them to the transmitter<br/>(platform code: hdmi-hal<br/>has no trait for it)
    PHY->>SINK: video, audio and InfoFrames
```
