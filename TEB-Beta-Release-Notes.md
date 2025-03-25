This topic contains the release notes for the most recent TEB (Twitch Enhanced Broadcasting) OBS Studio beta build. 

For all previous releases, please refer to [[TEB Beta Release Notes Archive]].

# TEB beta `v50` release

Release Date: 2025.03.25.

This TEB beta release is based on [OBS Studio v31.0.2](https://github.com/obsproject/obs-studio/releases/tag/31.0.2) and includes new features, changes, and bug fixes described at the link. Additionally, all upstream unreleased [changes as of 2025.03.17](https://github.com/obsproject/obs-studio/commits/master/) are also included.

:warning: This release is more bleeding edge than builds from the recent past and includes many unreleased upstream OBS Studio changes.

ℹ️ For NVIDIA GPUs, `v50` requires NVIDIA driver version 570.0 or higher (this applies to both Windows and Linux).

## New Changes

* Feature: Groundwork for supporting multiple canvas
* Feature Removal: Remove Client Performance Events (Twitch-internal Berryessa)
* Feature Removal: The option to enable Simulcast when using WHIP/WebRTC Output is removed from the TEB Beta build. Refer to [Upstream PR#10885](https://github.com/obsproject/obs-studio/pull/10885)

## Previously Released Changes

The following list describes changes in the TEB Beta build that were included in previous builds and are not available in the OBS Studio release. Where applicable, the upstream OBS Studio PR (pull request) is referenced.

* Feature: Set the codec level properly when using AMF encoders [Upstream PR#11548](https://github.com/obsproject/obs-studio/pull/11548)
* Feature: Enable the Windows updater for Enhanced Broadcasting builds
* Feature: Stream Delay and “Enable Network Optimizations” / “Enable TCP Pacing” are now compatible with Enhanced Broadcasting and have been re-enabled.
* Feature: Dynamic Bitrate (beta) Support
* Feature: Core Plugin File Checksum Validation
* Feature Removal: Remove PresentMon telemetry
* Bugfix: Fix a bug in the interaction between enabling Enhanced Broadcasting and Dynamic bitrate (beta)

## TEB-Linux: Previously released changes

The following list describes <ins>Linux-specific changes</ins> in the TEB Beta build that are not available in the OBS Studio release. Where applicable, the upstream OBS Studio PR (pull request) is referenced.

* Feature: Linux support has been enabled and supports NVIDIA, AMD, and Intel GPUs [Upstream PR#11541](https://github.com/obsproject/obs-studio/pull/11541)
  * Feature: "Connect Account" option is now available (X11-based desktops)
  * Feature: Improve the GPU detection logic to prevent invalid information on multi-GPU systems
  * Improvement: Parse `.flatpak-info` file if present in flatpaks
  * Improvement: Handle "profile" setting string-to-integer conversion for VAAPI encoders in the TEB code instead of obs-ffmpeg
  * Bugfix: Fix GPU card probing logic to provide non-empty GPU data in the configuration request
* Improvement: Enable JACK and PulseAudio for non-flatpak builds
* Bug Fix (flatpak only): Fix AMD HEVC VAAPI vertical resolution (1920x1080)
  * Note: The fix only applies to flatpak. DEB and standalone builds will send the wrong vertical resolution for HEVC 1080p (1920x1088)
  * Applied an FFmpeg patch
  * KDE 6.8 runtime is now used upstream

## Changes merged upstream in OBS Studio

The following list describes changes that have been merged in the OBS Studio release:

* Feature: [Amazon IVS Support for FindIngest](https://github.com/obsproject/obs-studio/pull/10634)
* Feature: [Broadcast Performance Metrics (Timestamps & Frame Counters)](https://github.com/obsproject/obs-studio/pull/11004)
* Bugfix: [Improve timestamp alignment for advanced codecs (AV1)](https://github.com/obsproject/obs-studio/pull/10996)
* Bugfix: [AutoConfig wizard was overwriting the stream key](https://github.com/obsproject/obs-studio/pull/11532)
* Bugfix: [If multitrack streaming failed, selecting the non-multitrack fallback option could cause a crash in some cases](https://github.com/obsproject/obs-studio/pull/11534)
* Bugfix: [Fix NV_ENC_ERR_INCOMPATIBLE_CLIENT_KEY error](https://github.com/obsproject/obs-studio/pull/11259)
* Bugfix: [Fix encoder session cleanup](https://github.com/obsproject/obs-studio/pull/11296)
* Bugfix: [BPM crash when using stream delay](https://github.com/obsproject/obs-studio/pull/11291)
* Bugfix: [Prevent reconnect loop when stream key has become invalid](https://github.com/obsproject/obs-studio/pull/11304)
* Improvement: [Set preferred encoder format to NV12 for multitrack encoders](https://github.com/obsproject/obs-studio/pull/11336)
* Bugfix: [Amazon IVS auto mode is broken](https://github.com/obsproject/obs-studio/pull/11525)
* Bug Fix: BPM: Fix potential null-pointer dereference [Upstream PR#11805](https://github.com/obsproject/obs-studio/pull/11805)
* Feature: Add support for additional pixel formats (in addition to NV12) for the canvas and automatically convert to NV12 using the GPU for texture encoders  [Upstream PR#11337](https://github.com/obsproject/obs-studio/pull/11337)
  * This allows advanced workflows like recording in I444 while live-streaming in NV12
  * Add GPU optimized colorspace and range conversion
* Feature: Send configured audio channels to GCC [Upstream PR#11141](https://github.com/obsproject/obs-studio/pull/11141)
* Bugfix: Fix automatic reconnection behavior (i.e. when disconnected after 48 hours when running a 24/7 broadcast) [Upstream PR#11452](https://github.com/obsproject/obs-studio/pull/11452)

# Builds and Source Code

* [Windows TEB beta v50 build](https://d50yg09cghihd.cloudfront.net/beta/obs-studio-31.0.2-enhanced-broadcasting-v50-windows-x64.zip)
* Linux builds: Please refer to [[TEB Beta Linux Installation]]
* [TEB beta v50 source code](https://github.com/amazon-contributing/upstreaming-to-obs-studio/tree/release/v50)