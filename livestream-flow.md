flowchart LR
    subgraph Displays["Displays"]
        direction LR
        EW["EasyWorship PC<br/>x.x.x.100"]
        EW_SPLITTER["HDMI Splitter"]
        EW_USB["HDMI-to-USB Converter"]
    end

    subgraph SanctuaryTV["Sanctuary Display"]
        direction LR
        TV["Sanctuary TV"]
    end

    subgraph PulpitInput["Pulpit HDMI Feed"]
        direction LR
        PULPIT["Pulpit"]
        PULPIT_SPLITTER["HDMI Splitter"]
        PULPIT_USB["HDMI-to-USB Converter"]
    end

    subgraph PTZCams["PTZOptics Cameras"]
        direction LR
        CAM1["CAM1<br/>x.x.x.200"]
        CAM2["CAM2<br/>x.x.x.201"]
        CAM3["CAM3<br/>x.x.x.202"]
        CAM4["CAM4<br/>x.x.x.203"]
        SDI1["SDI-to-USB 1"]
        SDI2["SDI-to-USB 2"]
        SDI3["SDI-to-USB 3"]
        SDI4["SDI-to-USB 4"]
    end

    subgraph MevoCams["Mevo Start Cameras"]
        direction LR
        TCC5["TCC5<br/>x.x.x.x"]
        TCC6["TCC6<br/>x.x.x.x"]
    end

    subgraph Control["Camera Control"]
        direction LR
        DECK["Elgato Stream Deck"]
        COMPANION["Bitfocus Companion (running on iMac)"]
    end

    subgraph Lighting["Lighting"]
        direction LR
        LIGHT_LAPTOP["Lighting Laptop<br/>MacBook Air"]
        DMX["Ethernet-to-DMX Controller"]
        STAGE_LIGHTS["Stage Lighting"]
    end

    subgraph Audio["Audio"]
        direction LR
        STAGE_AUDIO["Music Team"]
        SOUNDBOARD["Main Soundboard"]
        AMBIENT_MIC["Ambient Sanctuary Mic"]
        AUDIO_MIXER["Livestream Audio Mixer"]
    end

    subgraph Core["Production Core"]
        STUDIO["iMac<br/>Livestream Software<br/>x.x.x.101"]
    end

    subgraph SecondaryMonitor["Secondary EasyWorship PC Display"]
        direction LR
        EW_SEC["EasyWorship Secondary Monitor"]
    end

    subgraph Broadcast["Public Broadcast"]
        direction LR
        YT["YouTube Live"]
        IG["Instagram Live"]
        FB["Facebook Live"]
    end

    EW -->|"HDMI Out"| EW_SPLITTER
    EW_SPLITTER -->|"HDMI Out 2"| TV
    EW_SPLITTER -->|"HDMI Out 3"| EW_SEC
    EW_SPLITTER -->|"HDMI Out 1"| EW_USB
    EW_USB -->|"USB Video"| STUDIO

    PULPIT -->|"Pulpit HDMI"| PULPIT_SPLITTER
    PULPIT_SPLITTER -->|"HDMI Out 1"| PULPIT_USB
    PULPIT_SPLITTER -->|"HDMI Out 2"| TV
    PULPIT_USB -->|"USB Video"| STUDIO

    CAM1 -->|"SDI Out"| SDI1
    CAM2 -->|"SDI Out"| SDI2
    CAM3 -->|"SDI Out"| SDI3
    CAM4 -->|"SDI Out"| SDI4
    SDI1 -->|"USB Video"| STUDIO
    SDI2 -->|"USB Video"| STUDIO
    SDI3 -->|"USB Video"| STUDIO
    SDI4 -->|"USB Video"| STUDIO

    TCC5 -->|"NDI Video"| STUDIO
    TCC6 -->|"NDI Video"| STUDIO

    DECK -->|"Triggers"| COMPANION
    COMPANION -->|"NDI Control: CAM1"| CAM1
    COMPANION -->|"NDI Control: CAM2"| CAM2
    COMPANION -->|"NDI Control: CAM3"| CAM3
    COMPANION -->|"NDI Control: CAM4"| CAM4

    LIGHT_LAPTOP -->|"Ethernet"| DMX
    DMX -->|"DMX Signal"| STAGE_LIGHTS

    STAGE_AUDIO -->|"Multichannel Feed"| SOUNDBOARD
    SOUNDBOARD -->|"Aux Feed"| AUDIO_MIXER
    AMBIENT_MIC -->|"Room Audio"| AUDIO_MIXER
    AUDIO_MIXER -->|"Mixed Audio (USB-C)"| STUDIO

    STUDIO -->|"RTMP / RTMPS"| YT
    STUDIO -->|"RTMP / RTMPS"| IG
    STUDIO -->|"RTMP / RTMPS"| FB

    classDef video fill:#1d4ed8,stroke:#60a5fa,stroke-width:2.5px,color:#ffffff
    classDef audio fill:#b45309,stroke:#fbbf24,stroke-width:2.5px,color:#ffffff
    classDef control fill:#6d28d9,stroke:#a78bfa,stroke-width:2.5px,color:#ffffff
    classDef core fill:#047857,stroke:#34d399,stroke-width:2.5px,color:#ffffff
    classDef broadcast fill:#be123c,stroke:#fb7185,stroke-width:2.5px,color:#ffffff

    class EW,EW_SPLITTER,TV,EW_SEC,EW_USB,PULPIT,PULPIT_SPLITTER,PULPIT_USB,CAM1,CAM2,CAM3,CAM4,SDI1,SDI2,SDI3,SDI4,TCC5,TCC6 video
    class STAGE_AUDIO,SOUNDBOARD,AMBIENT_MIC,AUDIO_MIXER audio
    class DECK,COMPANION,LIGHT_LAPTOP,DMX,STAGE_LIGHTS control
    class STUDIO core
    class YT,IG,FB broadcast

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18 stroke:#60a5fa,stroke-width:3px
    linkStyle 19,20,21,22,23,24,25 stroke:#a78bfa,stroke-width:3px
    linkStyle 26,27,28,29 stroke:#fbbf24,stroke-width:3px
    linkStyle 30,31,32 stroke:#34d399,stroke-width:3px
