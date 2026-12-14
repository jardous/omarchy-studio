# Omarchy Studio

Set up low-latency pro audio on Omarchy for live guitar, software monitoring
and recording. Use the same interface for your DAW and browser without
starting a separate JACK server.

**Start here:** Select **Pro Audio**, route the correct channels, then try
**48 kHz / 128 frames**. If that stays clean under load, try 64. If clicks
happen only when playback starts after a pause, [test idle suspension](#6-fix-dropouts-after-silence)
before changing scheduling priorities.

Use [PipeWire Clock on the Omarchy marketplace](https://omarchyplugins.com/plugin.html?id=jiri.pipewire)
to change settings from the bar. [Source and installation instructions](https://github.com/jardous/omarchy-pipewire).

## 1. Check the audio stack

These steps use PipeWire, WirePlumber 0.5 and PipeWire's JACK compatibility
layer. Run the commands as your desktop user. Start with the interface
connected directly to a USB port.

```bash
systemctl --user is-active pipewire pipewire-pulse wireplumber
wpctl status -n
pacman -Q pipewire-audio pipewire-alsa pipewire-pulse pipewire-jack wireplumber
```

Look for three `active` lines and your interface under both sinks and sources.
On a stock Omarchy install, add any missing components and tools:

```bash
omarchy pkg add pipewire-audio pipewire-alsa pipewire-pulse pipewire-jack wireplumber libpulse qpwgraph jq
```

`libpulse` provides `pactl`. `qpwgraph` shows the connections between apps
and hardware. If you already run standalone JACK or PulseAudio, review any
package conflicts before replacing that setup. After changing audio backends,
log out and back in, then repeat the checks.

## 2. Install PipeWire Clock

```bash
omarchy plugin add https://github.com/jardous/omarchy-pipewire --enable
```

Click the **frames / kHz** readout. Version 1.1.0 adds interface profiles,
peak DSP load, resettable XRUN alerts and a system performance toggle.
The [v1.1.0 source](https://github.com/jardous/omarchy-pipewire/tree/10b0db38de3323fc0c3ce646d8e403e8cf17a24f)
documents the controls. The install command follows the repository's current branch.

<img src="pipewire-clock.png" width="376" alt="PipeWire Clock 1.2 panel showing Temporary mode and Pro Audio on the SSL 2 Mk II">

In version 1.2, **Persistent** saves the selected clock overrides and future
edits for every PipeWire start. For example, save 128 frames at 48 kHz,
switch to **Temporary**, then try 64 frames. **Next start** should still
show 128 / 48 kHz. The top-level **Auto** button clears the saved pair and
both live overrides. The individual Auto buttons release one field at a time.

If a Git-managed installation is outdated, run `omarchy plugin update jiri.pipewire`.
If the files have updated but the old panel is still visible, run
`omarchy restart shell`. This reloads the desktop shell without restarting PipeWire.

## 3. Select Pro Audio and route the channels

Turn down monitoring before switching profiles. The switch can briefly stop
audio and rename ports. Note your current **Active Profile** for rollback.

```bash
pactl list cards
```

Find the interface's **Name** and check whether `pro-audio` is available.
In PipeWire Clock, select **Pro Audio** under the device name. The widget
shows devices that offer both HiFi and Pro Audio. For other cards, use
`pactl` with the exact card name. Example for the SSL 2 Mk II:

```bash
pactl set-card-profile alsa_card.usb-Solid_State_Logic_SSL_2_Mk_II-00 pro-audio
wpctl status -n
```

In REAPER, select **JACK** as the audio system. Open `qpwgraph` with the
DAW or TONE3000 running. Connect the physical guitar input to the app input,
then route the app's stereo outputs to the interface's monitor outputs.
Verify channel numbers at low volume. Pro Audio can expose extra channels,
including loopback. Avoid routing a monitor return back into its own input.
If you hear doubled guitar, choose either hardware direct monitoring or
software monitoring through the amp model.

If browser playback goes to HDMI, find the interface's **sink** ID under
`wpctl status` and use `wpctl set-default ID`, replacing `ID` with that
number. Repeat for the **source** if needed. IDs change after restarts.

## 4. Set the sample rate and buffer

Match the project sample rate. For a new session, try 48 kHz. Set the
sample rate and buffer in the widget, or run:

```bash
pw-metadata -n settings 0 clock.force-rate 48000
pw-metadata -n settings 0 clock.force-quantum 128
pw-top
```

These overrides affect the entire PipeWire session. In `pw-top`, read
`QUANT` and `RATE` on the running driver row, not a follower marked `+`.
For example, Brave can request 1024 while the graph runs at 512.

| Frames | One period at 48 kHz | When to try it |
| ---: | ---: | --- |
| 512 | 10.67 ms | Mixing or troubleshooting |
| 256 | 5.33 ms | Heavier projects |
| 128 | 2.67 ms | First recording test |
| 64 | 1.33 ms | Live guitar or software monitoring |
| 32 | 0.67 ms | Only after 64 is stable |

One period is `1000 × frames / sample rate` milliseconds. Actual round-trip
latency also includes input and output buffering, converters and plugin delay.

## 5. Verify real-time scheduling and power

Check the running audio threads before tuning anything:

```bash
ps -u "$USER" -L -o pid,tid,cls,rtprio,ni,comm | awk 'NR == 1 || /data-loop|pipewire|jack/'
systemctl --user show pipewire -p LimitRTPRIOSoft -p LimitMEMLOCK
id -nG
ulimit -r
ulimit -l
omarchy powerprofiles list --active-state
```

`FF` means FIFO and `RR` means round-robin real-time scheduling. A normal
`TS` main thread is fine when the audio data loop is real-time. If the
loops already have real-time scheduling, leave their priorities alone.
`ulimit` describes the current shell, not the running PipeWire service.

If your audio apps cannot obtain real-time scheduling and you need direct
real-time privileges, Arch provides a group and limits:

```bash
omarchy pkg add realtime-privileges
sudo usermod -aG realtime "$USER"
```

Reboot so the desktop session and user services inherit the new limits.
Check again. The Arch package used here grants the group an RT ceiling of
98 and unlimited locked memory. The ceiling is not a target priority.

For a demanding session, try **Audio performance** in PipeWire Clock if
supported. It switches the whole system to Performance; turning it off
selects Balanced. Note your original profile first. To save Performance
as Omarchy's AC preference instead, use `omarchy powerprofiles set ac performance`.

## 6. Fix dropouts after silence

If audio stays clean while playing but clicks after a pause, test whether
WirePlumber is suspending the interface. Close other audio apps, run
`pw-top`, play a video, then pause for at least 10 seconds. Compare a
quick resume with resuming after the device enters `S` (suspended).
Watch the change in `ERR`, not just the total.

If the errors coincide with waking the interface, try a device-specific
rule. Keeping the interface open uses more idle power and can prevent
exclusive ALSA access. Find the **node names**, which differ from the
card name used by `pactl`:

```bash
pw-dump | jq -r '.[] | select(.type == "PipeWire:Interface:Node") | .info.props["node.name"] | select(startswith("alsa_"))'
mkdir -p ~/.config/wireplumber/wireplumber.conf.d
```

For the SSL 2 Mk II, save the following as
`~/.config/wireplumber/wireplumber.conf.d/ssl2-no-suspend.conf`.
For another interface, replace both patterns with its own node names.
Use a unique prefix so the rule does not affect a webcam or HDMI.

```ini
monitor.alsa.rules = [
  {
    matches = [
      { node.name = "~alsa_input.usb-Solid_State_Logic_SSL_2_Mk_II.*" }
      { node.name = "~alsa_output.usb-Solid_State_Logic_SSL_2_Mk_II.*" }
    ]
    actions = {
      update-props = {
        session.suspend-timeout-seconds = 0
      }
    }
  }
]
```

Stop recording before restarting WirePlumber. This briefly interrupts
routing. Play something once, stop it, wait 10 seconds and run the check:

```bash
systemctl --user restart wireplumber
```

```bash
pw-dump | jq -r '
  .[] | select(.type == "PipeWire:Interface:Node")
  | select(.info.props["node.name"] | startswith("alsa_"))
  | [.info.props["node.name"], .info.state, .info.props["session.suspend-timeout-seconds"]]
  | @tsv'
```

Both SSL nodes should report `0` and remain `idle` or `running` after
playback. Other interfaces should retain their own policies. Repeat the
pause/resume test several times. Restarting WirePlumber can recreate nodes
and clear their counters, so a fresh zero alone does not prove a fix.

## 7. Test a real session

Reset the widget counter after changing profiles or buffers. Play through
your usual effects for 10 minutes, then try several browser starts after
silence. Change one setting at a time. If the counter stays flat and playback
sounds clean, try the next smaller buffer.

| Observation | Next check |
| --- | --- |
| High `B/Q` or Peak DSP near 100% | Bypass expensive effects one at a time or increase the buffer. |
| Low `B/Q`, but `ERR` rises on wake | Compare short and long pauses using section 6. |
| Low `B/Q`, but errors rise during steady playback | Check `W/Q`, USB connections and logs. Try a direct USB port and compare power profiles. |
| Most errors appear on the SSL input | Check whether it drives the graph. Driver errors alone do not identify a faulty microphone or USB device. |

Peak DSP is the busiest running node's processing time as a percentage of
one period. It is not total CPU load. `ERR` includes XRUNs and other errors;
several nodes can count the same interruption. The widget's Reset starts
a new local count without clearing PipeWire's own counters.

```bash
journalctl --user -b -u pipewire -u pipewire-pulse -u wireplumber -n 60
lsusb -t
```

**Reference setup:** Omarchy 4.6.1, Ryzen 9 5950X, SSL 2 Mk II, PipeWire
1.6.12 and WirePlumber 0.5.19. The PipeWire data loop already ran at FIFO 88.
Pro Audio improved playback. With the no-suspend rule, both SSL nodes stayed
idle with timeout `0` and showed zero errors in a short 512-frame, 48 kHz
check. That check does not establish stability at 64 frames.

## Undo changes

Undo only the steps you applied:

- **Clock:** In version 1.2, choose the top-level Auto to remove the saved
  `~/.config/pipewire/pipewire.conf.d/90-jiri-pipewire.conf` before removing
  the widget. The commands below release only the current session's overrides.
- **Interface:** Restore the original profile and reconnect your ports.
  The original SSL profile here was `HiFi`.
- **Idle policy:** Rename `ssl2-no-suspend.conf` to `ssl2-no-suspend.conf.disabled`
  and run `systemctl --user restart wireplumber`.
- **Power:** Restore the previous profile with `powerprofilesctl set balanced`
  or substitute its original name. If you saved an AC preference, restore it
  with `omarchy powerprofiles set ac balanced` using the previous value.
- **Real-time group:** Only if you added membership for this guide, run
  `sudo gpasswd -d "$USER" realtime` and reboot.
- **Widget:** Run `omarchy plugin remove jiri.pipewire` after releasing the overrides.

```bash
pw-metadata -n settings 0 clock.force-quantum 0
pw-metadata -n settings 0 clock.force-rate 0
```

## Further reading

- [PipeWire runtime settings](https://docs.pipewire.org/page_man_pipewire_1.html)
- [WirePlumber ALSA configuration](https://pipewire.pages.freedesktop.org/wireplumber/daemon/configuration/alsa.html)
- [ArchWiki: Professional audio](https://wiki.archlinux.org/title/Professional_audio)
