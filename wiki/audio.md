---
description: Information on the best ways to connect your HTPC to a sound system and/or display, configuring the software, along with information on audio concepts, formats and interfaces. (PCM 5.1 Gaming audio, DD/DTS/DTS-HD/TrueHD/Atmos/Bitstreaming)
date: 2026-12-20 00:00:00 -0700
---

# Audio Setup Guide

<div align="right"><em>Last updated on 2026-12-20</em></div><br>

## Technologies

&nbsp;

For simplicity, the term "HTPC" used here can mean either a PC or a streaming device, like a Roku/Fire TV/etc, except where differences are noted. The term "Sound System" can mean an AV Receiver, Amplifier, Soundbar, DAC, Speakers or Headphones. The term "Display" can mean a TV or Projector.  

This is a complicated topic due to the sheer number of variations in hardware between HTPCs, Sound Systems and Displays. As such this wiki page is long and detailed. You are urged to read the Audio Formats and Transports sections before you embark on the Setup sections below, so you understand the terms and concepts that will be mentioned later on.  

&nbsp;

### **Audio Formats/Codecs**

Audio from an HTPC can be consumed in Analog or Digital form. We will be concerning ourselves mostly with the Digital forms here. Implementations of these forms we call "Formats" or "Codecs". For simplicity, we will use the term "codec" below except where required.

There are many digital forms that audio can take. The two main ones we will be dealing with are:  

1. Audio encoded in a particular codec. e.g. Dolby TrueHD, DTS, AAC, etc.. 
 - Each codec has its own bandwidth requirements and number of channels it supports 
 - All codecs are compressed. Lossless codecs (like Dolby TrueHD) are preferred over lossy codecs (like Dolby Digital), for better quality, where available 
 - Whether you can play a particular codec will depend on the support by the Interfaces and Sound System you use. An Interface may pose a bandwidth limitation for a codec or a Sound System/Display may not be feature-rich enough to support a codec. 
2. Audio encoded in a common, uncompressed, non-specific format. i.e. what's called PCM. 
 - PCM is a base form of digital audio and as such, is the most compatible format
 - It's usually something a codec is converted/decoded into for compatibility reasons. For instance, if the DTS codec isn't supported by your Sound System, your HTPC can decode it into individual PCM channels before sending it to the Sound System
 - While it's the most compatible format across equipment, since it's uncompressed it requires a lot more bandwidth from audio interfaces than its compressed codec counterparts. So while a particular interface may be able to carry a lossy, compressed 5.1 codec like Dolby Digital, it may only be able to carry lossless, uncompressed 2.0 PCM (e.g. HDMI ARC)
 - PCM is the **DEFAULT** output of the operating system, web browsers and typical gaming audio 

