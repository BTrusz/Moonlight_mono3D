# Moonlight_mono3D
Moonlight Mono 3D: (real-time conversion) for the LumePad2, a glasses-free 3D tablet from Leia, Inc.

# TL;DR
This build converts anything Sunshine can stream into 3D on a LumePad2 in real time. Hold three fingertips on the screen for half a second to toggle 3D mode. A disparity-gain slider is hidden along the right edge. This real-time 3D conversion build is intended for content viewing, not gaming. Use the previous Moonlight3D release for SBS games; it has a faster display path and lower CPU demand on the tablet.


Finally! You can now view anything in 3D on your LumePad2 without the browse-copy-and-wait routine. Local or NAS-hosted content, DVDs, Blu-rays, streaming services, and other sources can be viewed in 3D - converted in real time by your LumePad2. Some applications may need GPU acceleration disabled so Sunshine can stream them from your PC.

# How to use
3D conversion mode is toggled by a three-finger touch. Hold the touch for at least half a second before releasing. This is the same 3D-mode toggle used by the previously released SBS 3D Moonlight build. I did not have much luck with the three-finger toggle until recently. I usually triggered 3D mode by tapping with two fingers twice, waiting a moment between taps.

The disparity-gain slider is hidden along the right edge. Use it to adjust your comfort with the 3D depth effect. If you see left/right eye crosstalk or jittering imagery while sitting still (the face tracker is always adjusting convergence) then turn the gain down. For me, 25–33% usually works best. The default is 50%, matching other Leia LumePad app defaults. The source lens type or the video player's frame zoom (used to remove letterboxing) can also affect viewing comfort. If the 3D effect is not comfortable or enjoyable (if it feels like "just a distraction") do not use this program.


# Recommended settings

# Moonlight client:
- Maximum resolution: 1080p  (sometimes 720p can reduce eye strain)
- Frame rate: 30 fps
- Bitrate: 10 Mbps

# Sunshine server:
- Minimum frame rate: 20 fps
- Maximum bitrate: 25,000 kbit/s
- FEC: 0 (disable this if you are on a reliable LAN)


# Troubleshooting
If you experience audio glitches, clicking, or static on the tablet then reset your Wi-Fi router/access point, or reduce the source volume on the Sunshine server. Resetting the Wi-Fi access point always fixed my audio issues.


# Known issues, likely will not be fixed:
- App randomly crashes when starting.
- The disparity-gain slider is always available in both modes.
- The image quality may look soft. I tested this thoroughly and believe it is a side effect of Leia's internal pipeline.

# *Note*
If you are still waiting for LeiaTube to fix itself, try this build. Alternatively, use YTDLnis to fetch the video (restricting the resolution options hiding deep in the configuration UI) and then use LeiaPlayer to watch it afterward.

(Source coming soon.)
