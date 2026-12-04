# Issue 16 native SDR candidate

Based on upstream v1.9. Experimental only; not a verified fix.

The Windows CI workflow compiles fresh built-in shaders and FX11 effects with BLUR_BUILD_SHADERS=ON. It packages the resulting executable and matching fx11 directory as an Actions artifact, not a release.

## Test procedure

1. Back up the original BlurRebuilt.exe and fx11 folder in an existing game installation. Move the old fx11 folder aside rather than mixing shader versions.
2. Extract the inner candidate ZIP into the game directory. Rename or remove local DXVK d3d11.dll and dxgi.dll (back them up first).
3. Run Test Native SDR.bat. This clears the WARP override, explicitly disables HDR, and uses the verified DPI compatibility setting. The executable also defaults to SDR and attempts DPI awareness at WinMain.
4. Start with the same 1680x1050 resolution and AA settings as the previous test, then repeat at higher resolutions. Compare menus, races, lights and reflections, and FPS with the same settings, track and FPS cap as retail DX9. Save hdr_output.log and screenshots of any corruption. A successful compilation is not evidence of correct AMD rendering.
5. To test the HDR-capable path separately, run from cmd with `set BLUR_DX11_HDR=on` and start BlurRebuilt.exe without the test launcher. HDR is experimental; do not enable it in the initial comparison.

No DXVK binaries are included. The upstream device creation code may still fall back to WARP on device creation failure; very slow performance would warrant checking for software rendering rather than assuming native GPU acceleration.
