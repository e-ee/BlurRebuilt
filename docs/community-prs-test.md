# Community PR integration (experimental)

Base: working issue16-native-sdr branch at 305a74903c19d5a68bf4ce637a9beaad05cdb706.

- PR #9 (teymurl3ng, f92a7a6ed664e19dadd1899d661025e44d7288eb): optional InputFusion 0.4.1, saved FPS limit, PerMonitorV2 manifest, refresh and adapter selection, settings/photo fixes, installer. Four already-integrated renderer repairs are byte-identical to upstream v1.9 and were not reapplied. The README and release workflow changes are applied to our current files, retaining v1.9 notes and corrected cache dependencies.
- PR #18 (Scannou, 13eb46c98dbc90a2796df4fcd444d07ddbe17657): 64 ms menu-only audio ring, race buffering unchanged, audio scheduling.
- PR #19 (Scannou, f1e55e8ec8e3cefbbd19f844084aa4e495fa9ba3): separate single-sample color target and copy for AA-off refraction. Applied to PR #9's renderer source with exact hunk context.

All previous AMD SDR shader fixes remain. The startup DPI call is retained as a fallback; the new manifest declares per-monitor DPI awareness. CI builds fresh shaders and uploads a portable ZIP before attempting installer packaging. No release is published. The PR #9 author explicitly notes the exact submitted tree and clean-Windows installer were not fully validated. Test the portable build first. Test menus/audio, entering and leaving races, shunt/puddles with AA off and on, graphics FPS setting persistence, high resolution and controller vibration. To isolate controller changes set BLUR_INPUT_BACKEND=system. To compare adapter selection set BLUR_DX11_GPU=system. HDR remains opt-in. 
