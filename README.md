# Omarchy Studio

Set up low-latency pro audio on Omarchy for live guitar, software monitoring
and recording. Use the same interface for your DAW and browser without
starting a separate JACK server.

**Start here:** Select **Pro Audio**, route the correct channels, then try
**48 kHz / 128 frames**. If that stays clean under load, try 64. If clicks
happen only when playback starts after a pause, [test idle suspension](#6-fix-dropouts-after-silence)
before changing scheduling priorities.
If errors persist even at 1024 frames, see [REAPER and USB troubleshooting](#8-troubleshoot-errors-at-large-buffers).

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
| 1024 | 21.33 ms | Large mixes or a baseline for diagnosing dropouts |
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
| SSL input errors rise during playback | [Check which node drives the graph](#test-playback-as-the-pipewire-graph-driver), even if no tracks are armed. |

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

## 8. Troubleshoot errors at large buffers

Loop the same demanding passage for 10 minutes per test. Keep the armed
tracks, monitoring, rate and buffer identical. Record the **change** in
`pw-top`'s `ERR` column separately for the driver, REAPER and output.
Note audible glitches too. A low sampled `B/Q` can hide brief spikes.

### Check plugin workers

Close REAPER, then launch it once with these settings:

```bash
OMP_NUM_THREADS=1 OMP_WAIT_POLICY=PASSIVE /usr/lib/REAPER/reaper
```

This asks OpenMP plugins to use one worker per team and let waiting
threads sleep. REAPER still schedules its own FX workers. Compare with
a normal launch using the same project:

```bash
ps -C reaper -L -o comm= | sort | uniq -c
```

On the reference machine, threads named `reaper/mediaafx` dropped from
218 to 32. Errors still occurred. If the test helps, use this `Exec` line
in a separate **REAPER Studio** desktop entry:

```ini
Exec=/usr/bin/env OMP_NUM_THREADS=1 OMP_WAIT_POLICY=PASSIVE /usr/lib/REAPER/reaper %F
```

### Compare ALSA timing

On the SSL 2 Mk II, we tested `api.alsa.headroom = 256` inside the
`update-props` block in [section 6](#6-fix-dropouts-after-silence).
At 48 kHz that adds 5.33 ms of margin. It can increase monitoring latency.
After restarting WirePlumber, check what the device actually negotiated:

```bash
pw-dump | jq -r '
  .[] | select(.type == "PipeWire:Interface:Node") | .info.props
  | select(.["node.name"] | contains("SSL_2_Mk_II"))
  | [.["node.name"], .["api.alsa.disable-tsched"], .["api.alsa.period-size"],
     .["api.alsa.period-num"], .["api.alsa.headroom"]] | @tsv'
```

The graph stayed at 1024 frames, but the hardware settings changed:

| Scheduling | ALSA period size | Periods | Headroom |
| --- | ---: | ---: | ---: |
| Interrupt (`disable-tsched = true`) | 1024 | 3 | 256 |
| Timer (`disable-tsched = false`) | 512 | 64 | 768 |

Both SSL error counters climbed rapidly in timer mode. Removing the timer
override restored interrupt scheduling on this setup. Check your own
device before choosing a mode.

### Test playback as the PipeWire graph driver

The SSL input can schedule the whole graph even when REAPER is only
playing audio. In `pw-top`, the driver heads the group and followers
appear below it with `+`. An increasing `ERR` count on the input alone
does not identify a recording fault.

On the SSL 2 Mk II in Pro Audio mode, capture had `priority.driver = 2600`
and playback had `1600`. To test playback as the driver, raise only the
output to `2700`. This changes which node schedules the graph. Both
directions still share the interface clock and use interrupt scheduling.

Check the output name with `wpctl status -n`. For this exact node, save
`~/.config/wireplumber/wireplumber.conf.d/ssl2-playback-driver.conf`:

```ini
# Prefer playback over capture (2600) for the SSL 2 Mk II graph clock.
monitor.alsa.rules = [
  {
    matches = [
      { node.name = "alsa_output.usb-Solid_State_Logic_SSL_2_Mk_II-00.pro-output-0" }
    ]
    actions = {
      update-props = {
        priority.driver = 2700
      }
    }
  }
]
```

Stop recording first. Restarting WirePlumber briefly interrupts routing.
Resume playback and check the graph:

```bash
systemctl --user restart wireplumber
pw-top
```

Look for the SSL output heading the group with REAPER and the SSL input
as followers. Record fresh counters after the restart. At 48 kHz and
1024 frames with 256 frames of headroom, both SSL counters stayed at 0
and REAPER stayed at 26 for the first four minutes. That short check
does not establish a fix. Repeat the same passage with each driver and
compare new errors across **all three rows** before lowering the buffer.

### Check where USB interrupts run

Use the ALSA card number from `/proc/asound/cards` to find the PCI
controller. `card1` is an example. Run the interrupt check twice during
playback and compare which CPU columns increase.

```bash
cat /proc/asound/cards
readlink -f /sys/class/sound/card1/device
grep -E 'CPU0|xhci_hcd|nvidia' /proc/interrupts
lscpu -e=CPU,CORE,SOCKET
```

On this Ryzen 9 5950X, the SSL controller and NVIDIA GPU both delivered
interrupts to CPU 0. Moving the controller to CPU 10 separated them.
This affects **every device on that controller**. Choose a quiet physical
core after checking its SMT sibling. Do not copy the CPU or IRQ number
from another machine.

For a temporary test, set `irq` and `cpu` to your verified numbers in
the same shell. Save the original CPU list before changing it:

```bash
affinity="/proc/irq/${irq:?Set irq first}/smp_affinity_list"
original=$(cat "$affinity") && printf '%s\n' "${cpu:?Set cpu first}" | sudo tee "$affinity"
cat "/proc/irq/$irq/effective_affinity_list"
```

Check `/proc/interrupts` again under load. In three seconds we measured
3,000 controller interrupts on CPU 10 and 338 GPU interrupts on CPU 0.
Over roughly 16 minutes after the move, the SSL input counted 3 new
errors, REAPER 1 and the output 0. The earlier five-minute sample showed
12, 11 and 0 respectively. Workloads were not controlled, so repeat the
comparison before making it permanent.

IRQ numbers can change at boot. The reference machine uses a local
`ssl2-irq-affinity.service` at boot and after suspend. It checks the PCI
controller identity and selects the single active `xhci_hcd` handler
among its `msi_irqs` entries. The service is specific to that machine.

### Next tests for a busy project

On a 16-core, 32-thread CPU, compare REAPER's automatic settings with
16 audio processing threads, then try 8 live FX CPUs separately. Check
anticipative FX processing with 200 ms render-ahead on playback tracks.
These are experiments, not measured improvements. Restore each setting
if it raises real-time load or causes glitches. For live monitoring, use
a physical loopback test to measure round-trip latency at the lowest
stable buffer.

## Undo changes

Undo only the steps you applied:

- **Plugin workers:** Close REAPER and start it from the original launcher.
- **Graph driver:** Rename `ssl2-playback-driver.conf` to
  `ssl2-playback-driver.conf.disabled`, run `systemctl --user restart wireplumber`
  and verify the original driver in `pw-top` during playback.
- **Headroom:** Remove the `api.alsa.headroom` override and restart WirePlumber.
- **Temporary IRQ affinity:** In the same shell and boot, restore the saved
  list with `printf '%s\n' "${original:?}" | sudo tee "${affinity:?}"`.
  Rebooting also resets a temporary assignment. If you installed the local
  service, run `sudo systemctl disable ssl2-irq-affinity.service` before rebooting.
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