**In practice, an HTPC can support ALL codecs by either passing them through to a sound system or decoding them.  
Display and Sound System equipment are what complicate what's possible, as their support for formats is wide and varied. When researching your digital equipment (such as your a AV Receiver, sound bar, and/or TV for passthrough), make sure it supports the codec(s) you want to decode or passthrough over the interfaces you want. If one piece of equipment in the audio workflow doesn't support a codec, you may have to settle for conversion/decoding to PCM, or no sound at all, when playing that codec. Read spec pages, user manuals, [rtings.com](https://www.rtings.com) reviews, [flatpanelshd.com](https://www.flatpanelshd.com/), and/or [displayspecifications.com](https://www.displayspecifications.com/) to determine what audio interfaces you have and find the least common denominators/bottlenecks in the entire system**  

You should know which formats you want to use based on the type of content you want to play. If you're playing local media content, you probably want Dolby Digital/DTS, perhaps all the way up to Dolby TrueHD Atmos/DTS:X. If you want commercial streaming services, you want Dolby Digital up to Dolby Digital+ Atmos. If you want gaming, you want PCM and/or Dolby MAT Atmos  

Some audio tracks will have multiple codecs inside them, for compatibility. For instance, you may see an audio track which has both Dolby TrueHD and Dolby Digital in it, so if TrueHD cannot be played, the lossy DD version can be used.  

<!-- 
Interface support for codecs is varied because of bandwidth limitations. An example of one common limitation that can exist is the lossy codecs that can be played over a HDMI ARC interface vs the lossless ones over eARC, both of which are in wide use on TVs for audio return to a Sound System. See the next section on what codecs each interface supports up to.  
-->

These are the codecs/encoded formats you're likely to run into:  

PCM/LPCM: Lossless. # of channels dependent on interface. Optical/HDMI ARC only supports 2 channels. More than 2 channels can be played over regular HDMI/eARC/Displayport/RCA/3.5mm.
 - Used in: **Default OS output**, **Gaming audio**, Ripped/physical DVD/FHD/UHD disc media, Youtube, Web Browsers  

AAC/HE-AAC: Lossy, <= 320 Kbps. Up to 48 channels. Almost always cannot be bitstreamed (esp. in 5.1 form) to Sound Systems. Decode to PCM or [re-encode to a supported codec](/wiki/audio#my-sound-system-only-supports-decoding-dolby-digital-but-i-want-to-play-content-with-varying-formats-how-do-i-re-encode-it-all-to-dolby-digital). Also applies to FLAC/MP3/OGG. 
 - Used in: Local media, Music  

Dolby Digital/AC-3: "DD". Lossy, <= 640 kbps. Up to 5.1 channels. Can be played over Optical/HDMI/HDMI ARC  
 - Used in: Ripped/physical DVD/FHD/UHD disc media, **commerical streaming services**  

Dolby Digital Live: Encodes PCM 5.1 audio into a compressed 5.1 <!-- 16-bit/48kHz 640 Kbps --> DD stream for transport over bandwidth-starved Optical/HDMI ARC interfaces. [Used in gaming on specific soundcards](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system).  
 - Used in: Transcoded **gaming audio**/local media for compatability

DTS Connect / Interactive: DTS's version of Dolby Digital Live. Encodes PCM 5.1 into a compressed 5.1 <!-- 24-bit/48kHz 1.5 Mbps --> DTS stream.  
 - Used in: Transcoded **gaming audio**/local media for compatability

DTS/DCA: Lossy, <= 1.5 Mbps. Up to 5.1 channels. DD competitor. Can be played over Optical/HDMI/HDMI ARC  
 - Used in: Ripped/physical DVD/FHD/UHD disc media

Dolby Digital+/E-AC-3: "DD+". Lossy, <= 6 Mbps (1.7 on Blu-Ray). Up to 15.1 channels. Can be played over full HDMI or HDMI ARC (5.1)/eARC (7.1).
 - Used in: Ripped/physical DVD/FHD/UHD disc media, **commerical streaming services**

Dolby TrueHD: Lossless, <= 18 Mbps. Up to 7.1 channels. Can be played over full HDMI (1.3+) or HDMI eARC.  
 - Used in: Ripped/physical FHD/UHD disc media

DTS-HD HRA: Lossy, <= 6Mbps. Up to 7.1 channels. DD+ competitor. Can be played over full HDMI or eARC.  
 - Used in: Ripped/physical FHD/UHD disc media

DTS-HD MA: Lossless, <= 25.4 Mbps. Up to 7.1 channels. TrueHD competitor. Can be played over full HDMI (1.3+) or eARC. DTS lossy included within for over Optical/HDMI ARC.  
 - Used in: Ripped/physical FHD/UHD disc media

Dolby Atmos: For Media, Metadata around the TrueHD/DD+ codecs. For Gaming, Metadata embedded in PCM (MAT) for use with Dolby Access. Without an Atmos sound system and height speakers, just the base codecs apply. Lossless/Lossy indirectly. Up to 24.1.10 channels. Gold standard. Lossless can be played over full HDMI (1.3+) or eARC. Lossy DD+ 5.1 version can be played over HDMI ARC.  
 - Used in: Ripped/physical FHD/UHD disc media, **gaming audio (lossless)**, **commerical streaming services (lossy)**

DTS:X: Metadata around the DTS-HD MA/DTS codec. Lossless. Up to 24.1.10 channels. Gold standard. Atmos competitor. Lossless can be played over full HDMI (1.3+) or eARC. Lossy DTS core for over Optical/HDMI ARC. Lossy IMAX Enhanced DTS:X for over HDMI ARC. 
 - Used in: Ripped/physical FHD/UHD disc media

Eclipsa / IAMF: Lossless/Lossy, <= NA Mbps. Up to 28 channels. Rare. An open-source 3D sound format developed by Google and Samsung. Codec-agnostic, but PCM/Opus/AAC/FLAC is common. 
 - Used in: NA

OS Support: *Windows*: Up to LPCM 7.1, Dolby TrueHD Atmos (8.1.4.4), DTS:X (8.1.4.4). *Linux*: Up to 7.1 LPCM, Dolby TrueHD Atmos, DTS:X. *MacOS*: Up to 7.1 LPCM, Dolby Digital+ Atmos, No DTS.  

<!-- Dolby Atmos/DTS:X > Dolby TrueHD/DTS-HD MA > DD+/DTS-HD HRA > DD/DTS > AAC > Stereo   -->

&nbsp;

### **Audio Transports/Interfaces**

HDMI 1.3+ (Full): Digital. Bitstreamed: Lossless Dolby TrueHD/DTS-HD MA (Atmos/DTS:X). PCM: 8 channels (1.x), 32 channels (2.x).

HDMI 1.4+ (ARC): Digital. Bitstreamed: Lossy Dolby Digital+ 5.1 Atmos, Lossy DTS 5.1. PCM: 2.0 channels. **Shows up as Stereo in OS**  

HDMI 2.1+ (eARC): Digital. Bitstreamed: Lossless Dolby TrueHD/DTS-HD MA (Atmos/DTS:X). PCM: 32 channels  

ARC/eARC: A feature of the HDMI spec that allows audio to travel back from a HDMI "sink" (TV/Projector) to a HDMI "source" (Sound System). Must be supported on both source/sink sides. eARC can fall-back to ARC, where supported. eARC can support up to TrueHD Atmos/DTS:X/PCM 5.1, ARC up to DD+ 5.1 Atmos/DTS/PCM 2.0,  **shows up as Stereo in OS**. They do **NOT** apply to most Monitors, nor are they a feature of GPUs.  

Displayport (native): Digital. Displayport on both ends. Bitstreamed: None. PCM: 8 channels (1.0-1.3). 32 channels (1.4+)  

Displayport (Alternate mode): Digital. Displayport->HDMI cable/adapter. Bitstreamed: HDMI supported. PCM: 8 channels  

Optical/TOSLINK/RCA (Orange/Black): Digital. S/PDIF. Lossy Dolby Digital 5.1, Lossy DTS 5.1. **PCM: 2.0** channels. 

RCA (red/white/etc): Analog: 1 channel/connector. Bitstreamed/PCM: None  

3.5mm: Analog: 1-2 channel(s)/connector. Bitstreamed/PCM: None  

USB/Bluetooth: Digital. Channels dependent on external sound device connected. Bluetooth is **NOT** recommended for audio in video content due to inherent latency in the protocol. See audio sync section below.  

SCART: Old European standard for AV equipment audio and video. Analog: 2 channels/Stereo. Accessible from/to HTPC using scart to RCA switch. 

<!-- Sub-Section -->

### **Audio Software**

See also: [Video Software](/wiki/video#video-software)  

**Players**

1. [Foobar2000](https://www.foobar2000.org/) - Audio Player
 - Support for Windows, Mac, Mobile
 - Remote control apps: [MonkeyMote](https://www.monkeymote.com/home), [DACP remote](https://en.wikipedia.org/wiki/Digital_Audio_Control_Protocol), [fbremote](https://hydrogenaudio.org/index.php/topic,126264.msg1064965.html#msg1064965) (web)
2. [Lyrion Music Server](https://lyrion.org) - A free Audio Server / Player
 - Support for Windows, Linux, Mac, Android, Docker
 - Streaming service support
 - Mobile apps
 - Remote control apps
3. [Spotify](https://www.spotify.com/de-en/download) - Audio Player
 - Support for [Windows](https://www.spotify.com/de-en/download/windows/), [Linux](https://www.spotify.com/de-en/download/linux/), [Mac](https://www.spotify.com/de-en/download/mac/), Android
 - [Local library](https://support.spotify.com/us/article/local-files/) support
 - Remote control app with [Spotify Connect](https://support.spotify.com/us/article/spotify-connect/)
4. [JRiver Media Center](https://jriver.com/) - A commercial media player/center
 - Support for Windows, Mac, Linux  
 - Extensive plug-in support
 - Remote control app
5. [roon music server](https://roon.app/) - A commercial Audio Server / Player
 - Support for Windows, Linux, Mac, Android, Docker
 - Server on commericial, commodity hardware. Dedicated [ROCK OS](https://help.roonlabs.com/portal/en/kb/articles/roon-optimized-core-kit)
 - Mobile apps
 - Remote control apps
6. [Plex Media Server](https://plex.tv) - A free/commercial Media Server / Player
 - Support for Windows, Linux, Mac, Android, Docker
 - Plexamp mobile app
7. [Kodi](https://kodi.tv) - An open source media player/center.  
 - Support for Windows, Linux, Mac, Android  
 - Extensive plug-in support
 - Remote control apps: Yatse, Kore  
8. [MPC-BE](https://github.com/Aleksoid1978/MPC-BE/releases)/[MPC-HC](https://github.com/clsid2/mpc-hc/releases/) - A popular media player 
 - Support for Windows  
 - Extensive feature-set
9. [VLC](https://www.videolan.org/vlc/) - A simple media player 
 - Support for Windows, Linux, Mac, Android  

**Utilities**

1. [Exact Audio Copy](https://www.exactaudiocopy.de/)/[Fre:ac](https://www.freac.org/) - Audio CD Ripper/converter. Burner (EAC)
 - Support for Windows, Mac, Linux
2. [CDBurnerXP](https://cdburnerxp.se/en/home) - Audio CD Burner
 - Support for Windows
3. [MusicBrainz Picard](https://picard.musicbrainz.org/) - Audio ID tagger
 - Support for Windows, Mac, Linux
4. [MediaInfo](https://mediaarea.net/en/MediaInfo) - Extremely useful tool for getting various video & audio information (codecs, formats, etc..) on media files  
5. [K-lite](https://codecguide.com/download_kl.htm) - Codec pack including various video software  
 - Video/audio codecs  
 - Video/audio filters/splitters/mixers  
6. [LAV Filters](https://github.com/Nevcairiel/LAVFilters/releases) - ffmpeg based DirectShow media software including:  
  - Splitters, Decoders, Filters, Mixers and Compressors  
  - Automatic stream selection  
7. [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) - Parametric / graphic equalizer. 
8. [Peace Equalizer GUI](https://sourceforge.net/projects/peace-equalizer-apo-extension/) - GUI for Equalizer APO. 
9. [APO Driver](https://puresoftapps.blogspot.com/2018/04/realtek-apo-driver.html) - Audio Enhancements, re-encoders. 
10. [Sound Keeper](https://github.com/vrubleg/soundkeeper) - Keep audio deivce from going to sleep
11. [HTPC AVR Sync](https://github.com/nunocordeiro/HTPC-AVR-sync) - Control volume of your AVR from your HTPC
12. [ffdshow](https://sourceforge.net/projects/ffdshow-tryout/files/Official%20releases/) - Defunct. Audio codecs/filters/splitters/mixers.

<!-- Section -->

## **Setup**

<!-- Sub-Section -->

### **Hardware Setup**  

There are many ways to connect your HTPC/media device to your sound system and Display.  
This could be with HDMI, DisplayPort, Optical/SPDIF, RCA or 3.5mm or a combination of any of them.  
This is a complicated topic given that you probably have at least 3 pieces of hardware (HTPC, Sound System, Display) that have various connection types/capabilities and have to agree on what they will do together. As such, it can get confusing quickly, so read this section carefully and multiple times if you have to. Understanding the previously laid out concepts is also very useful.  

Before you try any of the following scenarios, consider what you're trying to achieve and what your hardware is capable of; What resolutions and refresh rates are you trying to display? What audio codecs are you trying to play? Are you gaming and is VRR (g-sync/freesync) required? What ports are on your sound system and display and what specs are they (HDMI 1.x/2.x, DisplayPort 1.x/2.x, optical, rca), etc.. This information is critical and should be gotten from your device manuals and spec pages on the mfgr's websites. Armed with those and with the information in the Interfaces and Codecs sections above, you should have a good idea of what your hardware is capable of and a good sense of the optimal scenario for what you're trying to achieve. If you ask us for help, provide all this information, so we can better help you. 

Scenarios are listed as Most Desirable to Least Desirable.  

Scenario #1 listed below, with video passthrough through your sound system, is the best scenario. However, if you have an older sound system that doesn't support video passthrough for the features you need, like 4k, HDR or high refresh rates for gaming, then the best scenarios in order are: #2 (earc), #3, #4, #2 (arc/optical).  

Consult [this section](/wiki/components#video-cablesadapters) of the Hardware Components Guide for cable/adapter recommendations. Consult [this section](/wiki/audio#what-kind-of-sound-system-should-i-get) below for sound system recommendations.  

**Scenario #1** - The ideal scenario, connecting your HTPC to your sound system and then your sound system to your TV

<img src="https://i.imgur.com/MWYvscz.png" width="550" height="300" alt="DIAGRAM">

<!-- ![DIAGRAM](/assets/images/audio-diagram-1.png) -->

In this scenario, the sound system gets the audio and video first and then passes the video through to the display, e.g. HTPC (HDMI) -> Sound System (HDMI) in -> Sound System (HDMI) out -> TV (HDMI).  
When the sound system supports the required video resolution for passthrough to the display, this scenario is simple and provides the highest compatibility and best audio support.  

1. Connect the HTPC's primary HDMI output to the Sound System's HDMI input, e.g. HTPC (HDMI) -> Sound System (HDMI). If you only have a Displayport/USB-C connector, use an ACTIVE [adapter](/wiki/components#video-cablesadapters) first, but expect to be limited to Lossy codec/PCM audio. Otherwise, see Scenario #3.
2. Connect the Sound System's HDMI output to an HDMI input on the Display.
3. Configure your media players for the audio codecs you can support per [Software/OS Setup](/wiki/audio#softwareos-setup)  

Where this doesn't work is when the sound system:  

1. Doesn't support the required video resolution/refresh rate for passthrough to the display. e.g. you want to pass through 4k video to a 4k tv but the sound system only supports 1080p passthrough. See alternate scenarios below.  
2. Doesn't have both input and output hdmi ports (e.g. cheap soundbars with only 1 HDMI ARC port) or no HDMI ports (only S/PDIF/Optical). See alternate scenarios below.  

**Scenario #2** - Your display & sound system have a HDMI (e)ARC or Optical port

<a href="https://i.imgur.com/3HpEIni.png"><img src="https://i.imgur.com/3HpEIni.png" width="550" height="300" alt="DIAGRAM"></a>

This will send audio through your display. This is common for VRR (gsync/freesync) gaming setups and/or where the desired resolution/refresh rate to the display exceeds what the sound system can pass through.  

1. Connect the HTPC's HDMI output to the display's HDMI non-(e)ARC input, i.e. HTPC (HDMI) -> TV (HDMI).  
2. Connect the display's HDMI (e)ARC/Optical output to the sound system's HDMI (e)ARC/Optical input, i.e. TV (e)ARC (HDMI/Optical) -> Sound System (e)ARC (HDMI/Optical).  
3. Change the settings in the sound/audio output, CEC sections of your display's interface.
   - Enable HDMI CEC
   - Enable pass-through/bitstream digital audio.
   - Roku has a [good guide](https://support.roku.com/article/360034303013) for many display mfgrs
4. Configure your media players for the audio codecs you can support per [Software/OS Setup](/wiki/audio#softwareos-setup)  

 Video supported: Negotiated by HTPC and Display  

 Audio supported:
   - Dependent on your display's audio pass-through support. See your display's manual or [rtings.com](https://rtings.com/tv) reviews for what audio codecs are supported and how to configure your display to pass-through/bitstream audio. If your display can't pass-through the codecs you want, see below scenarios.
   - **5.1 Gaming audio will not work out of the box for regular ARC and Optical, as these do not support 5.1 PCM audio**. See our [gaming audio section](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system) for software workarounds if you must use these transports from your display in this scenario.
   - **If your display supports eARC but your sound system doesn't**, use an [eARC extractor](https://www.amazon.com/ViewHD-Adapter-Audio-Receiver-Application/dp/B08ZHCS5D9) between the display and the sound system's HDMI **input**
   - *ARC:* PCM 2.0/Lossy DD+Atmos 5.1/DTS 5.1, *eARC:* All, *Optical:* PCM 2.0/Lossy DD 5.1/DTS 5.1
   
**Scenario #3** - Your HTPC has/[could have](/wiki/components#gpusgraphics) multiple display outputs (hdmi/displayport/usb-c display out)

<img src="https://i.imgur.com/mrtX8DH.png" width="550" height="300" alt="DIAGRAM">

This will give you a primary display for video output and a secondary, extended display for audio-only output. This is common for VRR (gsync/freesync) gaming setups and/or where the resolution/refresh rate to the display exceeds what the sound system can pass through. If a secondary display is not desirable, see Scenario #4.  

1. Connect the HTPC's primary HDMI output to the display's HDMI input, e.g. HTPC (HDMI) -> TV (HDMI).  
2. Connect the HTPC's 2nd display output (either from motherboard or dGPU) to the sound system's non-(e)ARC HDMI In port. If Displayport, use a PASSIVE [Displayport->HDMI cable](/wiki/components#video-cablesadapters) or adapter. e.g. HTPC (HDMI/Displayport) -> Sound System (HDMI).  
3. Set the 2nd display output in your OS as an extended display at a resolution of 720p@60Hz. Drag this display to the top-right corner of the primary display. NOTE: Even though you are using this only for audio, a video signal IS required.  
4. In Windows sound control panel, disable the audio device on the primary display output. Enable audio on the 2nd display output.  
5. Configure your media players for the audio codecs you can support per [Software/OS Setup](/wiki/audio#softwareos-setup)
6. OPTIONAL: Use window management software to lock window placement to your primary display ([DisplayFusion](https://www.displayfusion.com/)/[MonitorSwitcher](https://sourceforge.net/projects/monitorswitcher/)).

 Video supported: Negotiated by HTPC and Display. DRMed content may not work properly if both display outputs are coming from the same GPU.  

 Audio supported: All  

**Scenario #4** - Your display does not have any or a decent (e)ARC port for Scenario #2, you don't have a sound system with resolution/refresh pass-through capabilities >= your display (#1), and/or you don't want to use multiple display outs to set up an extended display in your OS for separate video/audio (#3).

<!-- <img src="https://i.imgur.com/f2qsP4W.png" width="550" height="300" alt="DIAGRAM"> -->
<img src="https://i.imgur.com/vpUWS5B.png" width="550" height="300" alt="DIAGRAM">

This is primarily an alternative to Scenario #2 where your display doesn't support (e)ARC and where you don't want to or can't use Scenario #3 to solve this with multiple display outputs in your OS, either out of navigational or visual annoyance.  
This can be done with an HDMI Audio Extractor or a Splitter, depending on the display requirements.  
An Extractor is more common and usually used with a single display and audio outputs, ideally HDMI-based ones like AVRs/Soundbars with an HDMI In, or Soundbars with only an HDMI (e)ARC port; if an (e)ARC only soundbar, make sure the extractor you choose supports this.  
Using an extractor to extract an HDMI audio signal to optical or 3.5mm analog should be a last resort, as there are better [PCIe/USB-based options](/wiki/audio#accessories) to do this straight from your HTPC (Scenario #5), without interrupting the HDMI signal.  
A Splitter is used for multiple display outputs. Sometimes these terms are used interchangeably.  
See the [Accessories](/wiki/audio#accessories) section for recommendations, reading the options carefully.  
Note that not these devices are built the same and can vary dramatically in price, depending on feature set and reliability.   

1. Connect the HTPC's primary HDMI output to an [HDMI Extractor](/wiki/audio#accessories).
2. Connect the 1st output of the HDMI Extractor to your Display.  
3. Connect the 2nd output of the HDMI Extractor to your Sound system. For a splitter, 2nd output to your 2nd display.  
4. Set the dip switches on the HDMI Extractor to the desired behavior for display/edid priority.  
5. Configure your media players for the audio codecs you can support per [Software/OS Setup](/wiki/audio#softwareos-setup)  

 Video supported: Negotiated by HTPC and Extractor/Splitter, set by dip switches.  

 Audio supported: *HDMI:* All. *Optical:* Stereo PCM/Lossy DD 5.1/DTS 5.1. *RCA:* Stereo/Surround analog. *3.5mm:* Stereo analog. [Gaming audio setup](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system)   

 NOTE: Extractors: These **WILL NOT DECODE** audio codecs; they just get passed through the output connector, so do not try to bitstream something like DD/DTS and use a sound system that doesn't support these codecs; you will get NO audio. You either have to decode the audio to PCM on your HTPC first or use a decoder box behind the HDMI/optical port.  
 NOTE: Splitters: DRMed content may not work due to old HDCP support, CEC may not work, Displayport splitters have a limit of 4K@60Hz on the primary conn. when using audio on the secondary conn.  

**Scenario #5** - Your HTPC does NOT have multiple display outputs, but does have an Optical/S/PDIF/3.5mm ports

<img src="https://i.imgur.com/dnBBvX3.png" width="550" height="300" alt="DIAGRAM">

In this scenario you will likely be bitstreaming through Optical, or in the case of 3.5mm jacks, decoding audio on the HTPC. If you do not have these on your motherboard, there are [USB and PCIe-based sound cards/adapters](/wiki/audio#accessories).  

1. Connect the HTPC's primary HDMI output to the display's HDMI input, i.e. HTPC (HDMI) -> TV (HDMI).  
2. Connect the HTPC's optical/3.5mm output to the sound system's optical/RCA/3.5mm.. input, e.g. HTPC (Optical) -> Sound System (Optical).  
3. Configure your media players for the audio codecs you can support per [Software/OS Setup](/wiki/audio#softwareos-setup)  

 Video supported: Negotiated by HTPC and Display  

 Audio supported: *Optical:* Stereo PCM/Lossy DD 5.1/DTS 5.1. *3.5mm/RCA:* Stereo/Surround analog. [Gaming audio setup](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system)  

<!--
**Scenario #6** - DEPRECATED - See #4 - Your HTPC does NOT have multiple display outputs, does not have an Optical/SPDIF port, and your display does not have a HDMI ARC or Optical port

<img src="https://i.imgur.com/vpUWS5B.png" width="550" height="300" alt="DIAGRAM">

If you have only an ARC/eARC port on your sound system (like a cheaper soundbar), use a [HDMI Extractor](/wiki/audio#accessories) with an eARC output.  
**An extractor should be a last resort, especially for optical or analog as there are many [USB and PCIe-based sound cards/adapters](/wiki/audio#accessories) out there for PCs and interuppting the HDMI signal should be avoided**
 
1. Connect the HTPC's HDMI output to a [HDMI Audio Extractor](/wiki/audio#accessories)'s HDMI input, i.e. HTPC (HDMI) -> Audio Extractor (HDMI).  
2. Connect the HDMI Audio Extractor's HDMI output to the display's HDMI input, i.e. Audio Extractor (HDMI) -> TV (HDMI).  
3. Connect the HDMI Audio Extractor's HDMI audio/Optical/RCA/3.5mm ports to the sound system's HDMI/Optical/RCA/3.5mm ports.  
4. Configure your media players for the audio codecs you can support per [Software/OS Setup](/wiki/audio#softwareos-setup)  

 Video supported: Negotiated by HTPC, Display and HDMI Audio Extractor  

 Audio supported: HDMI (all), Stereo PCM, Lossy DD 5.1/DTS 5.1 (optical), Stereo PCM (RCA), or Stereo/Surround analog (3.5mm). [Gaming audio setup](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system)  

 NOTE: An audio extractor will not DECODE audio codecs, it just passes it through its output connector. If you send such a bitstreamed signal into it and expect audio out of its analog connectors, you will get NO audio; you either have to pass PCM in to get audio out of those connectors, or use an AVR/decoder box behind the HDMI/optical port.  
-->

**Scenario #6** - Your HTPC does have multiple display outputs (either hdmi or displayport) but your sound system does NOT have a HDMI port

<img src="https://i.imgur.com/jl7rIf7.png" width="550" height="300" alt="DIAGRAM">

1. Connect the HTPC's primary HDMI output to the display's HDMI input, i.e. HTPC (HDMI) -> TV (HDMI).  
2. Connect the HTPC's 2nd display output (either from motherboard or dGPU) to a [HDMI Audio Extractor](https://www.amazon.com/OREI-HDA-912-Audio-Converter-Extractor/dp/B07BHYXVTY)'s HDMI input. If Displayport, use a PASSIVE [Displayport->HDMI cable](/wiki/components#video-cablesadapters) or adapter. e.g. HTPC (HDMI/Displayport) -> Audio Extractor (HDMI).  
3. Connect the HDMI Audio Extractor's Optical/RCA/3.5mm ports to the sound system's Optical/RCA/3.5mm ports, i.e. Audio Extractor (Optical/RCA/3.5mm) -> Sound System (Optical/RCA/3.5mm).  
4. Connect a [HDMI dummy plug](https://www.amazon.com/Headless-Display-Emulator-Generation-Single/dp/B07FB8GJ1Z) to the HDMI Audio Extractor's HDMI Out port.  
5. Set the 2nd display output in your OS as an extended display at a resolution of 720p@60Hz. Drag this display to the top-right corner of the primary display.. NOTE: Even though you are using this only for audio, a video signal IS required.  
6. In Windows sound control panel, disable the audio device on the primary display output. Enable audio on the 2nd display output.  
7. Configure your media players for the audio codecs you can support per [Software/OS Setup](/wiki/audio#softwareos-setup)  

 Video supported: Negotiated by HTPC and Display  

 Audio supported: *Optical:* Stereo PCM/Lossy DD 5.1/DTS 5.1. *RCA:* Stereo/Surround analog. *3.5mm:*: Stereo/Surround analog. [Gaming audio setup](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system)  

 NOTE: An audio extractor will not DECODE Dolby/DTS audio, it just passes it through to the optical connector. If you send such a signal in and expect audio out of the RCA/3.5" connectors, you will get NO audio; you either have to pass PCM in to get audio out of those connectors, or use an AVR/decoder box behind the optical port, like [this](https://www.amazon.com/J-Tech-Digital-Optical-Toslink-Converter/dp/B01A1HQE38).  

<!-- Sub-Section -->

### **Software/OS Setup**  

There are 2 separate ways to audio can be processed between your HTPC and your sound system, **Decoding** and **Bitstreaming**.  

Depending on your use-case **you may be using one or both**.  

A use-case where you'd use both is where you want to bitstream Dolby/DTS codecs from a media player(s), but send decoded PCM for games or other non-encoded content (music, youtube, etc..), or codecs that can't be bitstreamed.  

You should **configure Scenario #1 for any decoded PCM first and then, optionally, configure Scenario #2 for bitstreaming Dolby/DTS encoded content**.  
**Do NOT continue on until you know what codecs your sound system, display and related audio interfaces support (per above research/setup) and [which you want to use](/wiki/audio#what-kind-of-audio-is-supported-on-a-htpc)**

**Scenario #1: DECODING/CHANNELIZATION**  

The first way is decoding and channelization. This means the media application playing your content converts the audio to the common PCM format you read about above and sends it to your sound system through the OS mixer/renderer (e.g. Windows DirectSound), for use over a digital or analog audio interface. The target sound system has no knowledge of the codec being played, if there was one.  

This scenario applies for such things as **Gaming**, analog audio interfaces, non-bitstreamable codecs (AAC/FLAC/AC4), sound system/display hw where bitstreamed codecs are not supported, streaming services that only support Stereo, and/or when you want to modify the audio using middleware (upmixing, equalizing, creating fake spatial audio).

**On a Windows HTPC, this is the DEFAULT scenario for audio and Stereo is the default output unless configured below!**  

Start by setting up your Speaker configuration in your OS so it knows how many channels your sound system has.  

To do this in Windows:
 - Open Windows Sound control panel (run mmsys.cpl) -> \<your_audio_device\> -> Configure
 - Select your speaker configuration -> Next -> Optionally, configure the speakers you have/don't have. Click 'Test' and confirm all channels you're configuring are being represented properly.
 - Optionally, enable the speakers as Full-Range if you don't have a subwoofer or if you have a Sound System (AVR, analog speakers, DAC, or sound card) that can/you want to manage the subwoofer cross-over frequency.  

To do this in Linux:
 - Run `alsamixer` from a terminal window
 - Press F6 to select your audio device
 - Change Channel Mode/Mappings to your speaker configuration, e.g. 6 for a 5.1 sound system.
 - Make sure the device's master/speaker/relevant channels (S/PDIF for HDMI/Optical) are un-muted (set to 00 and not MM)
 - Optionally, run `pavucontrol`. *HDMI/Displayport/S/PDIF*: Set Configuration->Profile to Digital Surround (5.1/7.1) or Digital Stereo (2.0). Output Devices-> Disable \<audio codecs\> you want to decode and not bitstream. Set Port to HDMI/Displayport/S/PDIF. *Analog*: Set Configuration->Profile to Analog. Set port to Speakers.

To do this in macOS:
 - Run the Systems Settings/Preferences app. Go to Accessibility -> Audio. Disable "Play stereo audio as mono"
 - Run the Audio MIDI Setup app
 - Select your \<your_audio_device\> and click "Configure Speakers"
 - Select your speaker configuration. Click Apply. Test each speaker. Click Done

**If you're trying to configure more than Stereo but the option isn't available or channels aren't being represented, it's usually because:**
 - Your setup is limited by hardware (audio interfaces, sound system support, display passthrough mis-configuration). Double-check that all the connected equipment and interfaces support PCM in the channel config you want. For instance, don't use an Optical or regular ARC audio interface that only supports PCM 2.0 as per above and try to configure PCM 5.1 surround; if you need must use these interfaces, re-encode [your media](/wiki/audio#my-sound-system-only-supports-decoding-dolby-digital-but-i-want-to-play-content-with-varying-formats-how-do-i-re-encode-it-all-to-dolby-digital) or [game audio](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system) to a bitstreamable codec, like Dolby Digital Live with a supported sound card or APO Driver. 
 - Your setup is limited by software or a mis-configuration. You haven't set up audio passthrough properly in your display, your sound system is not in direct mode, your speakers are mis-configured at your sound system or you installed/configured middleware audio software (like an APO, Spatial Sound, Mixer, Dolby Access/DTS Connect) before doing this setup.

*If you select a speaker configuration that is more than what your played content provides, for instance you choose 5.1 speakers and play a Stereo source, Windows will output the source as 5.1 but with only the Stereo speakers containing audio. This will limit your sound system's ability to upmix Stereo sources to Surround or Multi-Channel*  

Now you can proceed to setting up specific applications and decoding of media/games.  

- *Setting up Decoding for Media (if **NOT** bitstreaming below):* 

    - You should configure your media application(s), by setting the sound device/audio renderer to "DirectSound" or "System Default". "DirectSound" sits between the application and the audio driver, controlling the channel layout and audio stream.  
In media applications, the most popular ones will have the codecs to decode up to **Dolby TrueHD**, **DTS-HD MA** and many others (object metadata overlays like Dolby Atmos/DTS:X can NOT be channelized or meaningfully used by the PC without professional software; you must bitstream those codecs to an AVR or sound processor).  

    - You can force Windows apps that don't have sound configurations (like browsers) to decode encoded formats like DD/DTS to PCM by disabling the "Allow applications to take exclusive control of this device" setting in the Properties->Advanced section of your control panel's sound device.  

    - After you've configured your app(s)
      - Play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below
      - Output on your sound system should show as “LPCM”/”Multi Ch In”/”Uncompressed”. If they show as anything else, you either haven't configured it properly or have turned on a listening mode on your sound system rather than Direct/Decode.
      - When you play audio you SHOULD be able to change the volume on the HTPC and hear a difference.  

- *Setting up for Gaming:*
   - If you're playing games with just PCM or using Analog, you're done. If you're doing advanced setups like using Dolby Atmos or Dolby Digital Live, see the [Gaming section](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system) below for caveats and advanced setup.

- *If you want to downmix content:*
   - Choose ONE of the following options
   - Configure the speaker configuration in your window's sound device as your desired channel output.
   - Configure the speaker configuration in your media applications to the speakers you want to downmix to, e.g. 2.1. This varies. Each app usually has their own audio mixing filter
   - See also: [Why is the volume of my audio so wide ranging? e.g. voices are quiet, explosions are loud](/wiki/audio#why-is-the-volume-of-my-audio-so-wide-ranging-eg-voices-are-quiet-explosions-are-loud)

- *If you want to upmix content:*
   - Choose ONE of the following options
   - Use one of the upmixing listening mode(s) on your sound system (e.g. Dolby Surround/Dolby Pro Logic/DTS Neural), if available.
   - Configure the speaker configuration in your media applications to the speakers you want to upmix to, e.g. 5.1. This varies. Each app usually has their own audio mixing filter, but may also include LAV audio decoder filters to do normalize/DRC/etc...
   - Use a system-wide upmixer, such as [Equalizer APO + Peace Equalizer GUI](/wiki/audio#audio-software), with Stereo Effect *OR* [Voicemeter Banana](https://vb-audio.com/Voicemeeter/banana.htm) with [Stereo Repeat](https://voicemeeter.com/mix-down-and-mix-up-the-voicemeeter-bus-modes/)
   - To virtualize sound for headphones, use [HeSuVi](https://sourceforge.net/p/hesuvi/wiki/Help/). 
   - If available, set your window's sound device to use the 'Speaker fill' enhancement.
   - Install Dolby Access and configure Dolby Atmos for Home Theater in your sound device's speaker config

- *Other:*
  - Some OS sounds/applications primarily output audio as PCM exclusively (e.g. youtube in web browsers).
  - If you want to fit Surround into audio interfaces that only support Stereo, see [here](/wiki/audio#how-can-i-transport-surround-sound-over-a-stereo-only-audio-interface) 
  - There are advanced things you can do by using application middleware and external filters like [transcoding audio codecs](/wiki/audio#my-sound-system-only-supports-decoding-dolby-digital-but-i-want-to-play-content-with-varying-formats-how-do-i-re-encode-it-all-to-dolby-digital), decoding obscure codecs and advanced mixing. See the 3rd Party sub-section of the Audio Software section above.  

**Scenario #2: BITSTREAMING**  

The second scenario is bitstreaming (pass-through). This means the application playing your content sends the audio to your sound system **untouched** and allows the sound system to decode it, when supported.  

This scenario would be used with encoded codecs like Dolby and DTS, on digital audio interfaces like HDMI and Optical (i.e. not 3.5mm/RCA).  

For codecs your sound system can't support for bitstreaming, your HTPC will decode them to PCM per the Decoding section above. This also applies to codecs that are generally not bitstreamable like AAC, MP3, FLAC and WAV. If you want to transcode them into a bitstreamable codec, like Dolby Digital, see [here](/wiki/audio#my-sound-system-only-supports-decoding-dolby-digital-but-i-want-to-play-content-with-varying-formats-how-do-i-re-encode-it-all-to-dolby-digital).

On a Windows HTPC, this is usually done per media application by telling the audio renderer in it which codecs to bitstream. It may also involve setting the sound device in the app to "WASAPI Exclusive". WASAPI allows the application to talk directly to the audio driver.  

**Follow the application-specific setup instructions for Bitstreaming in the next section**  

- NOTES:  
  1. You know this way is configured correctly because when you play audio you should NOT be able to change the volume on the HTPC and hear a difference. The volume is only controlled through the sound system.  You should also see a codec name or indicator on your AV Receiver display.  
  2. For applications that support bitstreaming, changing settings in the Windows Sound control panel means nothing. Bitstreaming bypasses any Speaker Setup config (Stereo/Surround).  

<!-- Sub-Sub-Section -->
<!-- #application-specific-setup-for-bitstreaming -->

#### **Application-Specific Setup For Bitstreaming**

Most media players have audio passthrough support built-in, but it must be configured using the following instructions.  
*If you need more advanced functionality, you can use filters external to your media player (where supported). See the EXTERNAL: sub-section below.*  

COMMON REQUIREMENTS (Windows):  
1. Make sure the drivers are installed for your GPU, if using HDMI; if an Intel GPU, the Intel HD Audio driver and the Intel Management Engine driver. If Nvidia, the Nvidia HD Audio driver. If AMD, the AMD High Definition Audio driver. If Optical, the audio drivers for your motherboard or add-in sound card (realtek, soundblaster, xonar, etc..)  
2. If you're using **Windows 11 24H2** that was installed from scratch, install the AC-3/Dolby Digital codec from [here](https://www.majorgeeks.com/files/details/dolby_ac_3ac_4_installer.html) first.  
3. Open Windows Sound control panel (run mmsys.cpl) -> \<your_sound_device\> -> Properties
   - Supported Formats: Confirm codecs you want to bitstream are listed. If not, confirm support in Hardware Setup steps
   - Advanced: Enable "Allow applications to take exclusive control of this device".

COMMON REQUIREMENTS (Linux):  
1. Remove pulseaudio packages to use ALSA. `apt remove pulse*`
2. Run alsamixer from a terminal window
3. Press F6 to select your audio device
4. Choose HDMI or S/PDIF output. Enable IEC958 option, if available. Unmute output (Set to "OO")

BROWSERS/STREAMING SERVICES:  
1. Make sure your service supports a bitstreamable codec (Dolby/DD). See: [Wiki:FAQ:What resolution and audio is supported on streaming service X?](/wiki/faq#what-resolution-and-audio-is-supported-on-streaming-service-x)
2. Install the app for your service from the Microsoft store or use the Microsoft Edge browser.
3. If Netflix 5.1+, Apple Music or Tidal, install and configure Dolby Access as per [Netflix's help page](https://help.netflix.com/en/node/14163) and reboot.
4. DD 5.1 on streaming services does not work natively over Optical directly from an HTPC. If you must use Optical, either encode system-wide audio to Dolby Digital per the alternatives instructions of [this section of the wiki](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system) or run HDMI to your display and then Optical to your sound system.
5. Test your browser's audio capabilities with [Dolby's capabilities test website](https://ott.dolby.com/codec_test/index.html)

MPC-HC:  
These steps assume you have the latest version of [MPC-HC clsid2](https://github.com/clsid2/mpc-hc/releases)  
1. View->Options->Playback->Output->Audio Renderer: System Default/SaneAR Audio Renderer.  
2. View->Options->Internal Filters->Audio Renderer:
   - SaneAR Audio Renderer Enabled: checked
   - Device: Select the audio device you will be using for bitstreaming
   - Exclusive mode: checked (if unchecked, other apps will be able to play audio while mpc-hc is open, but playback may not be nominal)
3. View->Options->Internal Filters->Audio decoder (button)
   - Bitstreaming->Formats->Enable the codecs your sound system supports decoding.
   - Enable System Tray Icon: checked
4. View->Options->Internal Filters->Audio decoder (button)
   - Bitstreaming->Formats->Enable the codecs your sound system supports decoding.
   - Enable System Tray Icon: checked
5. Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.  
6. If configured correctly, you should see the blue LAV Audio icon in the system tray. Click on it and then on the Status Tab to see the audio being bitstreamed. Confirm the codec you're playing is the same as is shown on your sound system.  

MPC-BE:  
These steps assume you have the latest version of [MPC-BE](https://sourceforge.net/projects/mpcbe/files/MPC-BE/)  
1. View->Options->Audio->Audio Renderer: MPC Audio Renderer->Properties->WASAPI Mode: Exclusive->Allow bit-exact output: checked  
2. View->Options->Internal Filters->Audio Decoders (tab)->Audio decoder configuration (button)->Pass-through->Enable the codecs your sound system supports decoding  
3. Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below. Confirm the codec you're playing is the same as is shown on your sound system. 

POTPLAYER:  
1. Preferences/F5 key->Audio
   - Audio Renderer: Select "Built-in WASAPI Audio Renderer" from drop-down
     - Click "..." button
     - Use exclusive mode: checked, Device: \<audio device you will be using for bitstreaming\> 
   - Click "Set Built-In Audio Decoder" button
     - Pass Through (S/PDIF/HDMI)->Select "Default Pass-through Muxer" from drop-down for each Codec your sound system supports decoding
2. Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.
3. If not playing correctly, check the Playback/System Information screen (Cntrl-F1) that the Audio Info decoder is using "Built-In WASAPI.." and not something else. Confirm the codec you're playing is the same as is shown on your sound system.  

VLC:  
1. Tools->Preferences->Show Settings (All)->Audio
   - Expand "Output modules"  
   - Output modules->Audio output module: Windows Multimedia Device output  
   - MMDevice->Output back-end: Windows Audio Session API output, HDMI/SPDIF Audio Passthrough: Enabled - for all codecs, or Enabled (AC3/DTS only) - for if your sound system only supports decoding regular DD/DTS. Output Device: \<audio device you will be using for bitstreaming\>
   - *Linux*: Audio->Output modules->ALSA. Audio Output Device: \<audio device you will be using for bitstreaming\>, Audio Channels: 7.1
2. Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below. Confirm the codec you're playing is the same as is shown on your sound system. 

KODI:  
1. Make sure audio output device is connected
2. Kodi->Settings->System->Audio->Audio output device: WASAPI
3. Change settings view on bottom-left to "Expert"
4. Settings->System->Audio->Allow Passthrough: On, Passthrough Output Device: <HDMI/Optical Device>  
5. Settings->System->Audio->XXX capable receiver: Enable the codecs your sound system supports decoding  
6. Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below. Confirm the codec you're playing is the same as is shown on your sound system.
7. *Linux*: [https://forum.kodi.tv/showthread.php?tid=356360](https://forum.kodi.tv/showthread.php?tid=356360)

PLEX HTPC/PLEX MEDIA PLAYER:  
1. Settings->Audio->Device Type: HDMI/SPDIF  
2. Settings->Audio->Channels: Auto (or 2.0 if spidif)  
3. Settings->Audio->Device: Auto/<HDMI/SPDIF Device>  
4. Settings->Audio->Exclusive Mode: Enable  
5. Settings->Audio->Passthrough: xxx: Enable the codecs your sound system supports decoding  
6. Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below. Confirm the codec you're playing is the same as is shown on your sound system.  

PLEX FOR WINDOWS:  
1. Settings->Player->Exclusive Mode: Enable  
2. Settings->Player->Audio Device: <HDMI/SPDIF Device>  
3. Settings->Player->Audio Device Kind: <HDMI/SPDIF>  
4. Settings->Player->Channels: Auto (or 2.0 if spdif)  
5. Settings->Player->Passthrough xxx: Enable the codecs your sound system supports decoding  
6. Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below. Confirm the codec you're playing is the same as is shown on your sound system.  

EXTERNAL: OPTIONAL: If you need/want an advanced/specialized audio decoder/filter external to your app/player:  
1. Install the external [LAV Filters](https://github.com/Nevcairiel/LAVFilters/releases) software.  
2. Run the "LAV Audio Configuration" app. Under Audio Settings->Bitstreaming, enable/check the codecs you want to bitstream. Check "Enable System Tray Icon".    
3. Configure your media player app to use an external filter (e.g. MPC-HC/BE->View->Options->External Filters->Add Filter->LAV Audio Decoder->Prefer)  
4. Restart your media player app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.  
5. If configured correctly, you should see the blue LAV Audio icon in the system tray. Click on it and then on the Status Tab to see the audio being bitstreamed. Confirm the codec you're playing is the same as is shown on your sound system.  

<!-- Section -->

## Common Questions

<!-- Sub-Section -->

### What kind of audio is supported on a HTPC?

OS: *Windows*: Up to LPCM 7.1, Dolby TrueHD Atmos (8.1.4.4), DTS:X (8.1.4.4). *Linux*: Up to 7.1 LPCM, Dolby TrueHD Atmos, DTS:X. *MacOS*: Up to 7.1 LPCM, Dolby Digital+ Atmos, No DTS.  

Media Player Apps: Up to [Dolby TrueHD Atmos, DTS:X](/wiki/audio#audio-formatscodecs)  

Blu-Ray Media: Required: LPCM <= 7.1, DTS, Dolby Digital <= 5.1. Optional: [Dolby Digital+ 6.1-7.1, Dolby TrueHD 1.0-7.1 Atmos](https://forum.blu-ray.com/showthread.php?t=159814), DTS-HD/MA 7.1, DTS:X  

Streaming Services: See [Wiki:FAQ:What resolution and audio is supported on streaming service X?](/wiki/faq#what-resolution-and-audio-is-supported-on-streaming-service-x)  

Gaming: [PCM 5.1/7.1, Dolby Digital Live w/supported sound card or APO, Dolby Atmos w/Dolby Access app](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system)

[Web Browsers](https://en.wikipedia.org/wiki/HTML5_audio)  

<!-- Sub-Section -->

### Why is the volume of my audio so wide ranging? e.g. voices are quiet, explosions are loud

If you are playing audio with a different channel configuration than the number of speakers you have, you will be missing some audio fidelity. 
For example, you may notice that voices are very quiet if you are playing Surround sound (5.1+) when you have less than 5.1 distinct speakers. This is because voices are in the center channel of surround sound audio, which is not present in sounds systems that are stereo only or lower-quality soundbars.  

There are a number of ways to solve this, but there is usually not one silver bullet. You may use one or more of the following methods (such as mixing + DRC + normalize) and depending on your sound system configuration (bitstreaming vs not), capabilities, software used, and even just what sounds best to you.  

1. If you ARE bitstreaming, you won't be able to change anything in your HTPC. Check if your sound system (AVR, soundbar, etc..) has built into it features like Dynamic Range Compression/Dynamic Volume/EQ, Downmixing and/or the ability to boost certain channel/speaker levels. DRC/Dynamic Volume/EQ is a good place to start.  

2. If you're NOT bitstreaming and you're using Windows, make sure the speaker config in Windows sound control panel is configured to match the speaker configuration you have or are mixing down to in #3.  

3. If you're NOT bitstreaming, Downmix content that doesn't match your speaker configuration. [Downmixing](https://i.imgur.com/TbrG9m4.png) will try to mix the extra channels down into your current, supported number of channels. VLC, media players using Internal/External [LAV](https://github.com/Nevcairiel/LAVFilters/releases) filters audio decoder, and [ffdshow](https://sourceforge.net/projects/ffdshow-tryout/files/Official%20releases/) all have Mixing options for this. Provide it with your speaker configuration and it will mix extra channels down to that config. You can even boost certain channels, like the Voice (center) channel in the mix. This is a good start when you know what channels you want to emphasize.  

4. If you're NOT bitstreaming, Enable Dynamic Range Compression in your media player/middleware. DRC squashes or flattens your audio based on a ratio so the lows and highs are closer together. MPC's (and in turn LAV's) compressor is basic and controlled as a % lowered from 100%. You can start setting it to 50% for moderate compression and see how it sounds for you.  
VLC's compressor gives you more control and you can start by setting it to a RMS/Attack/Release/Threshold/Ratio/Makeup of 0/1.5ms/300ms/-20dB/3.0:1/1dB/15dB. A higher ratio (anything > 8.0:1) will compress more and is akin to a limiter.  
MPC-BE has a ffmpeg filter preset called "compand" under its Sound Processing section.  
Internal/External LAV filters have a DRC option in the Audio Decoder for AC3/E-AC3 formats.  
For system-wide, use [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) with VST-based compressors like [MJUC](https://klanghelm.com/contents/main.html) or [RoughRider](https://www.audiodamage.com/pages/free-and-legacy).  
You can read more about DRC [here](https://www.realhd-audio.com/?p=6749) and [here](https://www.realhd-audio.com/?p=3294).  

6. If you're NOT bitstreaming, Enable Volume Normalization in your media player/middleware. Normalization finds the highest peak and basically raises the rest of the audio up to that level. Normalization can and usually is used in conjunction with DRC above, after the fact. DRC will flatten the audio and then Normalization will make the whole thing louder. Normalization can also allow you to manually boost channel levels (like in ffdshow's Volume control), before downmixing.  
VLC's volume normalizer can also work the opposite way, as more of a gain reducer; You can start with Buffers of 10 and if you set Max Vol Level to < 1 it will make it quieter; if you set the Level to > 1 it will make it louder.  
MPC-BE has Auto Volume Control under its Sound Processing section.  
Internal/External LAV filters have a Normalize Matrix option in the Mixing section of the Audio Decoder.  
You can read more about Normalization [here](https://www.realhd-audio.com/?p=6749) and [here](https://www.realhd-audio.com/?p=3294).  

7. If you're NOT bitstreaming, Use an Equalizer in your media player or system-wide middleware to emphasize or de-emphasize the relevant frequencies. For better voice emphasis, start by lowering the < 100Hz range and boosting the 1000Hz-4000Hz range. The JRiver and VLC players have equalizers.  
For system-wide, use [FXSound](https://www.fxsound.com/) or something more advanced, like [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) middleware plus the [Peace Equalizer GUI](https://sourceforge.net/projects/peace-equalizer-apo-extension/).  

9. If you're using a sound system or TV, check for a volume leveling/boost mode on it. This may be called Auto Volume, Night Mode, Dynamic Range or Volume Leveling for leveling out frequencies or Clear Voice to boost center channel frequencies on voices.  

10. If you're playing local content, re-encode the audio stream in the content to your speaker configuration. For example, to fix 5.1 for stereo you might use FFMpeg's [dynamic audio normalization](https://ffmpeg.org/ffmpeg-filters.html#dynaudnorm) with the flag "-af dynaudnorm" to level out the audio, or [downmix](https://trac.ffmpeg.org/wiki/AudioChannelManipulation) with the flag "-ac 2" to downmix the channels. Alternatively, use [eac3to](https://en.wikibooks.org/wiki/Eac3to/How_to_Use) with the flag "-downtoStereo" or "-downDPL". This is more work up front, but if you want the audio consistent across a wide range of media players/clients, which may or may not have audio normalization functionality, this becomes a more feasible option. If you need to change content on a mass scale, look at the [Tdarr](https://tdarr.io/) server software. It can watch a number of folders and then use plugins to re-encode your audio streams based on conditions you specify.  

<!-- Sub-Section -->

### Why does my sound system only play Stereo/2-channels or PCM/Multi-channel when trying to bitstream a surround sound codec?  

1. You haven't set up your hardware/software correctly.  
 You haven't [followed the steps for setting up your PC hardware/software correctly for bitstreaming](/wiki/audio#application-specific-setup-for-bitstreaming)  
 You're trying to bitstream through a TV and you haven't configured the relevant settings in your TV for this.  Read your manual.  
2. You're looking in Windows sound control panel for the number of channels it detects. Windows sound control panel does NOT control bitstreaming. See the application bitstreaming setup section.  
3. You're trying to send/passthrough codecs over an unsupported audio interface or device.  
 e.g. You're trying to pass codec XXX through a TV with ARC but the TV doesn't support passthrough of codec XXX. You're trying to pass codec XXX to a soundbar that doesn't support decoding codec XXX.     
 Make sure all audio interfaces support the codecs you want to use. See sections above.  
 Make sure all devices (TV, soundbar, AVR) support the codecs you want to use. Read your manual.  
 If they don't, you'll have to change the way you connect things (see scenarios above), if possible OR have the unsupported codec transcoded into another, supported codec, either in your client or via a capable media server (like Plex). See [this section](/wiki/audio#my-sound-system-only-supports-decoding-dolby-digital-but-i-want-to-play-content-with-varying-formats-how-do-i-re-encode-it-all-to-dolby-digital) below.  
4. You're trying to pass game audio through an unsupported audio interface/device.  
 Game audio is usually PCM 5.1 and is only supported by certain audio interfaces. For instance, it's not supported by ARC or Optical. Check the sections above for the 
 proper interfaces for PCM 5.1. If you don't have one, see [this section](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system) below for how to convert Game audio into compatible Dolby Digital Live audio instead.  
5. The PC is detecting the number of supported channels and codecs from your sound system incorrectly  
 The EDID identification coming back from your display is telling your PC it only supports 2 channels or stereo.  
 See the [next section](/wiki/audio#why-does-my-operating-system-only-show-stereo2-channels-in-the-sound-control-panel-when-i-have-a-surround-sound-channel-system) for how to fix this.  
6. You're decoding the codec on your PC before you send it to your sound system.  
 This is common if you've installed middleware (like an equalizer or other APO software) to modify the audio signal on the PC first. It will usually decode the codec first to do this. If you're trying to bitstream the codec, this is not ideal.  
 Decide which is more important to you, bitstreaming or use of the middleware. If bitstreaming, don't use the middleware or find additional middleware to re-encode the audio.  
7. You're using an ACTIVE DP/USB->HDMI adapter or cable. You can't bitstream HD audio over an active adapter. The max you can do is PCM or regular DD/DTS. If you need to bitstream, use a PASSIVE [adapter](/wiki/components#video-cablesadapters).  

<!-- Sub-Section -->

### Why does my Operating System only show Stereo/2-channels in the sound control panel when i have a surround sound system?

In order to determine what audio codec/channel configuration is supported, the operating system will show what it's capable of for **PCM/decoded audio**, NOT bitstreamed audio (like Dolby Digital/DTS), in the sound control panel. If you don't know the difference, start reading at the beginning of this page for a primer.  
If you're using an audio interface in the chain that only supports Stereo PCM audio (for instance, Optical or ARC), then that's what it will show. 

If you're connecting your HTPC directly to a Display first, it can detect it as Stereo in the sound device configuration, per either the Display's internal speakers or older **HDMI ARC and Optical ports, which only support 2-channel PCM audio**.  
Make sure you have eARC and CEC enable on both your Display and Sound System and that your display is configured to bitstream/passthrough audio.  
Make sure to update the firmware/drivers on your TV, Sound System and GPU. and that you're using [certified HDMI cables](/wiki/components#video-cablesadapters), straight through, of the recommended max lengths

If you're confident [your display](https://www.rtings.com/tv/tests/inputs/5-1-surround-audio-passthrough) and sound system interfaces support PCM above 2 channels or support the codecs you want to bitstream, and you have configured them and your devices as such, this can possibly be solved by exporting the EDID data coming from the Display and then editing the Audio Block portion of it to add the audio formats supported by your sound system (**Way #2/#3** below). This should be considered a last resort.

Else, your options are..  
 - Change to a different HW setup to get around the audio interface limitation ([as per the setup scenarios above](/wiki/audio#hardware-setup))
 - Configure your media applications to use only bistreamed 5.1 codecs supported by your [audio interfaces](/wiki/audio#audio-transportsinterfaces) and TV. See the [Application-Specific Setup For Bitstreaming](/wiki/audio#application-specific-setup-for-bitstreaming) section.
 - [Encode your PCM 5.1 audio into Dolby Digital bitstreamed audio](/wiki/audio#my-sound-system-only-supports-decoding-dolby-digital-but-i-want-to-play-content-with-varying-formats-how-do-i-re-encode-it-all-to-dolby-digital)
 - Upgrade your display/[sound system components](/wiki/audio#what-kind-of-sound-system-should-i-get) that have the [limited interface(s)](/wiki/audio#audio-transportsinterfaces).
  
**If you're connecting your HTPC directly to a Sound System first**

If you're using Optical/SPDIF, this only supports Stereo PCM audio. Bitstream Dolby Digital or DTS instead [for media](/wiki/audio#application-specific-setup-for-bitstreaming) or Dolby Digital Live [for gaming](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system).  

If you're passing through video to a TV via HDMI (i.e. Scenario #1 in Hardware Setup above), it will sometimes detect the audio capabilities of the Display at the end of the HDMI link and not the capabilities of the Sound System; it's most prevelant when HDMI-CEC is enabled. This can sometimes be solved by a setting on your AV Receiver to tell it not to send HDMI audio through to the Display. See **Way #1** below. If that doesn't work, it is usually solved by exporting the EDID data coming from the TV and then editing the Audio Block portion of it to add the audio formats supported by your sound system (**Way #2/#3**).  

Way #1  

1. Check your sound system (esp AV Receiver) for a menu option controlling audio passthrough to the display.   
2. This setting should be set to AVR/AMP, i.e. set to process audio on the Amp/AV Receiver, not send it to the display  
3. Here are the options for some common mfgrs.
   - DENON: Menu->HDMI->Audio Out->AVR or AMP  
   - ONKYO: Receiver->Setup->Hardware Setup->HDMI->HDMI Audio/Audio TV Out->Off  
   - PIONEER: System Setup->Hardware->HDMI->Audio TV Out->Off or Receiver->Audio Parameter->HDMI->AMP
   - YAMAHA: Setup->Video/HDMI->HDMI Audio Output  
   - SONY: Settings->Audio->HDMI Audio->AMP  
   - OTHERS: See your manual. Look for "HDMI Control"/"HDMI Through"/"Audio TV Out" settings


Way #2  

1. Download and run [Custom Resolution Utility](http://www.monitortests.com/forum/thread-custom-resolution-utility-cru)
2. Select your particular display
3. Download the appropriate file "hdmi2-bitstream.dat" (for HDMI 2.0)/"hdmi-bitstream.dat" (for HDMI 1.x) from the link above. Import it into CRU. 
4. Double-click on the CTA-861 block in the "Extension blocks" section.
5. Double-click on the "Audio formats" block in the "Data blocks" section.
6. Add/Delete/Edit any additional formats and data blocks in there (such as Speaker Setup) as per what your sound system supports (if necessary).
7. Double-click on the "HDMI support" block in the "Data blocks" section.
8. Enable any Color formats in there as per what your display supports (if necessary).
9. "Ok" out
10. Run restart.exe to restart the graphics driver
11. Test playback of surround audio. If it doesn't play or play in all channels desired, then you didn't have an EDID problem and have a hardware compatibility one.

Way #3  

1. Download and run [MonInfo/Monitor Asset Manager](https://www.entechtaiwan.com/util/moninfo.shtm)
2. Export the EDID data to a .bin file
3. Download and run [Analog Way EDID Editor](https://www.analogway.com/emea/products/software-tools/aw-edid-editor/)
4. Import the .bin file
5. Add your audio formats, speaker allocation config, etc.. (add the CTA extension if necessary)
6. Save the .bin file
7. Download and run [Custom Resolution Utility](http://www.monitortests.com/forum/thread-custom-resolution-utility-cru)
8. Import the .bin file
9. Export to a .exe file. Exit CRU.
10. Run the exported .exe
11. Test playback of surround audio. If it doesn't play or play in all channels desired, then you didn't have an EDID problem and have a hardware compatibility one.

<!-- Sub-Section -->

### How do I get Netflix 5.1 surround sound working on a sound system without bitstreaming support?

If you can't bitstream Netflix Dolby Digital+ over a single, fully HDMI compatible chain, but you have an analog pcie/usb sound card or multi-HDMI setup, you can work-around the limitation.  
This workaround only works if your Windows sound device shows as supporting 5.1/7.1 Surround in the sound device configuration/speaker setup. It MAY work over optical coming out of your TV to your Sound System if your TV supports downmixing DD+ to DD, but that's outside the scope of our expertise.  
It is not clear how long the following workaround keeps effect. It may revert back to Stereo after closing the Netflix app/site or after a OS reboot.  

1. Download and install the Dolby Access app from the Microsoft Store
2. Set your preferred sound device's configuration/speaker setup/spatial sound to "Dolby Atmos for Headphones"
3. Open the Dolby Access app and check the Dolby Atmos for Headphones status shows 'Ready to use'
4. Open Netflix via the app or supported web browser
5. Find a Netflix title that shows as supporting Dolby Digital/Dolby Atmos/Spatial Audio
6. Play the title and set the audio to 5.1
7. Set your preferred sound device's configuration/speaker setup to 5.1 or 7.1. This may be in Control Panel->Sound or Sound Device->Advanced->More Sound Settings
8. Play desired Netflix Dolby Digital/5.1 title

<!-- Sub-Section -->

### Why does my HTPC change audio/display settings when switching inputs or waking from Sleep/Power up?
### Why does my sound system not work unless the display is on?

Sometimes when you change inputs or power on/off devices, especially in a certain order, your HTPC can change settings, like reverting your audio configuration from Surround Sound back to Stereo, changing your windows/icon layouts on your display, or disabling sound altogether (especially if your display is off).  

This can be because of a feature called Hot Plug Detection on your graphics cable. There are a couple potential solutions to this.

*Hardware*  

You can disable or workaround HPD, either by:
1. Taping over the relevant male connector pin on the cable coming out of your HTPC. On HDMI, this is pin 19. VGA, pin 12. DVI, pin 16. [Displayport, pin 18](https://myelo.elotouch.com/support/servlet/rtaImage?eid=ka01E0000004rEY&feoid=00N1E000006Nm3v&refid=0EM1E000002gndA). See [here](http://i.stack.imgur.com/Q1ZoJ.jpg) and [here](https://live.staticflickr.com/8055/8091356838_cdd27cbb56_z.jpg) for pictures on a HDMI cable.
2. Using a 1x2 [HDMI splitter](/wiki/audio#accessories) in between your GPU and Sound System, while leaving the splitter's 2nd output unconnected. The video signal should remain active as long as the splitter is still powered on, even if the connected display is off.
3. Using setup [Scenario #3/#4](/wiki/audio#hardware-setup) above.  

*Software*  

You can try forcing the resolution on display disconnect to keep the video signal detected, either by:  
1. Remoting into the HTPC with remote control software (Teamviewer, Chrome Remote Desktop, RemotePC), then disconnect the display's cable so it reverts to the "no monitor" resolution, then change it back to the resolution you want.  
Now when Windows detects no monitor on disconnect, it should keep the same resolution instead of auto-detecting it and re-positioning windows/resetting audio.  
2. [Use the CRU utility to lock your resolution](https://forum.kodi.tv/showthread.php?tid=251833&pid=3091782#pid3091782)

<!-- Sub-Section -->

### When I play my content, why does my audio drop-out?

You should read [this guide](https://drive.google.com/file/d/1N3FaJmIQicN8TEPzPzOegFepkeKatzY3/view?usp=sharing) for understanding real-time audio and the things that can affect its playback. For fixes to drop-outs, especially read Chapters 4 and 5.

The following things may fix and/or help you identify your problem:
1. If you're using HDMI/DP for your audio, re-install your GPU drivers clean, by first un-installing them with the [DDU Utility](https://www.guru3d.com/download/display-driver-uninstaller-download/).
2. Disabling all extra audio processing such as audio enhancements, re-encoding, mixing/equalizing, and/or spatial (Dolby Access/DTS Unbound) software. Test again.
3. Test with your Video driver's power management set to maximum performance; If Nvidia, also set Low Latency Mode to Ultra
4. If you're using HDMI/DP for your audio, test with the generic "High Definition Audio Device" Windows driver for your Display/HD audio device under Device manager->Sound, video, and game controllers->\<Display/HD audio device\>->Update Driver->Browse..->Let me pick..-->High Definition Audio Device
5. If the content is coming from over a network, copy it to local storage on the HTPC. Test again.
6. Your HDMI port may be going to an idle, power-saving state. See [here](/wiki/audio#when-i-play-my-content-why-does-the-audio-start-playing-with-a-delay) for solutions to keep it alive.
7. If you're bitstreaming an audio codec in your media player, disable it to decode the codec to PCM. Test again. If you usually are decoding the codec, enable bitstreaming for it, where possible. Test different audio codecs to see if the issue is specific to certain codecs.
8. Test with a different media player
9. If you're using HDMI/DP for your audio, try newer or older versions of your GPU drivers.
10. Run the [LatencyMon](https://www.resplendence.com/latencymon) utility during playback to help identify drop-out causes by other system hw/drivers. Network and USB devices are usual suspects. Disable this hardware, where possible, during a test.
11. If on Linux, you may be using a sound architecture that suspends audio after a period of time. See solutions listed in our question [here](/wiki/audio#when-i-play-my-content-why-does-the-audio-start-playing-with-a-delay)
12. If you're running your RAM at XMP/EXPO/DOCP speeds in BIOS, test with it off/run at JEDEC speeds. 
13. Replace your [video](/wiki/components#video-cablesadapters)/[audio](/wiki/audio#accessories) cables, perhaps due to loss of signal integrity because of excessive length, excessive terminations, bad cable quality and/or too high a resolution/refresh rate.
14. Run your audio through a different path, or in the most direct path to the sound system, to narrow down hardware causing the issue. See the scenarios at the beginning of this page for the most optimal setups.
15. Re-install your operating system to a clean state and test your content again before installing everything else.
16. Install a different version of your operating system. e.g. Windows 10 instead of 11. Install a different operating system (e.g. linux, libreelec to confirm or dis-confirm the behavior).

<!-- Sub-Section -->

### When I play my content, why is the audio out of sync with the video?

**If your audio is ahead of the video:**  
1. This can happen if the display is doing extra processing on the video, causing it to lag behind. To alleviate this, either use a mode on the display with low to no processing, like Game mode, or turn off heavy processing like Motion smoothing.  
2. This can happen if the HTPC is doing extra processing on the video, causing it to lag behind. Video upscaling or dynamic tonemapping in your player's video renderer can cause this (e.g. madvr). 
3. This can happen on certain displays if you're playing 24/25 fps content and have auto-refresh switching turned on for your media player software (meaning, when it sees 24fps content, it switches to 24Hz from 60Hz). Sometimes you can fix this by turning auto-refresh rate switching off, but then you run into motion smoothing problems playing 24fps at 60 Hz.
4. If all else fails, see below for common solutions.

**If your audio is behind the video:**  
1. It may indicate your HTPC is not powerful enough, specifically the CPU.  
2. It could also indicate (if it's specifically a PC) that you're running into a problem called DPC latency. This happens most prominently on older PCs where USB is in heavy use, like with storage devices or wi-fi adapters. This causes interruptions in the audio stream. You can run a [DPS Latency checker](https://www.resplendence.com/latencymon) program to see if this is happening to you.  
3. If you're using Bluetooth for your audio (such as a Bluetooth speaker or headphones), this is likely to happen, as Bluetooth has a fairly large delay in transit. The AptX LL protocol (on supported Bluetooth devices) tries to alleviate this in Bluetooth, but results are still less than optimal. Don't use Bluetooth audio when watching video content, where at all possible.  
4. If you're using a different path for your audio (like a HDMI connection to your TV and a separate HDMI connection to your sound system), you may see less of a delay if you use a lower resolution or refresh rate on the connection to your sound system. You should only need 720p@30hz.  
5. You may be doing too much audio processing on your HTPC. Disable any, or use less, audio enhancements on your audio device in the sound control panel, or use bitstreaming if you're currently letting the HTPC do audio decoding.
6. You may be re-encoding audio on your HTPC with something like APO Driver. Use lower-latency DTS Connect/Interactive instead of DD for the re-encoding format, where supported. Remove Local FX APO lines in FX Configurator, else investigate other HW scenarios that don't involve re-encoding, earc extraction/#3/#4/#5 with DDL sound card.  
7. You may be doing too much audio processing on your sound system. Disable any, or use less, audio enhancements on it, such as using Pure Direct sound mode on your AVR, if it's supported.  
8. If on Windows, you may be using a Power Plan that is lowering system performance on various devices. Create a High Performance power plan and re-test. You should also disable Power Management on your audio device in Device Manager, if available.  
9. You are using Dolby Access to send Dolby Atmos (e.g. Gaming) audio through a display to your sound system. This can cause a noticable delay. Make sure you set up your display to pass-through the audio correctly and don't use the Auto/PCM setting values. Alternatively, connect your HTPC to your sound system first, separate your audio and video paths with multiple connections, or use an audio extractor/splitter between the HTPC and display/sound system. See setup scenarios above. If none of that works, see the [Gaming section](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system) below for more options.
10. If all else fails, see below for common solutions.

*Common Solutions*  
1. If ahead/behind delays occur on specific content, it could indicate that the content was created (encoded) improperly or on a PC with less than ideal CPU/GPU performance. Test with [known good content](/wiki/video#where-do-i-find-additional-sample-video-files-to-test).  
2. Test with other [media player](/wiki/audio#audio-software) software.
3. Test with any middleware software (Dolby Access, DTS:Connect, re-encoders, re-samplers, equalizers, etc..) uninstalled.
4. Test with any hardware in between your HTPC and sound system (splitters, matrixs, extractors, etc..) removed.
5. Re-install your operating system or test from a live USB OS.
6. **If all else fails**, most media players (plex, kodi, mpc, etc..) and middleware software (such as [LAV](https://github.com/Nevcairiel/LAVFilters/releases), [APO Equalizer](https://sourceforge.net/projects/equalizerapo/)+[Peace GUI](https://sourceforge.net/projects/peace-equalizer-apo-extension/) or [ffdshow](https://sourceforge.net/projects/ffdshow-tryout/files/Official%20releases/)) have an option to either delay the audio with a time offset or have a feature that allows you to Sync Audio to Display. If you're using a AV Receiver it may also have a lipsync offset that you can alternatively set.  
 

<!-- Sub-Section -->

### When I play my content, why does the audio start playing with a delay?

You could be encountering a "feature" that causes a digital audio connection (SPDIF or HDMI) to go to sleep, [into a power saving D3 state](https://www.intel.com/content/dam/www/public/us/en/documents/product-specifications/high-definition-audio-specification.pdf), when audio stops playing for a period of time. It takes some time for the connection to come back to an active D0 power state, causing the delay.  
To workaround this use a program to keep the audio connection active, such as:
 - Windows: [Sound Keeper](https://github.com/vrubleg/soundkeeper), [HTPC AVR Sync](https://github.com/nunocordeiro/HTPC-AVR-sync), or [SPDIF KA](https://github.com/handruin/spdif-ka)
 - Linux: [This method](https://destinmoulton.com/notes/howto/linux-usb-audio-keep-alive-service/) which will play inaudible audio over the connection at all times and is more universal, [this method](https://wiki.scanframe.com/en/Configuration/Linux/audio-suspend-disable) if you're using Alsa/Wireplumber, or [this method](https://wiki.archlinux.org/title/PulseAudio/Troubleshooting#Pops_when_starting_and_stopping_playback) if you're using Pulseaudio.
 - Player: mpv (standalone/IINA/Plex): mpv.conf: audio-wait-open=1, audio-buffer=0.4, audio-stream-silence=yes

If you don't want to install software, on Windows you can try to force the D0 power state in the Registry:  
- Run regedit.exe  
- Navgiate to the following key in the tree and expand it: `Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e96c-e325-11ce-bfc1-08002be10318}` 
- Find your HDMI/SPDIF/DP audio device in the sub-key list (0000, 0001, 0002, etc..). You can click on each one and look at the DriverDesc Name in the right pane to find the one you use; the DriverDesc should match your audio device's name in Device Manager's "Sound, Video, and Game Controllers" category. Common ones are "Intel Display Audio", "Nvidia High Definition Audio..", "High Definition Audio.."
- *TIP: Relevant 00xx audio device keys will have their own sub-key menu!* 
- Expand your 00xx device's sub-key 
- Click on the PowerSettings sub-key 
- Find the IdlePowerState name in the right pane, check if the Data is NOT set to `00 00 00 00`. 
  - If so, double-click on the Name and change the Data to `00 00 00 00`. Click Ok. 
- Find the PerformanceIdleTime and ConservationIdleTime names in the right pane. Check if the Data is NOT set to `00 00 00 00` or `ff ff ff ff`. 
  - If so, double-click on the Name and change the Data to `00 00 00 00`. Click Ok. 
- Close the app. Reboot. Test. If the problem still occurs, change the PerformanceIdleTime and ConservationIdleTime data from `00 00 00 00` to `ff ff ff ff`. Reboot and test
- NOTE: Updating your GPU driver may reset these values forcing you to change them again!

You can also reference [this post](https://www.reddit.com/r/htpc/comments/vn3iuy/fixing_the_delay_when_starting_audio_from_windows/) for user experiences. 

<!-- Sub-Section -->

### How can I transport Surround sound over a Stereo only audio interface?

If your sound system supports it, you can use Dolby Pro Logic II/Dolby Surround matrix encoding.  
This will "downmix" and encode the extra surround channels inside a Stereo signal. Your sound system will then decode the matrix on the other end and try to put the surround audio into its proper speakers, even though the surround channels are no longer discrete. As such, it's not a perfect technology, but an approximation and usually introduces some cross-talk.  
This usually works over any audio interface, even analog. It is a popular tech used in old games and gaming emulation.  
To use it:  

- Configure the speaker configuration in your window's sound device as Stereo. Set the speakers as Full-Range.
- In your media application's audio decoder/filters mixing section, enable Dolby Pro Logic II/Dolby Surround matrix encoding.
  - MPC-HC: Options->Internal Filters->Audio Decoder->Mixing->Dolby Pro Logic II. Enabled Mixing: \<checked\>, Output: Stereo
- If your media player doesn't natively support it, install the 3rd party LAV Filters and add them to your media player.
- For system-wide, you can try and use Equalizer APO and [these configs](https://github.com/Dogway/emulation-random/tree/master/EqualizerAPO/Surround), else use the Dolby Digital 5.1 option below.

If it's not good enough for you, see the next section for encoding the audio to Dolby Digital 5.1, if your audio interface(s) and sound system supports that. 

<!-- Sub-Section -->

### My sound system only supports decoding Dolby Digital, but I want to play content with varying formats. How do I re-encode it all to Dolby Digital?

See instructions below for setting this up in your media player software.

KODI:  

   - Open Kodi
   - Make sure audio output device is connected
   - Kodi->Settings->System
   - Toggle settings view to "Expert"
   - Go to Audio submenu
   - Allow Passthrough: ON, Passthrough Ouptut Device: WASAPI : <Your HDMI/Optical Device>
   - Dolby Digital (AC3) capable receiver: ON, Enable Dolby Digital (AC3) Transcoding: ON
   - Disable every other codec listed that your sound system/interface isn't capable of decoding (E-AC3, DTS, etc..)
   - Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.

MPC-BE:  
   - Open MPC-BE
   - View->Options->Audio->Audio Renderer: MPC Audio Renderer->Properties->WASAPI Mode: Exclusive->Allow bit-exact output: checked
   - View->Options->Internal Filters->Audio Decoders (tab)->Audio decoder configuration (button)->Enable Pass-through->AC-3, Encode to AC-3
   - Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.

MPC-HC/Others:

   - Download and install [ffdshow](https://sourceforge.net/projects/ffdshow-tryout/files/Official%20releases/). Make sure you install the version that matches your player (i.e. the "64-bit" version for a 64-bit player. "generic build" for a 32-bit player).
   - In the Windows sound control panel, make sure you enable "Allow applications to take exclusive control of this device" in Your_Playback_Device->Advanced 
   - Open your media player
   - Go to player Options, then External Filters->Add Filter->"ffdshow Audio Processor". Highlight the filter. Set to "Prefer". Double-click on the filter to go into its config.
   - Enable "Resample" in the left-hand sidebar. Click on Resample, set Resample to 48000 Hz.  
   - Enable "Mixer" in the left-hand sidebar. Click on Mixer, set output to 3/0/2. Enable "LFE"  
   - Go to "Output" in the left-hand sidebar
     * AC3 (S/PDIF encode mode): checked  
   - Click Apply, Ok to close filter config. Click Apply, Ok to close player config.
   - Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.
   - (OPTIONAL) If you only want to re-encode certain formats, remove the "ffdshow Audio Processor" filter and add the "ffdshow Audio Decoder" filter instead. Repeat all the changes above in the filter's config, then click on "Codecs" in the left-hand sidebar and set every codec you don't want to re-encode to "disabled" under the Decoder column and the ones you do to a libXXX decoder.

<!--
     AC3FILTER  
   - Download and install [AC3Filter](https://www.ac3filter.net/download-ac3filter/). In the install, make sure you choose the driver options that match your player. i.e. the "64-bit" versions for a 64-bit player
   - Open your media player
   - Go to player Options, then External Filters->Add Filter->"AC3Filter". Highlight the filter. Set to "Prefer". Double-click on the filter to go into its config.
   - Set:
     - Output Format: 5.1 Surround
     - Rate: 48000
     - Enable "Use SPDIF"
     - Button: Apply, Ok to close filter conifg
   - Button: Apply, Ok to close player conifg
   - Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.
-->

<!--      * Pass-through (S/PDIF, HDMI): "Dolby Digital (AC3)" checked  -->

POTPLAYER:

  - Open Potplayer
  - F5 key->Audio
   - Pass-through Renderer: Default WaveOut Device
   - Speakers: <your speaker setup\> (if you do not want to encode Stereo sources to DD, set to: Same as input)
   - Output: Passthrough after AC3 re-encoding
   - Button: Set Built-in Audio Decoder
     - Pass-through (S/PDIF, HDMI): Enable
       - Button: Ok
   - Button: Apply, Ok
  - Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.

VLC:  

  - Open VLC
  - Tools->Preferences->Show Settings (Simple)->Audio  
  - Output Module: DirectX audio output  
  - Check box for "Use S/PDIF where available"  
  - Device: <Your Optical/HDMI device> 
  - Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.

PLEX HTPC/PLEX MEDIA PLAYER:
  - Open Plex HTPC
  - Settings->Audio
  - Device Type: HDMI/Optical
  - Device: <Your HDMI/Optical Device>
  - If Device is Optical: Check box for "Passthrough: Dolby Digital (AC3)". Uncheck box for "Passthrough: DTS"
  - If Device is HDMI: Check box for "Passthrough: Dolby Digital (AC3)". Uncheck boxes for "Passthrough: \<everything else\>"  
  - Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.

PLEX FOR WINDOWS:
  - Open Plex for Windows
  - Settings->Player
  - Audio Device: <Your HDMI/Optical Device>
  - Audio Device Kind: <Optical/HDMI>
  - If Device is Optical: Check box for "Passthrough: Dolby Digital (AC3)". Uncheck box for "Passthrough: DTS"
  - If Device is HDMI: Check box for "Passthrough: Dolby Digital (AC3)". Uncheck boxes for "Passthrough: \<everything else\>"
  - Button: Save Changes
  - Restart the app and play test channel-callout content from the [sample audio](/wiki/audio#where-do-i-find-sample-audio-files-to-test) section below.

SYSTEM-WIDE: If you want to encode all of your system audio into Dolby Digital, either for compatability, bandwidth reasons, or for volume-control reasons, see the ALTERNATIVES [section below on encoding gaming audio](/wiki/audio#how-do-i-configure-my-htpc-to-output-sound-for-games-to-my-sound-system) into Dolby Digital Live, which does the same thing, on a lower-level.  

NON-REALTIME: [Handbrake](https://handbrake.fr/), [ffmpeg-gui](https://www.videohelp.com/software/clever-FFmpeg-GUI), [eac3to](https://www.videohelp.com/software/eac3to), [tdarr](https://tdarr.io/)  

<!-- Sub-Section -->

### How do I configure my HTPC to output sound for games to my sound system?

First, most games output audio in the **[PCM 5.1](https://satsun.org/audio/)** format. Not all audio interfaces and connection schemes support this bandwidth; those that don't will give you 2.0/Stereo instead. Your PCM capabilities are what show up in your OS speaker configuration.  

The easiest and best way to connect your components is: PC (HDMI OUT) -> Sound System (HDMI IN) -> TV (HDMI IN/ARC). This will give you PCM 5.1 capability. See **Scenario #1** in the Hardware Setup section above for details

If you need **G-Sync/Freesync** (and not plain VRR) for gaming this may not work, as some AVRs/Soundbars won't pass through those VRR techs to the TV. If that's the case, and if you have **HDMI eARC** support on your Sound System and TV, you can connect: PC (HDMI OUT) -> TV (HDMI IN), TV (HDMI eARC) -> Sound System. See **Scenario #2** in the Hardware Setup section above for details before moving on.  

If neither scenario is viable, you should split up the video and audio paths with **Scenario #3** in the Hardware Setup section above. If not possible, see the "Alternatives" below.

Finish the basic setup by following the [Decoding / Channelization software setup](/wiki/audio#softwareos-setup) section above, to configure your speakers for Windows, if you haven't already. 

*ALTERNATIVES*  
If you can't support the above hardware methods, but have plain **ARC** support or even only **Optical**, you can use that, but **you will only get PCM 2.0/Stereo sound by default**. The only way around this to still get 5.1 sound is to encode the game audio with a tech called **Dolby Digital Live**. To do this, you can either:  

 1. Buy an internal/external sound card for your HTPC with Dolby Digital Live encoding support (e.g. Sound Blaster [SB1500/Z SE](https://www.ebay.com/sch/44980/i.html?_nkw=%28Z+SE%2CSB1500%29&_from=R40&LH_BIN=1&_sop=15)/X4/X3/AE-5+) and connect it via **Optical** to your Sound System. This is the least complicated, without messy 3rd-party software driver workarounds.  

 2. For **HDMI ARC/OPTICAL FROM TV**: Install the APO driver to encode everything from your PC into Dolby Digital. Read the *APO DRIVER SETUP* sub-section below for instructions.  

 3. For **OPTICAL/SPDIF FROM HTPC**: For Realtek motherboard-based Optical/SPDIF check if your motherboard's audio driver includes the Dolby Digital Live/DTS Connect feature. If not, on Windows, use the [patched drivers](https://github.com/Loliconera/Unlocked-Dolby-Digital-Live-DTS-Interactive-for-Realtek-HD-Audio-Drivers-for-Windows-10-and-11) to unlock the feature. If it doesn't work or you are using non-Realtek or non-Motherboard based optical, use the *APO DRIVER* way below. On Linux, install the *alsa-plugins-a52* plugin and reboot. 

 4. Use an [analog surround sound speaker system](/wiki/audio#what-kind-of-sound-system-should-i-get) connected directly to the PC, if your motherboard supports it or a [USB analog sound card](https://www.amazon.com/Cubilux-Surround-48KHz-384KHz-Headphones-PC-Supports/dp/B0CKPL5HXZ).  

*SPATIAL AUDIO SETUP*  
If you want to, and can, support **Dolby Atmos** from your games:
* Enable audio passthrough and eARC in your Display 
* Install the [Dolby Access](https://www.microsoft.com/en-us/store/p/dolby-access/9n0866fs04w8) app from the Microsoft store 
* Open the app and select Products -> Dolby Atmos for Home Theater -> Setup -> Continue.
* Open Windows Control Panel -> Sound -> \<your_sound_device\>
  - Properties -> Enhancements -> ALL unchecked
  - Properties -> Advanced -> Default Format: Dolby Atmos.., Exclusive Mode: all UN-checked
  - Properties -> Spatial sound -> Spatial sound format: Dolby Atmos..
  - Configure -> Select Dolby Atmos for Home Theater -> Next, and configure the speakers you have in the following screens.
* **NOTE: Setting the Exclusive Mode options as un-checked will impair your ability to bistream audio codecs from local media player apps and run all audio through Atmos spatial audio instead, creating fake spatial audio. It this is not desired, leave the Exclusive Mode options checked!** The behavior and effect of running both Atmos-based games and bitstreamed audio is currently undefined without changing the setting every time your content changes.
* NOTE: Your sound system may show 'Multi-In' during playback, while your sound device properties shows 'Dolby MAT'. This is normal.
* **NOTE: If Dolby Atmos using Dolby Access is causing a delay, you're likely using eARC passthrough on your TV. Workarounds are:**
  - Use Scenario #1/#3/#4 in the [Hardware Setup](/wiki/audio#hardware-setup) section above.
  - Use the [DTS Sound Unbound](https://dts.com/dts-sound-unbound/) app instead, for DTS:X, which has less of a delay
  - Don't use Dolby Atmos audio and instead use regular 5.1/7.1 sound from games combined with an upmixing solution on your sound system.
  - Use [this high-end eARC audio extractor](https://www.ebay.com/sch/i.html?_from=R40&_trksid=p2334524.m570.l1313&_nkw=sharc+v2+earc&_sacat=0&_odkw=sharc+v2&_osacat=0) between your display and one of your sound system's input ports to minimize the delay. 

*APO DRIVER SETUP*  
If you want to re-encode audio down to Dolby Digital for your games:  
- Make sure the sound device you are using is connected, active and the default. 
- If you're going through a display, make sure your display is set to passthrough/bitstream digital audio
- Download and extract the "APO Driver" install from [here](https://puresoftapps.blogspot.com/2018/04/realtek-apo-driver.html)
  - *If on Windows 11*, install the AC-3 codec from [here](https://www.majorgeeks.com/files/details/dolby_ac_3ac_4_installer.html). You may also have to  [Disable Driver Signature Enforcement](https://www.youtube.com/watch?v=IpKDOTmiug4) first if the instructions don't work.
  - Temporarily disable any anti-virus software you have installed. This software is safe to install, but will trigger AV and corrupt the install. 
  - Run the extracted x64 apo driver .exe
  - Enable the "Dolby DS1" feature
- Reboot
- Download and extract the "FX Configurator" install from [here](https://github.com/alanfox2000software/FXConfigurator/releases)
  - Extract to any folder you want
  - Run the extracted Launcher.exe app
    - Select your active HDMI/Optical interface Endpoint from the top drop-down box 
    - Click "Product Config Tool" 
    - Choose the "Dolby Digital Plus Home Theater (HDMI/SPDIF)" product, then "Apply Product Settings..". Close the app.  
- Open Windows Control Panel -> Sound -> \<your_sound_device\>
  - Configure -> Stereo
  - Properties -> Advanced tab, Default Format: Dolby Digital
    - If you get an Unsupported error or you only receive Dolby Digital 2.0 on your sound system, you may need to edit the EDID coming from your display to add the LPCM 5.1 and AC-3 Audio Formats (see [Way #2 here](/wiki/audio#why-does-my-operating-system-only-show-stereo2-channels-in-the-sound-control-panel-when-i-have-a-surround-sound-system)), then change your sound device above from Stereo to 5.1.
- Reboot
<!-- - OPTIONAL: Install the [Dolby Home Theater](https://drive.google.com/uc?export=download&id=1BPtzJwj-3YNgEV7Jsyl5sMHb-McTvCBS) app for additional audio mixing. -->
<!-- OPTIONAL: Windows is only sending stereo on 5.1 content: Read: https://www.reddit.com/r/Dolby/comments/1jfgij7/dolby_digital_ac3_eac3_audio_output_on_windows_10/ -->
- OPTIONAL: Install the [Dolby Digital Plus Home Theater](https://drive.google.com/uc?export=download&id=1_5jBYSLE-fHbxPzDVxROIvvuzeYcXhIt) app for additional audio mixing. 
- NOTE: Some audio delay/de-sync is common in the software-encoding used here. To minimize any that you notice, you can try one or more of the following:
  - Run the "FX Configurator" Launcher.exe app, remove the values in the Local FX APO.. boxes, Click Apply Effect and Processing Modes.. and reboot
  - Use DTS Connect instead, as it has slightly lower latency. Uninstall and re-install the APO driver, and instead of choosing Dolby DS1/Dolby Digital Plus/Dolby Digital during Install/FX Configurator Product Config Tool/Sound device default format, choose DTS Connect/DTS Connect/DTS Interactive instead. 
  - If you're sending the audio through a display, run Optical directly from your HTPC instead, using either a simple [USB->Optical adapter](https://www.amazon.com/Cubilux-TOSLINK-Converter-Compatible-Computer/dp/B0B2DBGKL3) or a soundcard that supports DDL in hardware as per the Alternativee sub-section above. 

<!-- Sub-Section -->

### What are the available options for processing or creating spatial audio metadata from content?

Creating "fake" spatial audio:  

- Decode content from any number of media players configured with DirectSound or WASAPI shared-mode output. Follow decode setup instructions above.
  - Combined with the Dolby Access app and Dolby Atmos for Home Theater (HDMI) or Dolby Atmos for Headphones (headphones) ($$) 
  - Combined with the [DTS Sound Unbound](https://consumer.dts.com/dts-sound-unbound/) app and DTS:X Home Theater or headphones supporting DTS Headphone:X ($$) 
  - Combined with the [HeSuVi](https://sourceforge.net/p/hesuvi/wiki/Help/) app 

Processing content containing spatial audio medatata:  

- Bitstream Dolby Digital+/TrueHD Atmos or DTS:X content from any number of media players to your sound system which can decode/render it. e.g. MPC-BE -> AVR. Follow bitstreaming setup instructions above. 
- Using an official app, that supports Atmos and Microsoft's spatial sound API 
  - Netflix app/Edge browser, Apple Music app or Tidal app with streamed Dolby Digital+ Atmos content, combined with the Dolby Access app and Dolby Atmos for Home Theater (HDMI) or Dolby Atmos for Headphones (headphones) ($$). Follow bitstreaming setup instructions above. 
  - Windows 11 Media Player / Movies & TV with local Dolby Digital+ Atmos content, combined with the Dolby Access app and Dolby Atmos for Home Theater (HDMI) or Dolby Atmos for Headphones (headphones) ($$) 
  - [Games supporting Dolby MAT Atmos](https://www.pcgamingwiki.com/wiki/List_of_games_that_support_Dolby_Atmos), combined with the Dolby Access app and Dolby Atmos for Home Theater (HDMI) or Dolby Atmos for Headphones (headphones) ($$). Follow gaming setup instructions above. 
  - [Games supporting DTS](https://consumer.dts.com/dts-sound-unbound/) combined with the [DTS Sound Unbound](https://consumer.dts.com/dts-sound-unbound/) app and DTS:X Home Theater or headphones supporting DTS Headphone:X ($$) 
  - NOTE: For Windows 11 and Dolby Access, install the [AC-3/Dolby Digital codec](https://www.majorgeeks.com/files/details/dolby_ac_3ac_4_installer.html) first.

<!-- Sub-Section -->

### How can I send 4k video to my TV and HD audio to my old AVR without cloning/extending my display?

1. <= 4K@60Hz: You can use a good HDMI 2.0 splitter to send 4k/60hz video to a display and HD audio (TrueHD/DTS:X/etc..) to an old AVR that only supports HDMI 1.3/1.4.  
The ViewHD or SIIG options from the "[HDMI 2.0 Splitters](/wiki/audio#accessories)" section below are the best bets. They won't work with all hardware combinations, and you may have to fiddle with the EDID dip switches quite a bit in the initial setup, but should work.  

2. 4K@120Hz: There are no perfect solutions for 4k/120Hz video without an expensive [HDMI 2.1 splitter](/wiki/audio#accessories).  
Either buy a modern sound system and pass-through it or use connect to your HT display and use eARC.
If your display supports eARC but your sound system doesn't, use an [eARC extractor](https://www.amazon.com/ViewHD-Adapter-Audio-Receiver-Application/dp/B08ZHCS5D9) between the display and sound system.  

3. Analog: Use 3.5mm jacks from your HTPC motherboard or a [USB sound card](/wiki/audio#accessories) to [powered speakers](/wiki/audio#what-kind-of-sound-system-should-i-get) or an AMP/AVR with analog inputs

4. Optical: Use a [PCIe sound card](/wiki/audio#accessories) with an optical out jack and Dolby Digital Live encoding. Use a [USB->optical adapter](/wiki/audio#accessories) and [encode to DD](/wiki/audio#my-sound-system-only-supports-decoding-dolby-digital-but-i-want-to-play-content-with-varying-formats-how-do-i-re-encode-it-all-to-dolby-digital) in software.

<!-- Sub-Section -->

### Can I get HD audio from a non-HDMI connector?

It depends.  

*DISPLAYPORT*  

If you have a spare DisplayPort port (either on a dGPU or on your motherboard with a CPU iGPU) you can use a simple, **PASSIVE** [DisplayPort to HDMI cable/adapter](/wiki/components#video-cablesadapters) to get HD audio (up to TrueHD Atmos/DTS:X) to an HDMI port on a sound system.  

If you're using an **ACTIVE** DisplayPort->HDMI adapter or cable, you **CAN'T** bitstream **HD** audio over almost all of them. The max you can do, depending on the quality of the adapter, is DD+ Atmos, DTS and PCM 7.1 audio. There is *tentative* HD support on a [Club 3D CAC-1088](https://www.club-3d.com/shop/cac-1088-1223#attr=162,163,164,165,2160,167,2637,166,3141,3144) adapter cable.  

*USB-C*  

If you have a USB-C port (that supports DP Alt Mode video out) you can use a [USB-C to HDMI cable/adapter](/wiki/components#video-cablesadapters) but will have the same audio limitations as the Displayport **ACTIVE** scenario above, as all USB-C cables/adapters are active.  

Keep in mind that any audio passed over HDMI/DisplayPort/USB-C requires a video signal to be active on the connection as well. You can't get audio without video, so you will either have to use an extended or cloned display for it to work, though the resolution required is minimal (720p).  

If you need to bitstream HD audio:  

- Use a PASSIVE cable/adapter. Using a passive adapter will limit video output to 4k@30hz (A HDMI 1.4-capable connection)  
- Use multiple video outputs; with Audio over a passive cable/adapter to your sound system and Video over an straight HDMI cable or active adapter to your display. If you need an additional, cheap video output, buy a used Nvidia GT 730  

See the [Video Cables/Adapters](/wiki/components#video-cablesadapters) section of the Hardware Components Guide for more recommendations.  

*ANALOG/OPTICAL*  

If you decode HD audio on your HTPC and use analog output jacks then technically you're getting HD audio, just not bitstreaming it.  
If you decode and re-encode HD audio to a non-HD codec for bandwidth reasons (such as TrueHD->PCM->DD) you can output it over Optical. See gaming audio question above for how to do this.  

<!-- Sub-Section -->

### What kind of sound system should I get?

If your stereo TV or PC speakers are not producing good enough audio for you here are some options for upgrades. Realize we're not sound experts and you'd do better on a more [expert-level sub-reddit](https://www.reddit.com/r/hometheater). The Audio section of the [HTBuyingGuides FAQ](https://www.reddit.com/r/HTBuyingGuides/comments/u7khtz/home_theater_101_the_new_frequently_asked/) is a good place to start before wading into asking questions.  
We do have some Sound Bars listed below but please note these are for very specific use cases. Dollar for dollar, a Receiver and Speaker separates will be better. In cases of limited space, we would rather see you use a PASSIVE Speaker Bar with a Receiver, and you'll also see those options below.  
If you have a limited budget, but want really nice speakers, consider starting with a 3.1 speaker/sub setup and adding on the surrounds later.  

<!--
*Active/Powered*: Simpler, but less flexible. Get good, analog, powered speakers such as [JBL 305P (82Wx2) (pair)](https://www.amazon.com/JBL-Professional-Next-Generation-Powered-306PMKII/dp/B077N2GQXC/ref=dp_fod_sccl_3/137-8306654-5347907?pd_rd_w=pi5Ah&content-id=amzn1.sym.06cf7ec8-2776-432f-a25d-c34b09167e8c&pf_rd_p=06cf7ec8-2776-432f-a25d-c34b09167e8c&pf_rd_r=7WZVG3YG2C32KNBPRZSJ&pd_rd_wg=ES31u&pd_rd_r=5510b861-fa61-4633-bf48-eeb110ae724b&pd_rd_i=B0787KRJ9H&th=1) & [3.5mm->6.3mm Cable](https://smile.amazon.com/Hosa-CMP-159-Stereo-Breakout-Cable/dp/B005HGM1D6) ($270). If you can't afford that, then [Edifier MR4](https://www.amazon.com/dp/B09DKV849B/ref=twister_B0DGXYPYML?_encoding=UTF8&th=1) (21Wx2)/[Micca PB42X](https://amazon.com/Micca-PB42X-Powered-Bookshelf-Speakers/dp/B00NXAEPDC) (15Wx2) & [3.5mm->RCA Cable](https://amazon.com/Hosa-CMR-206-Stereo-Breakout-Cable/dp/B000068O3B) ($100-130). For more inputs or for a 2.1 system, get [NEUMI BS5P-ARC](https://www.amazon.com/75-Watt-Powered-Bookshelf-Speakers-Bluetooth/dp/B08LV4SMH9/)s ($170) w/an 
-->
1. If just using analog/optical/usb/ARC connections and don't want/can't use a receiver:  
    - For 2.x:
      - *Active/Powered*: Get good, powered speakers, with optionally a DAC and/or Studio Subwoofer.  
        - Good: [NEUMI BS5P-ARC](https://www.amazon.com/75-Watt-Powered-Bookshelf-Speakers-Bluetooth/dp/B08LV4SMH9/) (37.5Wx2) + ARC/Optical/[3.5mm->RCA Cable](https://amazon.com/Hosa-CMR-206-Stereo-Breakout-Cable/dp/B000068O3B) ($170) (OPTIONAL: Sub: [Dayton SUB-800 (80W)](https://www.parts-express.com/Dayton-Audio-SUB-800-8-80-Watt-Powered-Subwoofer-300-627) ($135))
        - Better: [Fluance Ai41](https://www.amazon.com/Fluance-Bookshelf-Amplifier-Turntable-Bluetooth/dp/B094YXTSFD) (45Wx2) + Optical/[3.5mm->RCA Cable](https://amazon.com/Hosa-CMR-206-Stereo-Breakout-Cable/dp/B000068O3B) ($250) (OPTIONAL: Sub: [Fluance DB10 (120W)](https://www.amazon.com/Fluance-10-inch-Frequency-Powered-Subwoofer/dp/B01MS9NG39) ($200))
        - Best: [JBL 305P (pair)](https://www.amazon.com/JBL-Professional-Next-Generation-Powered-Monitor/dp/B088VSBV65) (82Wx2) + either (USB) Topping [D10b](https://www.amazon.com/Topping-D10-Balanced-ES9038Q2M-PCM384kHz/dp/B099W3335Q) / [E50II](https://www.amazon.com/dp/B0G5WF5WZV) w/[TRS Cablesx2](https://www.amazon.com/Monoprice-Premier-Inch-Male-Cable/dp/B003L11F68) or (ARC/Optical) [Fosi ZD3](https://www.amazon.com/Fosi-Audio-ZD3-Converter-ES9039Q2M/dp/B0DHXH9RLZ) w/[XLR cablesx2](https://www.amazon.com/Monoprice-104752-Premier-Male-Female/dp/B002PAOMSY) ($470). (OPTIONAL: Sub: JBL LSR310S (200W) + XLR cables (Sub->Speakers) ($300))
      - *Passive/Unpowered*: More flexible with DAC Amp and Speaker choices.
        - Good: [Fosi BT30D](https://www.amazon.com/dp/B07K7NJ4QN/) amp ($90) + [Dayton Audio B65 (75Wx2)](https://www.parts-express.com/Dayton-Audio-Classic-B65-Bookshelf-Speaker-Pair-Black-300-254?quantity=1) ($70). Add [this](https://www.amazon.com/OREI-Digital-Analog-Audio-Converter/dp/B008EPW7TA) for optical in.
        - Better: [Loxjie A30](https://www.amazon.com/LOXJIE-MA12070-Headphone-Amplifier-Bluetooth/dp/B08J7Z8TN6) amp ($170) + [Polk XT15 (30-150Wx2)](https://www.amazon.com/Polk-Monitor-Bookshelf-Surround-Speakers/dp/B09BMXVQFT?th=1) ($150)
        - Best: [WiiM Ultra](https://www.amazon.com/WiiM-Streamer-Touchscreen-Compatible-Headphone/dp/B0D41YCLW8?th=1) dac streamer ($300) + [Fosi BT30D Pro](https://www.amazon.com/Fosi-Audio-BT30D-Pro-Integrated/dp/B09YNBHR73) amp ($100) + [ELAC Debut 2.0 B6.2 (120Wx2)](https://www.amazon.com/ELAC-Debut-Bookshelf-Speakers-Black/dp/B07B4Q5587) ($300) - can decode DD over HDMI ARC
        - For a 2.1 system, add on a basic [Dayton SUB-800 (80W)](https://www.parts-express.com/Dayton-Audio-SUB-800-8-80-Watt-Powered-Subwoofer-300-627) ($135) or [Klipsch R-100SW (150W)](https://us.amazon.com/Klipsch-R-100SW-10-Subwoofer/dp/B07FKH9ZDC) ($180) subwoofer.
    - For 5.1:
      - You could get a full setup like a [Logitech Z906](https://www.logitech.com/en-us/products/speakers/z906-surround-sound-system.980-000467.html) or used Z5500/Z680 system that supports both analog and optical, with DD/DTS decoding; or a analog-only Z5300 system
      - You really should try and go with an AV receiver-centric system instead, especially when a TV is involved; even a $150 used one (Yamaha V383) and some speaker separates would be better, giving you upgrade paths from Analog/Optical 5.1 to HDMI 2.0 + eARC and get you PCM 5.1, Dolby TrueHD and DTS-HD. Build up from a decent 2.0 over time (Polk XT20/XT30) as budget allows or build a super budget 3.1 with used Polk T15/T30/PSW108
<!--Yamaha V665, Harmon Kardon 125 - analog 5.1, optical 5.1 DD/DTS. HK 160/1600, Onkyo 605/606/705 - analog/optical/hdmi 5.1. Aiyima A09 - analog 5.1, optical stereo -->

2. If you have limited space and a small budget:  
   $700+ : $300 Sony STR-DH590/RX-V385/S570BT receiver, $250 [Dayton Audio BS41 3.0](https://www.parts-express.com/Dayton-Audio-BS41-41-LCR-Speaker-Bar-Black-300-686?quantity=1) / $300 [Polk XT15x2](https://www.amazon.com/Polk-Monitor-Bookshelf-Surround-Speakers/dp/B09BMXVQFT?th=) + [XT30](https://www.amazon.com/Polk-Monitor-Compact-Channel-Speaker/dp/B09BMXPT3B/), $130 Dayton Audio [MKSX4](https://www.parts-express.com/Dayton-Audio-MKSX4-Four-4-Driver-Low-Profile-Passive-Subwoofer-300-495)/SUB-800 Sub  
*- HDMI 2.0/2.1, 4K HDR, 3.1 channels effective (5.1 expandable), TrueHD/DTS-HD MA lossless sound, ARC (DH590)/eARC (V385/S570BT)*  
$400 : Hisense AX5140Q soundbar - [Our custom rtings search](https://www.rtings.com/soundbar/tools/table/170868)  
*- HDMI 2.0, 4K HDR10+, 5.1.4 channels, Dolby TrueHD Atmos/DTS:X lossless sound, eARC*  

3. If you have limited space and a higher budget:  
$1100 : $550 Denon [S760H](https://www.denon.com/en-us/product/av-receivers/avr-s760h) receiver (Low Profile: Marantz [NR1xxx](https://www.marantz.com/en-us/category/av-receivers)), $350 BIC Formula FH56 5.0 Speaker Bar (ALT: Used Mythos SSA-42), $185 Dayton Audio SUB-1000L Sub  
*- HDMI 2.1, 5.1.2/7.2 channels, Dolby Atmos/DTS:X lossless sound, eARC*  
$800 : Polk Magnifi MAX AX SR soundbar  
*- 3 HDMI 2.0 input, 1 HDMI 2.1 output (4k@60Hz), 7.1.2, 4K HDR10/Vision, Dolby TrueHD Atmos/DTS:X lossless sound, eARC*  

4. If you have unlimited space and a $600/$1000/$2000 budget:  
$600: $300 Yamaha [RX-V385](https://www.google.com/search?q=rx+v385+receiver) receiver, $300 speakers/sub - Dayton Audio ([B40x4](https://www.parts-express.com/Dayton-Audio-Classic-B40-Bookshelf-Speaker-Pair-Black-300-250?quantity=2) FL/FR/SL/SR + [C40x1](https://www.parts-express.com/Dayton-Audio-Classic-C40-Center-Channel-Speaker-Pair-Black-300-252?quantity=1) C) + Dayton Audio SUB-800/Used Polk PSW108 SUB  <!-- [Dayton Audio B652 5.1 bundle](https://www.parts-express.com/B652-5.1-Home-Theater-Surround-Sound-Speaker-System-with-10-300-689?quantity=1) -->  
*- HDMI 2.0, 5.1 channels, TrueHD/DTS-HD MA lossless sound, eARC*  
$1000: $550 Denon [S760H](https://www.denon.com/en-us/product/av-receivers/avr-s760h) receiver, $500 speakers/sub - Neumi (BS5x4 FL/FR/SL/SR + CS5x1 C) + Dayton Sub-1000 SUB. *(ALT: Spend a little more: Polk XT15/XT20x4 FL/FR/SL/SR + XT30x1 C + Polk PSW10/RSL Speedwoofer 10E SUB)* <!-- [Dayton Audio MK442T 5.1 bundle](https://www.parts-express.com/Dayton-Audio-MK442T-5.1-Home-Theater-Bundle-10-Powered-Subwoofer-300-705) -->  
$2000: $550 Denon [S760H](https://www.denon.com/en-us/product/av-receivers/avr-s760h) receiver, $1450 5.1 speakers/sub - [Kef Q150](https://international.kef.com/products/q150-bookshelf-speaker?variant=18646999302217) (2-pair) (FL/FR/SL/SR) $600 + [Kef Q150](https://international.kef.com/products/q150-bookshelf-speaker?variant=18646999302217) (C) $250 + [HSU VTF-2 MK5](https://hsuresearch.com/products/vtf-2-mk5-subwoofer) (S) $650  
*- HDMI 2.1, 5.1.2/7.2 channels, Dolby Atmos/DTS:X lossless sound, eARC*  

5. If you have unlimited space and an unlimited budget:  
$8000: $1800 Denon [AVR-X3800H](https://www.denon.com/en-us/product/av-receivers/avr-x3800h) receiver, $6200 Kef 7.1.2 speakers/subs - Kef Q11 (FL/FR) + Kef Q6 (C) + Kef Q3 (SL/SR) + Kef Q150 (RL/RR) + Kef Q8 (H) + RSL Speedwoofer 12S x2 (S)  
*- HDMI 2.1, 11.4 channels (9.4 powered), Dolby Atmos/DTS:X lossless sound, eARC*  

HTBuyingGuides' [Speaker recommendations](https://www.reddit.com/r/HTBuyingGuides/search/?q=speakers&restrict_sr=1&sr_nsfw=)
 / 
[AV Receiver recommendations](https://www.reddit.com/r/HTBuyingGuides/search/?q=receivers&restrict_sr=1&sr_nsfw=)
 / 
[Subwoofer recommendations](https://www.reddit.com/r/HTBuyingGuides/search/?q=subwoofers&restrict_sr=1&sr_nsfw=)

<!-- Sub-Section -->

### Where do I find sample audio files to test?

These files must be downloaded for the media player(s) you are testing against. Do NOT play them in your browser.  

[Dolby Digital 5.1](https://drive.google.com/uc?export=download&id=1X8XuVXOY0yteXki48fSEYU-8eOGxQVWC) / [5.1 Channel Call-out](https://drive.google.com/uc?export=download&id=1ZmTVv3-6WDHGZt2Pg6LxktPpemZzVdLG)  

[Dolby Digital Plus 5.1 Channel Call-out](https://drive.google.com/uc?export=download&id=16UDWF-B0iLVnA05C4C-gNYLcMhUdTdp_) / [7.1 Channel Call-out](https://drive.google.com/uc?export=download&id=1ya5KZcTN64uGfK5hCbxJNBoFReXyLY0D)  

[Dolby TrueHD 5.1](https://drive.google.com/uc?export=download&id=1NxAzXbQLpasCYFbquKFzSP4Jk4t82ops) / [Dolby TrueHD 7.1](https://drive.google.com/uc?export=download&id=1YPtCOaiIQwWkJFoyF6DAoJeqMKrIutlX) / [Dolby TrueHD 7.1 Channel Call-out](https://drive.google.com/uc?export=download&id=1RwJxv5ifkE8VnKpQGxbzKmWoUJwxzHE_)  

Dolby Atmos (TrueHD/Lossless): [7.1.x trailer](https://drive.google.com/file/d/1sXTQ6X2kiUMsOytzMNiFwKICHWnYL5b2/view?usp=drive_link)  / [5.1.2 test tones](https://drive.google.com/uc?export=download&id=1xChUW5pjmDJeUEpZQDzJCmPCIY3e0-zj) / [7.1.2 test tones](https://drive.google.com/uc?export=download&id=1hXu8JrXOyoqhJGQsfLaX0R8-MhWqt9k-) / [Demo Disc (multi stream)](https://drive.google.com/drive/folders/1LNKWOtjRMER85GCXPJAm5cLfPpf2aKq-)  

Dolby Atmos (DD+/Lossy): [5.1.2 trailer](https://cdn.heimkino-atmos.de/wp-content/uploads/2021/06/dolby-atmos_amaze.mp4) / [5.1.2 test tones](https://www.heimkino-atmos.de/wp-content/uploads/2021/06/dolby-test-tones_5_1_2.mp4) / [5.1.4 test tones](https://www.heimkino-atmos.de/wp-content/uploads/2021/06/dolby-test-tones_5_1_4.mp4) / [7.1.2 test tones](https://www.heimkino-atmos.de/wp-content/uploads/2021/06/dolby-test-tones_7_1_2.mp4) / [7.1.4 test tones](https://www.heimkino-atmos.de/wp-content/uploads/2021/06/dolby-test-tones_7_1_4.mp4) / [Demo Disc (multi stream)](https://drive.google.com/drive/folders/1LNKWOtjRMER85GCXPJAm5cLfPpf2aKq-)  

[DTS 5.1 Channel Call-out (44.1)](https://drive.google.com/uc?export=download&id=1MGToTa_UfMTIHzdrISzJknifOuGvIVex
) / [5.1 Channel Call-out (48)](https://drive.google.com/uc?export=download&id=1P4I0KHQ49tVYUKAZ8KSy4S7jIPorlXC0)  

[DTS-HD HRA 5.1](https://drive.google.com/uc?export=download&id=1tiP9cpPxQntwuga6brlDoWPTthB-Abzb) / [DTS-HD HRA 7.1 Channel Call-out](https://drive.google.com/uc?export=download&id=1UDSRMHkoVx3m4mS7ntYli2RdyJ_cUC3w)  

[DTS-HD MA 5.1](https://www.demolandia.net/downloads.html?id=30191483) / [DTS-HD MA 5.1 Channel Call-out](https://drive.google.com/uc?export=download&id=1WMteezMh77_xk77ZfE3-8GTJBlGolv47) / [DTS-HD MA 7.1](https://www.demolandia.net/downloads.html?id=4397041) / [DTS-HD MA 7.1 Channel Call-out](https://drive.google.com/uc?export=download&id=1LK1C_CoNgufMcIPCCSH5PGusdxBFUIuy)  

[DTS:X 7.1.4 Channel Call-out](https://drive.google.com/uc?export=download&id=15cynNiLCt5yvr3E1uavYSEoOU2UDWmO4)  

[LPCM 5.1](https://drive.google.com/uc?export=download&id=1APNKSXD74wjPCnXUn5miwXZPOGEA_Mpz) / [LPCM 7.1](https://drive.google.com/uc?export=download&id=1Kft-NcU5WEOJQpU4hRH0jbNm_FeIvklT) - 24-bit 48Khz, [LPCM 5.1 Callout + BLITS + EBU Ident](https://drive.google.com/uc?export=download&id=1N1Q9DZsVTutOMkMHpuoG69KwJXFCpO6o) - 16-bit 44.1Khz  

[HE-AAC 5.1](https://drive.google.com/uc?export=download&id=1jjPxLQpCj6Oa9pgbdkIEW7L_L3ypFVTx) / [HE-AAC 7.1](https://drive.google.com/uc?export=download&id=1O5hxGRjvKbZ0aLHepPkSjLTDR7BcLBWx) / [AAC-LC 5.1](https://drive.google.com/uc?export=download&id=1GYu5afIS_vh_sbAI8LQBqc13YzXd5Foy)  

[FLAC 4.0/5.0/5.1/7.1](https://drive.google.com/uc?export=download&id=1xh805x_7tw9Zo9Bcq1U5j4Lz88k5eEUD)  

Audio Sync Tests: [1080p/H264/60fps/AAC](https://drive.google.com/uc?export=download&id=18yl9Kk-ciweGBhkbUTr8aypc_PEXcr5n), [1080p/HEVC/23.98fps/PCM](https://drive.google.com/uc?export=download&id=1SSxzFXO7OfN4CVxrPTr_Er9CCD1uixFc), [1080p/HEVC/24fps/PCM](https://drive.google.com/uc?export=download&id=1rijuG0QrRsnRnLfrXqI741BtbOrD0Hu7), [1080p/HEVC/29.97fps/PCM](https://drive.google.com/uc?export=download&id=1M3DjDtwtpTckWze1crDcBa57hlLlUKtO)  

LFE/SBR Tests: [SpeakerEject's LFE (50Hz)](https://speakereject.com/surround-sound-test/#lfe-bass-management-test) / [Fraunhofer's LFE (63Hz) + SBR (6/8/10/12 kHz)](https://www2.iis.fraunhofer.de/AAC/multichannel.html) (web)

<!-- Section -->

## Accessories

NOTE: Splitters and Extractors are very similar, but Extractors are usually geared towards non-display/audio-only outputs, whereas Splitters are geared towards multiple displays with some audio output. Choose less on the type, but more on the desired feature set, pricing, and availabiity in your region.  

**HDMI Splitters**  

*Used to clone HDMI video output from GPU to TV, or send HD audio to HDMI-based sound systems where DRM/HDCP not a concern. "HDMI" below means non-(e)ARC HDMI, unless specified*  

HDMI 2.1 (4K@120Hz)  

[EZcoo w/eARC](https://www.amazon.com/OREI-Extractor-Extract-Monitors-BK-929/dp/B0D951KMTM) - $100 - For splitting audio out to ARC/eARC-only sound system. 

[Monoprice Blackbird](https://www.monoprice.com/product?p_id=44436) - $125 -  Should not be used for audio extraction to HDMI. More well-known brand, EDID Options, Adds Optical+3.5mm

[EZCoo 1x2](https://www.amazon.com/OREI-Splitter-Duplicate-Extractor-Supports/dp/B0BHL8LF1W), [EZCoo 1x4](https://www.amazon.com/OREI-Splitter-Duplicate-Extractor-Supports/dp/B0C5G92Z6Q) - $50-60 - Should not be used for audio extraction to HDMI. EDID options, Adds Optical+3.5mm

[gofango 1x2](https://www.amazon.com/gofanco-60Hz-1x2-HDMI-Splitter/dp/B0CWS96G4V) - $60 -  Should not be used for audio extraction to HDMI. EDID options  

[Feintech 1x2](https://www.amazon.de/FeinTech-VAX01202-Extractor-Splitter-Delivers/dp/B08TX473Z8?ref_=ast_sto_dp&th=1) (Europe) - Ok for use as audio extractor to HDMI. EDID options.

HDMI 2.0 (4K@60Hz)  

**ViewHD [VHD-UHAE2](https://www.amazon.com/ViewHD-Extractor-Splitter-Support-Toslink/dp/B0755TB82Q)** - $50 - **Start with one of these for basic splitting to Sound System with normal HDMI In. Decent EDID Options**. ALT: [UHD1X2SA](https://www.amazon.com/ViewHD-Splitter-Extractor-Optical-Receiver/dp/B07VQF75FW)  

[EZCoo w/eARC](https://www.amazon.com/OREI-Extractor-Extract-Passthrough-HDA-929/dp/B0CDNYH3WN) - $80 - For splitting audio out to ARC/eARC-only sound system. ALT: [EZCoo](https://www.amazon.com/SplitterARC-Soundbar-Switch-Bi-Direction-Extractor/dp/B0FGX8R55W) - Adds Switch, IR, and 2nd display option

[gofanco Prophecy](https://www.amazon.com/gofanco-Prophecy-Intelligent-60Hz-Splitter/dp/B079HN327D) - $70 - 4xHDMI display outs, downscaling, EDID options. ALT: [SIIG](https://www.amazon.com/SIIG-HDMI-60Hz-Splitter-Management/dp/B07BX8JWV8)  

[Wolfpack 1x2](https://www.hdtvsupply.com/1x2-hdmi-splitter-hdcp-2-2.html) - $75 - Unknown, but reported compatible with media devices (Shield, etc..)

[Egreat H10](https://www.geekbuying.com/item/Egreat-H10-4K-HDMI-Video-Audio-Splitter-389101.html) - $105-140 - Plug n Play. Hard to find. Pricey depending on vendor.  

[HDFury AVRKey 18Gbps](https://www.monoprice.com/product?p_id=30457) ([ebay](https://www.ebay.com/sch/i.html?_from=R40&_trksid=p2334524.m570.l1313&_nkw=fury+avr+key&_sacat=0&_odkw=avr+key&_osacat=0)) - $160 - Top of the line, but expensive and discontinued.   

**HDMI Audio Extractors**  

*Used to extract audio from HDMI between HTPC and TV and send it to Optical or Analog, HDMI input or eARC Outputs. Passes Dolby/DTS to optical or HD/LCPM 7.1 to HDMI/analog. Does NOT decode audio codecs*  

HDMI 2.1 (4k@120Hz)  

**[OREI](https://www.amazon.com/OREI-Extractor-Converter-Support-48Gbps/dp/B0D4C5YWDH) - $75 - HDMI - Extracts HD audio from HTPC to Sound System with normal HDMI In**

[Cable Matters w/eARC](https://www.amazon.com/Cable-Matters-Extractor-Amplifier-Soundbars/dp/B0GBZJ34CX) - $95 - eARC HDMI+HDMI+Optical+3.5mm - Extracts HD Audio from HTPC and/or TV to eARC Soundbar or non-eARC AVR. ALT: [J-tech](https://www.amazon.com/J-Tech-Digital-Extractor-Converter-JTECH-8KAE/dp/B0FGKVF9ZS) 

[Navceker](https://www.navceker.com/products/hdmi-2-1-audio-extractor) - HDMI+Optical+Coax+3.5mm Stereo - Extracts HD audio from HTPC to non-eARC AVR  

[OREI](https://www.amazon.com/2x1-HDMI-Switcher-Audio-Out/dp/B00MNGIP2Y) - Optical+3.5mm Stereo - Switch that doubles as an extractor; cheaper than a splitter  

<!-- [OREI w/eARC](https://www.amazon.com/OREI-Extractor-Extract-Monitors-BK-929/dp/B0D951KMTM) - HDMI - Extracts HD Audio to eARC Soundbar -->

HDMI 2.0 (4k@60Hz)  

**ViewHD [VHD-UHAE2](https://www.amazon.com/ViewHD-Extractor-Splitter-Support-Toslink/dp/B0755TB82Q) - $50 - HDMI - Extracts HD audio to Sound System with normal HDMI In. EDID Options**  

[Evolve II](https://www.essenceelectrostatic.com/product/evolve-ii-4k-hdmi-v2-0b-multi-channel-hi-res-audio-dac-for-4k-sources-and-tvsdac-for-4k-sources-and-tvs/) - $350 - RCA 7.1+Optical - Extracts and decodes HD codecs to PCM and and outputs analog surround.  

[OREI w/eARC](https://www.amazon.com/OREI-Extractor-Extract-Passthrough-HDA-929/dp/B0CDNYH3WN/) - $80 - eARC HDMI+HDMI - Extracts HD audio to AVR or eARC soundbar via HDMI. ALT: [OREI](https://www.amazon.com/OREI-Audio-Extractor-Converter-Support/dp/B0C7LK48ZX) - Add Optical+3.5mm

[Monoprice](https://www.monoprice.com/product?p_id=24278) / [J-Tech](https://www.amazon.com/J-Tech-Digital-Extractor-Passthrough-JTD18G-H5CH/dp/B074HHSJVN) / [OREI](https://www.amazon.com/OREI-HDA-912-Audio-Converter-Extractor/dp/B07BHYXVTY) - Optical+3.5mm Stereo  

HDMI 1.4 (1080p/4k@30)  

[J-Tech](https://www.amazon.com/J-Tech-Digital-Extractor-Converter-JTDAT5CH/dp/B00BIQER0E) / [Parts Express](https://www.parts-express.com/HDMI-Audio-Extractor-with-Toslink-and-L-R-Audio-180-995?quantity=1) - Optical + RCA Stereo  

[Amazon Basics](https://www.amazon.com/AmazonBasics-Audio-Stereo-Extractor-Converter/dp/B07KRWYN4R) - Optical + 3.5mm Stereo  

[AllAboutAdapters](https://www.amazon.com/AllAboutAdapters-Analog-Surround-Decoder-Version/dp/B07J2VZ8DL) - Optical + RCA Surround  

**HDMI to Optical/Analog Decoders**  

*Extract audio from HDMI, decode Dolby/DTS/LPCM and send it to Analog Outputs.*  

[J-Tech](https://www.amazon.com/J-Tech-Digital-Extractor-Compatible-JTECH-EXD2/dp/B08R6HCGVV?th=1) (Dolby Digital/DTS Decoder) (RCA 2.0+Optical) - HDMI 2.0  

[Xolorspace DU50](https://www.amazon.com/XOLORspace-COAXIAL-Optical-decoder-Control/dp/B085WRGRGY) (Dolby Digital/DTS Decoder) (RCA Surround) - HDMI 1.4  

[Muxlab 500439](https://www.bhphotovideo.com/c/product/1403012-REG/muxlab_500439_hdmi_audio_extractor_with.html) (Dolby TrueHD/DTS-HD MA Decoder) (RCA 2.0) - HDMI 2.0  

**eARC/ARC -> HDMI/Optical/Analog Extractors**  

[ViewHD u9](https://www.amazon.com/ViewHD-Adapter-Audio-Receiver-Application/dp/B08ZHCS5D9) ($35) - Extracts audio from display's HDMI eARC port to regular, non-ARC HDMI input of Sound Systems - "Input" not required  

Orei - [Optical](https://www.amazon.com/Optical-Coaxial-Audio-Extractor-OREI/dp/B00F4ORUDM) / [Analog](https://www.amazon.com/dp/B00F4ORTZ6) - Extracts audio from display's HDMI ARC/eARC port to Optical/Analog input

Southsky - ARC (Stereo) to [Optical/Analog](https://www.amazon.com/dp/B087N4K7KK) - Supports volume control from TV to analog.  

**Optical to Analog converters (DACs)**  

*Extract audio from Optical, decode Dolby/DTS/LPCM and send it to Analog Outputs.*  

[OREI](https://www.amazon.com/Orei-DA34-Digital-5-1-Channel-Headphone/dp/B008EPW7O0) / [Muxlab](https://www.ebay.com/sch/i.html?_nkw=muxlab+%22500088%22&_sacat=0&_from=R40&_sop=15) (Dolby/DTS Decoder) (3.5mm/RCA 2.0)  

[Southsky DAC](https://www.amazon.com/SOUTHSKY-Digital-Decoder-Converter-Optical/dp/B08KD9NVXY) (Dolby/DTS Decoder) (RCA Surround)  

[Xolorspace DU/DJ/DK series](https://xolorspace.com/collections/5-1-audio-decoder) (DU53:3.5mm out, DU52/55:RCA out, DJ51/DK58: RCA+3.5)  

**HDMI Switches/Matrixes**  

[Monoprice Matrixes](https://www.monoprice.com/category/adapters,-switches,-&-splitters/audio-video-distribution/audio-video-matrix?&menuDisStr=audio%20video%20matrix&sort=sellingPrice%20asc&TotalProducts=13)  

[Monoprice Switches](https://www.monoprice.com/category/adapters,-switches,-&-splitters/audio-video-distribution?menuDisStr=audio%20video%20distribution&categoryPath3_uFilter=Audio%20Video%20Switches&sort=sellingPrice%20asc&TotalProducts=26)

**USB to Optical/Analog**  

*Used to send audio from HTPC to Optical/Analog* 

**[Cubilux USB->TOSLINK Optical](https://www.amazon.com/Cubilux-TOSLINK-Converter-Compatible-Computer/dp/B0B2DBGKL3) - $20 - DD/DTS Passthrough. Windows/Linux/Nvidia Shield** 

[Cubilux USB->Analog](https://www.amazon.com/Cubilux-Surround-48KHz-384KHz-Headphones-PC-Supports/dp/B0CKPL5HXZ) - $30 - Analog 2.0/5.1/7.1 

[Startech USB Audio Card - 3.5mm Optical+Mic+Head](https://www.amazon.com/dp/B00F7120TQ) - $30 - DD/DTS Passthrough 

[Startech USB Audio Card - TOSLINK Optical+5.1 Analogs+Head](https://www.amazon.com/dp/B002LM0U2S) - $35 - DD/DTS Passthrough 

[Creative Sound Blaster X3/X4 - TOSLINK Optical+7.1 Analogs+Line in](https://www.amazon.com/External-Holographic-Discrete-Surround-Optical-Out/dp/B0953LL5R6?th=1) - $140 - DD/DTS Passthrough, Dolby Digital Live Encoding for 5.1 Gaming over Optical

[Douk Audio U2 USB - TOSLINK Optical+Coax](https://www.amazon.com/Douk-Audio-Converter-Interface-PCM192Khz/dp/B085XPRSGM) (Nvidia Shield compatible) - $55 

<!-- [Turtle Beach Audio Advantage Micro II USB Sound Card](https://www.ebay.com/sch/i.html?_from=R40&_nkw=turtle+beach+audio+advantage+micro&_sacat=0&_odkw=turtle+beach+audio+advantage&_osacat=0) (Nvidia Shield compatible) - $25 -->

**PCIe to Optical/Analog**  

Creative Sound Blaster [Z SE/SB1500](https://www.ebay.com/sch/44980/i.html?_nkw=%28Z+SE%2CSB1500%29&_from=R40&LH_BIN=1&_sop=15)/X3/X4/AE-5+ - $50-150 - TOSLINK Optical+Analog, DD/DTS Passthrough, Dolby Digital Live Encoding for 5.1 Gaming over Optical  

Creative Audigy RX - TOSLINK Optical+Analog, DD/DTS Passthrough 

**HDCP Stripper / HDMI Downscaler**  

[Ezcoo EZ-EX11HAS-PRO](https://www.amazon.com/HDMI-Audio-Extractor-60Hz-l-b-y/dp/B07TZRXKYG) - HDMI 2.0, HDCP Strip, 4k->1080p scaler, Optical+3.5mm Stereo extractor, Audio EDIDs

**Audio Cables**  

Optical: Custom lengths/high quality: [Blue Jeans](https://www.bluejeanscable.com/store/digital-audio/index.htm). Standard lengths: Bluerigger, KabelDirekt, Monoprice 102765

Analog: Custom lengths/high quality: [Blue Jeans](https://www.bluejeanscable.com). Standard lengths: World’s Best Cables, Mediabridge, Monoprice

<!-- Footer -->
&nbsp;

---

