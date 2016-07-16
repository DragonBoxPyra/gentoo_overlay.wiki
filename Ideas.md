# Ideas for the Gentoo Setup

The Images will not be a blank slate, they will have some things already configured.

- X11/Graphics
  - Custom video output, optimized for the chipset.
  - glshim?
    - The GPU doesn't have OpenGL.
  - `infinality`?
    - Makes font rendering look a lot better.
  - DE/WM?
    - Since some of the things, like prepackaged games and software for the pyra, are based on the Pyra OS, which compatibility we should aim for, some DE/WM would seem like a good idea.

- Hardware support
  - USB OTG
    - Make sure *all* the USB OTG modules are available. They are really really useful.
  - Telephony
    - There are a couple options to support it:
      - Use whatever Pyra OS uses.
      - Asterisk + SIP Client
        - Could also use FreeSWITCH.
        - Has the cool side effect of being a full PBX: voice mail, routing magic, external clients, VoIP interaction, etc..
      - DIY!
        - Probably a lot of work.

- Optimizations!!!
  - Pre-setup `make.conf`.
    - Right CFLAGS, proper USE flags for the hardware/software, etc..
    - Make sure it looks clean and well commented!
  - Prelink?
    - Would speed up loading of apps, because of less storage reads and such.
  - ZRAM?
    - Could limit the swapping to disc, which would cause excess writes/reads and decrease the lifetime of the used storage.
      - Even if there will be no physical swap, it still has benefits.
    - Since ZRAM provides block devices, mounting it to portage's tmp seems like a good idea, too.
    - Need to decide between better compression and faster one. Probably faster one.
  - Optimized ARM assembly memcpy and friends?
    - Faster memory = faster everything!
    - Need to confirm if it actually helps or not.
    - May whip up a patch for glibc instead of throwing it in `/etc/ld.preload`.
  - Apply Pyra patches to pf-kernel?
    - Would give us a small speed boost too.
    - `UKSM` would also decrease memory usage.

- General
  - Set up 99% of the things via global settings
    - For the remaining 1%, maybe a set up wizard? Very not gentoo-y, however it may help people who are less intimate with the software setup.
  - OpenRC, no systemd crap.
  - Sound?
    - vifino would like to have Pulse on top of JACK on top of ALSA.
      - Would result in higher flexibility, though a couple MB more of ram and higher CPU usage.
    - luke-jr would like to not have Pulse at all.
    - Pro Pulse
      - Compatibility with Pyra OS and software, which doesn't support ALSA (or JACK).
    - Con
      - Pulse is Pulse.
      - Given hardware mixing, lost of CPU cycles.
  - Maybe apply mptcp patches to kernel and such?
    - Multi Path TCP would allow aggregation of links such as mobile data and wifi to get sustained connections or higher speed given that the server the connection is to also has mptcp.
    - Doesn't break things! \o/