# FAQ: Sunshine virtual display on GNOME Wayland

Short answers to the questions that come up when you use Moonlight as a second monitor on Linux. Error messages and logs are
in [troubleshooting](troubleshooting.md), the mechanism in [how it works](how-it-works.md).

## Can I use Moonlight as a second monitor on GNOME?

Yes. Install this tool on the host, pair Moonlight, then open the **Extend** entry. GNOME gets a virtual monitor to the right of
your physical ones, at the resolution and refresh rate the Moonlight client asked for. Any Moonlight client works: Linux,
macOS, Windows, Android or iOS.

To let the pointer leave the streamed screen, turn off "Optimize mouse for remote desktop instead of games" in Moonlight. To
keep the top bar and new windows on your physical monitor, set `extend_primary = "physical"` in the config.

## Do I need an HDMI dummy plug?

No. The tool gives an unused port of your GPU a monitor description (EDID), and the kernel then treats the port as a plugged
monitor. You need one free DisplayPort or HDMI output on an AMD GPU, or a free HDMI output on an Intel GPU.

## Does it work with an NVIDIA card?

Not on the outputs of the NVIDIA card: its proprietary driver bypasses the kernel layer used here. A machine that also has an AMD
or Intel GPU works, and the virtual monitor goes on that one.

## Why does Sunshine capture the wrong monitor?

Usually because Sunshine still believes the previous stream is running, after a client that vanished without quitting, and skips
the command that switches to the virtual monitor. The watcher service fixes this between streams. To do it at once, restart
Sunshine's user service. To avoid it, enable "Quit app on host PC after ending stream" in Moonlight.
[More](troubleshooting.md#the-stream-shows-a-physical-monitor-instead-of-the-virtual-one).

## The screen of the host is black. How do I get my desktop back?

Run `gnome-virtual-display base`: your physical monitors come back and the virtual one is switched off. If that is not enough,
the next steps are in [troubleshooting](troubleshooting.md#black-screen-on-the-host).

## Will my monitors go back to normal after the stream?

Yes. Position, rotation, scale and primary monitor are restored when the stream ends, even if the client disappears. After a
dropped stream the virtual layout stays for 90 seconds so you can reconnect (`grace` in the config). Quit the app in Moonlight to
get your layout back immediately.

## Why are there black bars around the picture?

The stream does not have the resolution of the screen that shows it. On a client with several screens, Moonlight keeps one
resolution for all of them: start it with [`client/moonlight-lan`](../client/moonlight-lan) on Linux, or change the
resolution in Moonlight. If the bars appear after a reconnection, see
[troubleshooting](troubleshooting.md#after-a-reconnection-the-stream-keeps-the-previous-resolution-black-bars).

## Can I stream at 4K and 120 Hz?

Not through this virtual monitor. Its description tops out at a 655 MHz pixel clock: 3840x2160 stops near 74 Hz, and above that
the tool keeps your resolution at 60 Hz. 2560x1440 goes up to 159 Hz and 2400x1600 runs at 120 Hz.

## Can I use it with no monitor plugged in?

Yes, with the **Virtual only** and **Remote** entries. **Extend** is hidden until a physical monitor is plugged in, because there
is nothing to extend.

## The stream stutters on Wi-Fi. What can I do?

If the host itself is on Wi-Fi, install with `--stream-qos`: it limits downloads during a stream. If the client reaches the host
through a VPN, start Moonlight with `client/moonlight-lan` so that it takes the local network. Measured with downloads running: 42 ms of
network latency through the VPN, 5 to 9 ms with both. Details in [network](network.md).
