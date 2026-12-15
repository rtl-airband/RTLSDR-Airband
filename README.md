# RTLSDR-Airband

![fork version](https://img.shields.io/github/v/tag/jschmall/RTLSDR-Airband?label=this%20fork)
![upstream version](https://img.shields.io/github/v/tag/rtl-airband/RTLSDR-Airband?label=upstream)

## Fork-Specific Features

This is a personal fork of [`rtl-airband/RTLSDR-Airband`](https://github.com/rtl-airband/RTLSDR-Airband)
that tracks upstream `main` and carries a small delta on top of it. This fork tags its own
releases independently of upstream's — `v7.1.0` is this fork's delta on top of upstream `v7.0.0`,
which removed MiriSDR support. Upstream and this fork both have `v5.3.0`, `v6.3.0` and `v6.3.1` tags,
which name different code; check the `Features:` line below to tell them apart. `v5.5.0` added cross-instance mixer
input (below), and `v5.3.0` introduced live reconfiguration and `send_tx_tags` support.

- **`post_write_script` and `min_rx_seconds` file-output options** — run a script after
  each completed recording and skip saving very short transmissions. Cherry-picked from
  [`yegors/RTLSDR-Airband`](https://github.com/yegors/RTLSDR-Airband). Both require
  `split_on_transmission = true`.
- **Native rdio-scanner call uploads** — send completed transmissions straight to a
  [rdio-scanner](https://github.com/chuot/rdio-scanner) server for playback, no external
  script or CSV lookup required.
- **Live reconfiguration via a local control socket** — push most config changes to an
  already-running instance without dropping the audio feed for a full restart. See
  [Live Reconfiguration](#live-reconfiguration), below.
- **Cross-instance mixer input** — let a mixer in one instance absorb a live audio input
  streamed from a channel in a *different* instance's process, same host only. See
  [Cross-Instance Mixer Input](#cross-instance-mixer-input), below.
- **`send_tx_tags` Icecast output option** — push the channel's (or, for a mixer, whichever
  source channel is currently talking) configured `label` as the Icecast "song" tag when a
  transmission starts, and clear it when squelch closes — an on-air indicator for plain
  (non-scanning) channels and mixers. Set `tx_tag_idle_text` (e.g. `"Scanning"`) to show that
  between transmissions instead of a blank title. Complements the existing `send_scan_freq_tags`,
  which only applies in scan mode. Updates for both are sent from a background thread, so a slow
  Icecast server never holds up the audio, and work with Icecast 2.5, where libshout's own
  metadata request is always refused (TLS outputs still use libshout).
- **Configurable `udp_stream` output** — choose the bit depth (32/16/8-bit PCM) and
  sample rate sent over UDP, to match what a downstream consumer like trunk-recorder
  expects.
- **Structured JSON logging** — optional `-j` flag for single-line JSON logs, easier to
  parse and aggregate than the default plain-text format.
- **HTTP metrics endpoint** — serve the existing Prometheus stats file over plain HTTP
  so it can be scraped directly, instead of relying on a textfile collector.
- **Device health reporting** — each SDR's headroom before ADC clipping, a clipped-sample
  count, and how far each channel's received carrier sits from its configured frequency
  (to dial in `correction`), available live from the control socket's `status` command
  and in the stats file. See [Device Health Status](#device-health-status), below.
- **Automatic PPM correction (`auto_ppm`)** — for RTL-SDR devices, keeps `correction`
  tuned to the dongle's actual crystal error as it drifts, using the same per-channel carrier
  offsets, with hard limits on how far it can go. See [Automatic PPM Correction](#automatic-ppm-correction),
  below.
- **RTL-SDR USB transfers sized to the sample rate** — each USB transfer now holds half an
  audio batch (62.5 ms) instead of a fixed 320000 bytes, which at 1.024 Msps was 156 ms and
  made the demod emit two batches back to back, a main cause of `output_overrun_count`. Total
  USB buffering is unchanged. `buffer_size` (bytes, a multiple of 512) on an `rtlsdr` device
  overrides it; `buffer_size = 320000; buffers = 10;` restores the old behavior.
- **Selectable FM demodulator (`fm_demod`)** — use the exact arctangent instead of the default
  approximation, which adds harmonics to low-frequency tones. See
  [FM Demodulator](#fm-demodulator), below.
- **Nearest FFT bin per channel** — stock builds use the FFT bin at or just below each channel, up to
  a full bin off (about 2 dB, and more bleed from one neighboring channel), and far more at large
  `fft_size` values. Readings can rise up to 2 dB, so recheck any manual `squelch_threshold`.
- **SIGHUP config reload** — SIGHUP now triggers a clean restart to pick up config
  changes, instead of just exiting.
- **Assorted stability fixes** — buffer overflow, thread-safety, and error-handling
  fixes not yet merged upstream.

### Live Reconfiguration

Most day-to-day config edits — retuning a device, adjusting gain, adding or removing a
channel, editing one, wiring a channel into a mixer — can be applied to a running instance
without a restart. See [`FORK-DELTA.md`](FORK-DELTA.md) (items 27–41) for full
engineering detail if you need it.

**How it works, in short:** each instance opens a small local control socket
(`control_socket_path` in its config). Edit the instance's config file as normal, then
tell it to reload — it re-reads the file, applies everything it safely can to the running
process, and reports back exactly what changed and what (if anything) still needs a
restart. Nothing changes about how you edit configs; this just removes the restart step
for most day-to-day edits.

#### What can be changed live, no restart needed

- **Center frequency** — for a device tuned to a fixed frequency with multiple channels
  on it (not a scanning device, see below).
- **Gain**
- **Tuner bandwidth**
- **Frequency correction (PPM)**
- **Sample rate**
- **Turning a channel or mixer on or off**
- **Adding a channel to a device** — as long as you set aside room for it ahead of time
  (see "reserving room for later," below). Without that, adding a channel still needs a
  restart.
- **Removing a channel**
- **Editing an existing channel** — frequency, mode, filters, squelch, its outputs,
  anything about it. Under the hood this is really a remove-and-re-add, so there's a brief
  audio gap on that one channel while it happens, but everything else keeps running.
- **Connecting a channel's output into a mixer** — again, only if the mixer has room
  reserved for it.

#### What still needs a restart

- **Adding or removing an entire radio (device) or mixer.** The fleet's shape — how many
  radios, how many mixers — is fixed at startup.
- **Changing what kind of radio hardware a device uses** (its driver).
- **Switching a device between "multiple fixed channels" and "scan a list of
  frequencies" mode.**
- **Anything on a scanning-mode device.** Scanning devices don't support live changes at
  all — any change to one always needs a restart.
- **A mixer's own output settings** (where its mixed audio goes) — set once at startup,
  not editable live. Only which channels feed *into* the mixer can change live.
- **A device's USB buffer count, or which physical dongle it's bound to** (serial number
  or index).
- **Anything outside per-device/per-channel/per-mixer settings** — the control socket
  path itself, logging format, metrics settings, and similar global options are read once
  at startup only.

#### Reserving room for later

Adding a channel to a device, or connecting a new channel into a mixer, both need room
that was set aside in advance — the running process won't grow its own internal capacity
on the fly. Add `reserve_channels` (on a device) or `reserve_inputs` (on a mixer) to your
config now, even before you know exactly what you'll add later — one restart to pick
that up. After that, using that reserved room — adding the channel, connecting it to the
mixer — needs no restart at all. Running out of reserved room, or trying this on a
scanning-mode device, is reported back as "still needs a restart," not a silent failure.

#### If something can't be applied live

The reload response tells you exactly what it changed and what it couldn't. A rejected
change is never left in a broken or half-applied state — the instance keeps running
normally throughout, and you can either fix the config and try again, or fall back to
SIGHUP (a clean, brief restart) to pick up anything that genuinely requires one.

### Device Health Status

Send `{"cmd":"status"}` to an instance's control socket (see above) to get a snapshot of
every device it runs: its tuning (center frequency, sample rate, gain, correction, tuner
bandwidth), its health counters, and per-channel noise and signal levels. Two numbers are
new in this fork:

- **`peak_dbfs`** — the strongest sample the radio's ADC produced in the last second,
  relative to full scale. 0 dBFS means it's clipping, and `clipped_samples` will be
  climbing: lower the gain. The distance below 0 is your headroom.
- **`freq_offset_hz`** (per channel frequency) — how far the received carrier sits from
  the configured frequency, measured while the channel's squelch is open. If every channel
  on a radio is off by about the same number of parts per million, that radio's
  `correction` is off by that much.

`signal_dbfs` and `noise_dbfs` (and the stats file's `channel_dbfs_*`) use a noise-calibrated
scale, so they aren't comparable with `peak_dbfs`:

- A steady carrier reads about 18 dB above its true level at `fft_size = 512`, and 3 dB more for each
  doubling. Anything that would exceed 0 reads 0.
- `squelch_threshold` uses the same scale, so a value tuned at one `fft_size` needs moving 3 dB per
  doubling to open at the same carrier.

Two things to know about squelch on channels like these:

- **Automatic squelch can mute a continuous carrier.** The noise floor estimate rises slowly while a
  signal is present, so a transmitter that never stops (NOAA weather, a control channel) eventually
  raises it enough to close the squelch. How long that takes depends on level, and rounding can
  stall it indefinitely. Set an explicit `squelch_threshold` instead.
- **`squelch_snr_threshold = 0` doesn't fix the level.** It sets the squelch level to the noise floor
  itself, which still moves as above.

The stats file also carries `device_peak_dbfs`, `device_clipped_sample_count` and
`channel_freq_offset_hz` for graphing over time.

### Automatic PPM Correction

Cheap RTL-SDR dongles drift with temperature, so a `correction` measured once goes stale.
With `auto_ppm` on, the instance keeps measuring how far each channel's received carrier
sits from its configured frequency (the same `freq_offset_hz` as above), turns that into a
ppm error for the dongle, and adjusts `correction` live.

```
devices: ({
  type = "rtlsdr";
  correction = 2;          # starting point; auto_ppm adjusts from here
  auto_ppm = true;
  # auto_ppm_interval = 30;  # seconds between evaluations (5 or more)
  # auto_ppm_max_ppm = 100;  # never set a correction beyond +/- this (1-100)
  # auto_ppm_max_step = 5;   # largest change in one adjustment
  # auto_ppm_min_voters = 1; # channels that must agree before any change
  # auto_ppm_deadband_hz = 100;  # ignore errors smaller than this many Hz (0-1000)
  ...
});
```

- **Every channel votes**, and the median wins. A channel whose estimate is more than
  1.5 ppm from the median, such as an offset-carrier ATC site, is ignored. If the channels
  don't agree, or a channel hasn't had enough transmissions since the last change, nothing
  changes.
- **Hard limits.** No correction outside `auto_ppm_max_ppm` is ever set, and that limit can't
  be configured above 100 ppm. Estimates that would put the dongle more than 100 ppm off are
  treated as bad measurements. A single adjustment moves at most `auto_ppm_max_step` ppm.
- **Small errors are left alone.** auto_ppm ignores an error under 1 ppm or under
  `auto_ppm_deadband_hz` at the channels' frequency, whichever is larger. The correction is a
  whole number of ppm, so chasing less than 1 ppm only flips it between neighbours. The Hz term
  only matters below 100 MHz: at 42 MHz the default 100 Hz is 2.4 ppm. There, ordinary
  transmitter tolerance is several ppm, and chasing it only makes the correction hunt.
  Once an error has been inside that band, it has to grow 25% past it (1.25 ppm at the floor)
  before auto_ppm acts again, so a dongle sitting halfway between two whole-ppm values doesn't
  flip between them.
- **It waits for confirmation.** An error has to show up with the same sign in two
  evaluations in a row, the second from newer transmissions, before anything changes. So each
  step takes at least two `auto_ppm_interval`s. With `auto_ppm_min_voters` above 1, that many
  channels must also agree (after outliers are dropped). Set it to 2 on a device whose
  channels carry many different mobiles, so no single transmitter can move the correction.
  It must be 1 in scan mode, where only the current frequency votes.
- **A lone channel far off is doubted once settled.** After two or more channels have agreed
  the error is small, one channel voting on its own that wants a change of more than 5 ppm is
  ignored until another channel agrees. That's usually a transmitter off its assigned
  frequency. Before that point a single channel is trusted, so one good reference can still
  correct a dongle that starts well off.
- **It turns itself off if things get worse.** If the error grows after two adjustments in a row
  in the same direction, auto_ppm puts the configured `correction` back, stops, and logs an error. `status` then
  shows the reason. A `reload_diff` (or restart) re-arms it.
- **Nothing is saved.** Each start begins from the config's `correction`. Every adjustment
  is logged, e.g. `Device #0: auto_ppm correction 2 -> 4 ppm (...)`, and shown in `status`.
  Copy the value into the config once it settles.
- **Live changes.** `reload_diff` can turn auto_ppm on or off for a device that started with an
  `auto_ppm` key (true or false). Changing its other settings needs a restart. While it's on,
  `reload_diff` leaves an unchanged `correction` alone instead of resetting the learned
  value. A changed `correction` is applied and becomes the new starting point.
  `set_correction` still works, but refuses values outside `auto_ppm_max_ppm`.
- **RTL-SDR only** for now. The config is rejected on other drivers.
- **What it can measure:** AM and analog FM voice channels measure accurately (about 0.1 ppm
  on a NOAA weather carrier). Digital channels with no carrier, such as P25 control channels,
  can read about 1 ppm high and pull the result. Offsets are only measured while squelch is
  open, and a transmitter that never stops (NOAA, a control channel) needs an explicit
  `squelch_threshold`, since automatic squelch treats a constant carrier as noise. Accuracy is
  also bounded by the transmitters themselves: land-mobile base stations are allowed a few
  ppm of error, which is why the median of several channels is used.

`status` reports an `auto_ppm` object per device (`residual_ppm`, `contributing`,
`rejected`, `adjustments`, `clamped`, `disabled_reason`, ...). The stats file adds
`device_ppm_correction`, `device_auto_ppm_residual_ppm` and
`device_auto_ppm_adjustment_count`.

### FM Demodulator

The default NFM demodulator is a fast approximation of the arctangent. It adds a third harmonic
about 35 dB below a CTCSS tone: 136.5 Hz puts one at 409.5 Hz, close enough to a 410.8 Hz paging
tone to trip a tone decoder on a quiet carrier. `fm_demod` selects another one:

```
fm_demod = "atan2";   # at the top level of the config, not inside a device or channel
```

| Value | Demodulator | Third harmonic of a 136.5 Hz tone, 350 Hz deviation |
|---|---|---|
| `"fast_atan2"` (default) | Fast approximation | -34.8 dB |
| `"atan2"` | Exact arctangent | -83.4 dB |
| `"quadri"` | Quadri correlator, same as `-Q` | -62.6 dB |

The last column was measured through the real binary on a generated signal. On recorded off-air
audio with a 100 Hz CTCSS tone, the third harmonic was -35.8 dB with `fast_atan2` and -65.7 dB with
`atan2`, which is close to the noise there. `quadri` depends on signal strength: on that weaker signal its audio was
about 15 dB quieter than the default, with a second harmonic at -18.6 dB. Prefer `atan2`.

- **`atan2` changes the audio level.** The approximation is too loud at small deviations, so
  quiet audio comes out lower with `atan2`, by up to 3.9 dB, while loud peaks stay about the same.
  An `ampfactor` change can't restore the old balance exactly. Check anything downstream
  that depends on level, such as VOX or a tone decoder.

  | Peak deviation of a sine tone | Level change with `atan2` (calculated) |
  |---|---|
  | 50 Hz | -3.8 dB |
  | 350 Hz | -3.0 dB |
  | 1 kHz | -1.7 dB |
  | 2 kHz | -0.4 dB |
  | 3 kHz | +0.3 dB |

- **It applies to every NFM channel in the instance**, and overrides `-Q`. CTCSS squelch isn't
  affected by the level change, since it compares tones with each other.
- **Changing it needs a restart** (or SIGHUP). `reload_diff` ignores it without saying so.
- **An unknown value is a config error.** Builds without NFM ignore the key.

### Feature List

`rtl_airband -v` prints a second line after the version: `Features: fork control_socket
device_status ...`. It lists this fork's capabilities, followed by the optional components
compiled in (`rdio_scanner`, `soapysdr`, `pulseaudio`, `nfm`; `mirisdr` until upstream v7.0.0
removed that driver). `fm_demod` follows `nfm`, since only NFM builds have it. Tools such as
[rtl-airband-panel](https://github.com/jschmall/rtl-airband-panel) use it to tell this fork
from a stock build, since both use the same `vN.x` version numbers. Names are only ever added,
never renamed or removed.

A third line names the librtlsdr in use, e.g. `librtlsdr: /usr/lib/x86_64-linux-gnu/librtlsdr.so.2.0.1
(pkg-config at build: 2.0.1)`, or `static` when it's linked into the binary. It's logged at startup
too. The library affects real gain: a distribution's osmocom librtlsdr and RTL-SDR Blog's fork can
differ by several dB at the same `gain` setting. The Dockerfile here builds the Blog fork, while a
build on a Debian or Ubuntu machine uses whatever `librtlsdr-dev` (or `/usr/local`) provides.

### Cross-Instance Mixer Input

Normally a mixer can only combine channels from devices declared in its own instance's
config. This lets a mixer in one instance absorb a channel's audio from a *different*
running instance, so you can combine feeds from separate SDRs/instances without merging
their configs into one process. Same-host only — it's built on a local Unix domain socket,
not real networking, and trusts the same-UID model the [control socket](#live-reconfiguration)
already uses (no TLS/auth beyond that).

**On the sending instance**, add a `mixer_remote` output to the channel whose audio you want
to share (works on a device channel or a mixer's own output, same as `udp_stream`):

```
outputs: (
  {
    type = "mixer_remote";
    dest_path = "/run/rtl_airband/mix1_remote.sock";  # keep this short - see note below
    stream_id = 1;
  }
);
```

**On the receiving instance**, add a `remote_inputs` block to the mixer that should absorb
it:

```
mixers: {
  mix1: {
    remote_inputs: (
      {
        listen_path = "/run/rtl_airband/mix1_remote.sock";  # must match dest_path above
        stream_id = 1;                                       # must match too
        ampfactor = 1.0;
        balance = 0.0;
        label = "Unit 12";  # optional - used by send_tx_tags; there's no local channel here to pull a label from
      }
    );
    outputs: ( ... );
  };
};
```

Multiple `remote_inputs` entries can share one `listen_path`, distinguished by `stream_id`
— useful when several channels from the same sending instance feed the same mixer.

**Keep `dest_path`/`listen_path` short.** These are real filesystem Unix domain socket
paths, capped at 107 bytes by the OS — a deeply nested path (e.g. under a build or test
scratch directory) can silently exceed that and fail to start. A short path like
`/run/rtl_airband/mix1.sock` is safe.

Startup order between the two instances doesn't matter — the sending side never blocks
waiting for the receiver, and a receiver that isn't listening yet just means dropped
packets (counted, not fatal) until it comes up. If the sending instance dies or its audio
path drops, the mixer just goes quiet on that input instead of crashing — see the
`mixer_remote_last_packet_time_seconds` metric below to tell "quiet" apart from "gone."

This is a same-host-only, initial-landing feature: no live add/remove of a remote input
(config-only, needs a restart to change), no cross-host support, and only whole-mixer
enable/disable (no per-remote-input toggle) via the control socket. See
[`FORK-DELTA.md`](FORK-DELTA.md) (item 42) for full engineering detail.

### Metrics Exposed via the Stats Endpoint

`stats_filepath` (and the HTTP metrics endpoint serving it) is written in Prometheus
text-exposition format every 15 seconds. On top of upstream's per-channel signal/squelch
metrics, this fork adds counters for diagnosing *why* a device or output is falling behind,
rather than just knowing that it is.

**Per-device input buffer** (label: `device`):
| Metric | Meaning |
|---|---|
| `buffer_overflow_count` | RX thread overwrote I/Q samples the demod thread hadn't read yet — the demod thread is falling behind. |
| `buffer_underrun_count` | Demod thread found insufficient samples to process a batch and had to wait. Expected to increment frequently under healthy load; a value that goes flat while `buffer_overflow_count` climbs for the same device is the signature of a CPU-saturated demod thread rather than USB/host starvation. |

**Output handoff** (labels: `device` or `mixer`, plus `input` for mixer inputs):
| Metric | Meaning |
|---|---|
| `output_overrun_count` | Demod (or mixer) thread produced a new batch before the output thread drained the previous one. |
| `input_overrun_count` | A device fed a mixer input before the mixer thread consumed the prior contents. |

**Per-output** (labels: `device`+`channel`+`output`, or `mixer`+`output`):
| Metric | Meaning |
|---|---|
| `icecast_disconnect_count` | Icecast output's connection was lost (network error, exceeded send backlog, or the owning device failing) and had to be reconnected. |
| `icecast_backlog_exceeded_count` | Subset of the above — specifically caused by the local encode rate outpacing what Icecast could drain. |
| `icecast_tx_tag_update_count` | Number of times a `send_tx_tags` or `send_scan_freq_tags` metadata update (on-air label set/cleared) was successfully applied. |
| `icecast_metadata_failure_count` | A metadata update the Icecast server didn't accept, or that never reached it. Audio is unaffected. |
| `icecast_metadata_superseded_count` | A metadata update replaced by a newer one before it was sent, e.g. a transmission that ended while its start tag was still queued. |
| `lame_encode_failure_count` | `lame_encode_buffer_ieee_float()` returned an error, for any output that encodes mp3 (icecast, file). |
| `file_write_failure_count` | Short/failed `fwrite()` on a file or rawfile output; the output is disabled immediately after, so this should stay at 0 on a healthy instance. |
| `udp_stream_dropped_packet_count` | A `udp_stream` packet was dropped by a bounds check (length/buffer-size mismatch) instead of overrunning a buffer. |
| `mixer_remote_dropped_packet_count` | A `mixer_remote` output's send failed — a bounds check, or the `sendto()` itself (e.g. the receiving instance isn't listening yet). |
| `pulse_underflow_count` / `pulse_overflow_count` / `pulse_disconnect_count` | PulseAudio stream underflow/overflow, and disconnects forced by the write path (latency check or a failed write). Requires the `PULSEAUDIO` build option. |

**Cross-instance mixer input, receiving side** (label: `listen_path`, plus `stream_id` for per-route metrics — see [Cross-Instance Mixer Input](#cross-instance-mixer-input)):
| Metric | Meaning |
|---|---|
| `mixer_remote_last_packet_time_seconds` | Unix timestamp of the last packet received for a `remote_inputs` route (0 = never). Distinguishes a quiet-but-alive sender from one whose process is gone entirely. |
| `mixer_remote_route_failure_count{reason=...}` | Per-route failures: `rate_mismatch`, `sample_count_mismatch`, `malformed_payload`, `seq_gap`, `seq_reorder_or_duplicate`, `seq_restart` (the sender restarted; one per restart). Two senders wrongly sharing a `stream_id` show as steadily climbing `seq_gap` plus either `seq_restart` or `seq_reorder_or_duplicate`, depending on how far apart their counters are. |
| `mixer_remote_listener_failure_count{reason=...}` | Per-listener failures that can't be attributed to a specific route: `rejected_uid`, `malformed_header`, `unknown_stream`. |

**Process-wide**:
| Metric | Meaning |
|---|---|
| `device_ppm_correction` / `device_auto_ppm_residual_ppm` / `device_auto_ppm_adjustment_count` | Per device (label `device`), only for devices with `auto_ppm` configured: the correction currently applied, the further correction auto_ppm estimates is still needed, and how many times it has adjusted. See [Automatic PPM Correction](#automatic-ppm-correction). |
| `process_cpu_seconds_total` | Cumulative user+system CPU time for this process (standard Prometheus convention — `rate()` this in Grafana to get CPU utilization, correlatable against the buffer/output counters above). |
| `rdio_scanner_queue_drop_count` / `rdio_scanner_upload_failure_count` | Completed transmissions dropped because the shared upload queue was full, and uploads that failed after exhausting retries. Shared by every `rdio_scanner`-configured output (one upload queue/worker thread process-wide). Requires the `RDIO_SCANNER` build option. |

### Major / Minor Version Changes:

Changes as of v5.1.0:
 - License is now GPLv2 [#503](https://github.com/rtl-airband/RTLSDR-Airband/discussions/503)

NOTE: Repo URL has moved to https://github.com/rtl-airband/RTLSDR-Airband see [#502](https://github.com/rtl-airband/RTLSDR-Airband/discussions/502) for info

Changes as of v5.0.0:
 - PRs will be opened directly against `main` and the `unstable` branch will no longer be used
 - Version tags will be automatically created on each merge to `main`
 - A release will be created on each `major` or `minor` version tag but not `minor` tags
 - Checking out `main` is recommended over using a release artifact to stay on the latest version
 - This repo has significantly diverged from the original project [microtony/RTLSDR-Airband](https://github.com/microtony/RTLSDR-Airband) so it has been been detached (ie no longer a fork).
 - Specific build support for `rpiv1`, `armv7-generic`, and `armv8-generic` have been deprecated for the new default `native`, see [#447](https://github.com/rtl-airband/RTLSDR-Airband/discussions/447)


## Overview

RTLSDR-Airband receives analog radio voice channels and produces
audio streams which can be routed to various outputs, such as online
streaming services like LiveATC.net. Originally the only SDR type
supported by the program was Realtek DVB-T dongle (hence the project's
name). However, thanks to SoapySDR vendor-neutral SDR library, other
radios are now supported as well.

## Documentation

User's manual is now on the [wiki](https://github.com/rtl-airband/RTLSDR-Airband/wiki).

## Contributing

Changes are merged through pull requests. Open a pull request from either a branch in
this repository or from your own fork.

Branches in this repository are named `<prefix>/<short_description>`, where the
prefix is a username or a category such as `dev` or `fix` (e.g. `dev/drop_macos14_ci`,
`fix/docker-ci-no-push-on-pr`).

VSCode setup is provided, running in the devcontainer installs all dependencies. If
developing locally, install the [pre-commit](https://pre-commit.com) hooks once after
cloning (`pre-commit install`). NOTE: [uv](https://docs.astral.sh/uv/) needs to be
installed to run the pre-commit hooks.

## Credits and thanks

I hereby express my gratitude to everybody who helped with the development and testing
of RTLSDR-Airband. Special thanks go to:

* Dave Pascoe
* SDR Guru
* Marcus Ströbel
* strix-technica
* Tomasz Lemiech
* charlie-foxtrot

## License

Copyright (C) 2022-2025 charlie-foxtrot

Copyright (C) 2015-2022 Tomasz Lemiech <szpajder@gmail.com>

Based on original work by Wong Man Hang <microtony@gmail.com>

This program is free software; you can redistribute it and/or
modify it under the terms of the GNU General Public License
as published by the Free Software Foundation; either version 2
of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, see <https://www.gnu.org/licenses/>.

## Open Source Licenses of bundled code

### gpu_fft

BCM2835 "GPU_FFT" release 2.0
Copyright (c) 2014, Andrew Holme.
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright
  notice, this list of conditions and the following disclaimer.
* Redistributions in binary form must reproduce the above copyright
  notice, this list of conditions and the following disclaimer in the
  documentation and/or other materials provided with the distribution.
* Neither the name of the copyright holder nor the
  names of its contributors may be used to endorse or promote products
  derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

### rtl-sdr

* Copyright (C) 2012 by Steve Markgraf <steve@steve-m.de>
* Copyright (C) 2015 by Kyle Keen <keenerd@gmail.com>
* GNU General Public License Version 2
