This topic contains the release notes for the most recent TEB (Twitch Enhanced Broadcasting) OBS Studio beta build.

For all previous releases, please refer to [[TEB Beta Release Notes Archive]].

# TEB beta `v62` release

Release Date: 2026.03.13.

This TEB beta release is based on [OBS Studio v32.1.0](https://github.com/obsproject/obs-studio/releases/tag/32.1.0) and includes new features, changes, and bug fixes described at the link.

## New Changes

* Added an experimental "Bicubic with interpolation" scale filter
    + Testing has showed better quality/performance compared to regular Bicubic
    + Will be enabled for Enhanced Broadcasting later, but can already be used for recording or single-track streaming
* Fixed canvases malfunctioning after changing main OBS video settings (e.g. FPS)

## Previously Released Changes

The following list describes changes in the TEB Beta build that were included in previous builds and are not available in the OBS Studio release. Where applicable, the upstream OBS Studio PR (pull request) is referenced.

* Feature: Dynamic Bitrate (beta) Support
* Feature: Improve multitrack dynamic bitrate support for AMD-based GPUs
* Feature: Improved detection for Hardware Accelearted GPU Scheduling (HAGS)
* Feature: Core Plugin File Checksum Validation
* Feature: Enable the Windows updater for Enhanced Broadcasting builds
* Bugfix: Fix a bug in the interaction between enabling Enhanced Broadcasting and Dynamic bitrate (beta)

## Changes merged upstream in OBS Studio

The following list describes changes that have been merged in the OBS Studio release:

* Feature: Workaround for flashing/hanging browser docks [Upstream obs-browser PR#482](https://github.com/obsproject/obs-browser/pull/482)
* Feature: Set the codec level properly when using AMF encoders [Upstream PR#11548](https://github.com/obsproject/obs-studio/pull/11548)
* Feature: Stream Delay [Upstream PR#12003](https://github.com/obsproject/obs-studio/pull/12003) and “Enable Network Optimizations” / “Enable TCP Pacing” [Upstream PR#12004](https://github.com/obsproject/obs-studio/pull/12004) are now compatible with Enhanced Broadcasting and have been re-enabled.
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
* Feature: Linux support has been enabled and supports NVIDIA, AMD, and Intel GPUs [Upstream PR#11541](https://github.com/obsproject/obs-studio/pull/11541)
* Feature: Add callback for reconnection decision [Upstream PR#11925](https://github.com/obsproject/obs-studio/pull/11925)
* Bugfix: Reset reconnecting state when can_reconnect is false [Upstream PR#11926](https://github.com/obsproject/obs-studio/pull/11926)
* Feature: Canvases - Part One [Upstream PR#11823](https://github.com/obsproject/obs-studio/pull/11823)
* Bugfix: HEVC video packet priority is now set correctly which should help avoid player errors when dropping frames due to network congestion [Upstream PR#12474](https://github.com/obsproject/obs-studio/pull/12474)
* Bugfix: Supported codecs sent to the configuration API will no longer include unsupported codecs (e.g. HEVC on pre-Turing NVIDIA GPUs) [Upstream PR#12419](https://github.com/obsproject/obs-studio/pull/12419)
* Bugfix: Prevent temporary encoder stalls from permanently increasing stream delay [Upstream PR#12316](https://github.com/obsproject/obs-studio/pull/12316)
* Bugfix: Fixed HEVC caption data using the wrong SEI type, causing playback errors on some devices [Upstream PR#12992](https://github.com/obsproject/obs-studio/pull/12992)

# Builds and Source Code

* [Windows TEB beta v62 build](https://d50yg09cghihd.cloudfront.net/beta/obs-studio-32.1.0-enhanced-broadcasting-v62-windows-x64.zip)
* [TEB beta v62 source code](https://github.com/amazon-contributing/upstreaming-to-obs-studio/tree/release/v62)
