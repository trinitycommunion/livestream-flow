flowchart LR

subgraph Displays["Displays"]

direction LR

EW["EasyWorship PC<br/>192.168.200.100"]

EW_SPLITTER["HDMI Splitter"]

EW_USB["HDMI-to-USB Converter"]

end


subgraph PulpitInput["Pulpit HDMI Feed"]

direction LR

PULPIT["Pulpit"]

PULPIT_USB["HDMI-to-USB Converter"]

end


subgraph PTZCams["PTZOptics Cameras"]

direction LR

CAM1["CAM1<br/>192.168.200.200"]

CAM2["CAM2<br/>192.168.200.201"]

CAM3["CAM3<br/>192.168.200.202"]

CAM4["CAM4<br/>192.168.200.203"]

SDI1["SDI-to-USB 1"]

SDI2["SDI-to-USB 2"]

SDI3["SDI-to-USB 3"]

SDI4["SDI-to-USB 4"]

end


subgraph MevoCams["Mevo Start Cameras"]

direction LR

TCC5["TCC5<br/>192.168.200.X"]

TCC6["TCC6<br/>192.168.200.X"]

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

STUDIO["iMac<br/>Livestream Software<br/>192.168.200.101"]

end


subgraph SanctuaryTV["Sanctuary Display"]

direction LR

TV["Sanctuary TV"]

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


PULPIT -->|"Pulpit HDMI"| PULPIT_USB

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


classDef video fill:#1d4ed8,stroke:#60a5fa,stroke-width:2px,color:#ffffff;

classDef audio fill:#b45309,stroke:#fbbf24,stroke-width:2px,color:#ffffff;

classDef control fill:#6d28d9,stroke:#a78bfa,stroke-width:2px,color:#ffffff;

classDef core fill:#047857,stroke:#34d399,stroke-width:2px,color:#ffffff;

classDef broadcast fill:#be123c,stroke:#fb7185,stroke-width:2px,color:#ffffff;


class EW,EW_SPLITTER,TV,EW_SEC,EW_USB,PULPIT,PULPIT_USB,CAM1,CAM2,CAM3,CAM4,SDI1,SDI2,SDI3,SDI4,TCC5,TCC6 video;

class STAGE_AUDIO,SOUNDBOARD,AMBIENT_MIC,AUDIO_MIXER audio;

class DECK,COMPANION,LIGHT_LAPTOP,DMX,STAGE_LIGHTS control;

class STUDIO core;

class YT,IG,FB broadcast;