# WebRTC Android network freeze fix

A small source patch for native Android WebRTC m150 that moves blocking network-interface enumeration off the WebRTC network thread. Proposed upstream in [LiveKit/libwebrtc PR #376](https://github.com/livekit/libwebrtc/pull/376).

## Symptoms and diagnosis

On Xiaomi 12 Lite over Wi-Fi, audio and video regularly froze together. Network-thread dispatch stalled for about 1.4–1.5 seconds roughly every 3.5 seconds. Synchronous `getifaddrs()` (netlink `RTM_GETADDR`) was observed blocking the thread; a standalone local loopback also reproduced the stalls. The exact vendor-kernel cause remains unknown.

## Change

- Perform Android interface enumeration on a worker and return the snapshot to the owning network thread.
- Preserve network conversion, network-monitor metadata, merging and ICE notifications on the owner.
- Coalesce pending requests and guard callbacks against teardown.
- Leave other platforms synchronous.

## Applying the patch

Tested source base: WebRTC m150.7871.10, commit `45da21b2e48019b9b7c4ef158e73aad7cfb7793e`. The upstream PR uses LiveKit's m150_release base `02b23792db1a0b33902ef2a9fa6707c9b01e5966` with matching preimage blobs.

From the WebRTC source checkout, with no conflicting changes:

```sh
git apply --check /path/to/webrtc-android-network-freeze-fix/0001-android-async-interface-enumeration.patch
git apply /path/to/webrtc-android-network-freeze-fix/0001-android-async-interface-enumeration.patch
```

Rebuild the Android WebRTC artifact using the matching SDK/build configuration. See [webrtc-build m150.7871.10](https://github.com/webrtc-sdk/webrtc-build/releases/tag/m150.7871.10). Alternatively, download the tested experimental [ARM64-prefixed AAR from GitHub Releases](https://github.com/Boris7000/webrtc-android-network-freeze-fix/releases/tag/v150.7871.10-patch1), with SHA-256 and upstream license notices. Only the ARM64 native library is patched; other ABIs are unchanged. Replace the matching original `io.github.webrtc-sdk:android-prefixed:150.7871.10` AAR rather than including both. No local WebRTC source build is needed to use this binary.

## Validation and limitations

The native ARM64 build succeeded. In a several-minute post-change Wi-Fi audio/video/screenshare call on Xiaomi 12 Lite, the periodic simultaneous freezes were not observed; the maximum observed network-thread dispatch was about 56 ms. Occasional isolated frame stalls remain possible. This is not proof of a universal fix or a controlled across-device comparison. Full upstream tests, lifecycle and network-change regression coverage are pending.

## License

The patch pertains to WebRTC's BSD-licensed source. The upstream LICENSE and PATENTS notices are included unchanged. See the upstream PR for review and integration status.
