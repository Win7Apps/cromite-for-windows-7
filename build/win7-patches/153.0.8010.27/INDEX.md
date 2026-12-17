# Win7 patchset index — apply order

Generated from `build/win7_patches_list.txt`. Files were renamed from the
upstream commit hash to `<order>-<subject-slug>`; the full upstream hash is
kept in the `Upstream commit` column (and in the untouched `commit_hashes.txt`).
Status: `normal` = renamed diff only, `skip` = dropped via `overrides/skip/`,
`override-*` = replaced by `overrides/<phase>/<stem>.patch`.

| # | File | Upstream commit | Status | Subject |
|---|---|---|---|---|
| 001 | `001-sqlite-vfs-use-128-bit-file-identifiers-on-windows-when-possible.diff` | `0bf7837c896b8dc8b37fe001d5253d093b7eb9a6` | normal | [sqlite_vfs] Use 128-bit file identifiers on Windows when possible |
| 002 | `002-remove-windows-11-mica-titlebar.diff` | `597e54a1b91a5eac141894651f7ed3671ab33a17` | normal | Remove Windows 11 Mica titlebar |
| 003 | `003-views-win-set-capture-exclusion-affinity-on-system-menus-and.diff` | `5969a8ec10153ac5d0514edcafa57f5c87091652` | normal | [views/win] Set capture exclusion affinity on system menus and owned popup windows |
| 004 | `004-mojo-delete-legacy-non-ipcz-mojo-core-files-and-code.diff` | `39682534f667aa2841aecc3858c2b64a32b63c2d` | normal | mojo: Delete legacy (non-ipcz) Mojo Core files and code |
| 005 | `005-serial-read-usb-strings-for-windows-display-names.diff` | `260baf3d7da82d46c22f5dc253891d86e1d49202` | normal | serial: Read USB strings for Windows display names |
| 006 | `006-remove-the-overlay.diff` | `d187e979e64442c23ca220047e7fd9baa0b61cbb` | normal | Remove the Overlay |
| 007 | `007-remove-gl-webgl-video-texture.diff` | `835b8bba95407943bb3aafc5b6a05c117f367f9e` | normal | Remove GL_WEBGL_video_texture |
| 008 | `008-directx9-backend-removal-remove-shader-model-3-code-paths.diff` | `fdb5d1f7570e6d7c4c2bfa8e8b7307e0abb8454c` | normal | DirectX9 Backend Removal: Remove shader model 3 code paths |
| 009 | `009-directx9-backend-removal-remove-shader-translator-code.diff` | `04e32f4479e2b4708c4dc6138e6a4e9011063090` | normal | DirectX9 Backend Removal: Remove shader translator code |
| 010 | `010-directx9-backend-removal-remove-non-shader-backend-files.diff` | `c1f9769be2c257fb0edcd7f735d6dd9be6d01d99` | normal | DirectX9 Backend Removal: Remove non-shader backend files |
| 011 | `011-default-browser-settings-window-finder-utility.diff` | `f391b43b5d481e0029b3e53ea4ecb100dc8ba1c7` | normal | [Default Browser] Settings Window Finder Utility |
| 012 | `012-remove-d3d9-angle-backend-support-from-chromium.diff` | `0bd6138e433483c2bb346a52190bd7d58bb3aefa` | normal | Remove D3D9 ANGLE backend support from Chromium |
| 013 | `013-permissions-fix-re-entrancy-crash-in-systemmediasourcewin.diff` | `a499e5f1f5fe105bec73d7a88dcecd549dc823c2` | normal | [Permissions] Fix re-entrancy crash in SystemMediaSourceWin |
| 014 | `014-make-hardware-configuration-and-initialization-guards-re-setable.diff` | `932ea64e32ee29518e601b8b1dcc4f40d2ca77ad` | normal | Make hardware configuration and initialization guards (re)setable. |
| 015 | `015-dbsc-implement-tpm-key-certification-on-windows.diff` | `8f99b231f4647ea25ecabc2e7ce53e8ca914d7d7` | normal | [dbsc] Implement TPM key certification on Windows |
| 016 | `016-remove-legacy-win8-metro-installer-cleanup.diff` | `4de37534b11e18416ef9389dcd779f3c173b86fe` | normal | Remove legacy Win8 Metro installer cleanup |
| 017 | `017-base-win-use-delay-loading-for-tbs-dll.diff` | `f25d9efc6e85c09e817480ed03954f14a2a64064` | normal | [base/win] Use delay loading for tbs.dll |
| 018 | `018-reland-do-not-follow-reparse-points-in-base.diff` | `aed056dc0487e9abd001ec7e7fcc189f6b5954be` | normal | Reland "Do not follow reparse points in base::DeletePathRecursively on Windows" |
| 019 | `019-harden-mojo-ipcz-and-verify-server-privilege-in-updater-and-ec.diff` | `0e083d39ead647192b1bbeccf443b3a4630f27f1` | normal | Harden Mojo IPCz and verify server privilege in updater and EC |
| 020 | `020-remove-d3d11-dependency-from-hdrmetadatahelperwin.diff` | `10dba43d139baf0a72545d011759b90e77b79ea2` | normal | Remove D3D11 dependency from HDRMetadataHelperWin |
| 021 | `021-remove-fontsrclocalmatching-flag.diff` | `304f0cb3bf1b1409bee44c03731ced9c1217ffd2` | normal | Remove FontSrcLocalMatching flag |
| 022 | `022-use-gpu-texture-in-desktop-capture.diff` | `1d5a6e111f7dc0d600c625a9ead6dd0a1b7219a9` | normal | Use GPU texture in desktop capture |
| 023 | `023-spanify-ui-gfx-buffer-accesses.diff` | `69cd84da1e7f8aaef1238a429e2d1227d6b6bc20` | normal | Spanify ui/gfx buffer accesses |
| 024 | `024-vertical-tabs-fix-window-corners-on-chromeos-and-windows.diff` | `0e81d8e279b641e2730c3fa874e0b3684a85542d` | normal | [Vertical Tabs] Fix window corners on ChromeOS and Windows |
| 025 | `025-don-t-build-font-unique-name-lookup-code-on-windows.diff` | `b2c098d226863dfcc030831f8caf9931159d150c` | normal | Don't build font_unique_name_lookup code on Windows |
| 026 | `026-fail-fast-the-return-value-of-idxgidevice-getadapter.diff` | `aa3cdd75f43e6cec2c729021bf3c9e2edb9bc56d` | normal | Fail fast the return value of IDXGIDevice::GetAdapter |
| 027 | `027-enable-fontdataservice-by-default-on-windows.diff` | `8a88dd86918ef8f78b4fcfc58570b76f8cef83c3` | normal | Enable FontDataService by default on Windows |
| 028 | `028-fail-fast-d3d11-queryinterface-calls.diff` | `b02e914476cc0359819163489b323c4be3f34ef9` | normal | Fail fast D3D11 QueryInterface calls |
| 029 | `029-d3d12-skip-waiting-on-fences-signaled-by-the-same-queue.diff` | `345d3aa088b8cacbddd3fad525f0313c92c9d924` | normal | D3D12: Skip waiting on fences signaled by the same queue. |
| 030 | `030-use-async-dns-lookup-api-on-windows.diff` | `43700eb8f5f300198d6b9cdf0225e9b226366fee` | normal | Use async DNS lookup API on Windows |
| 031 | `031-libc-windows-enable-thread-hardware-concurrency-to-support-more.diff` | `3aaa11bce1343794f3d8a4423e7e9969130dccdc` | normal | [libc++][Windows] Enable thread::hardware_concurrency to support more than 64 processors (#168229) |
| 032 | `032-enable-kfallbacktoswifgles3notsupported-for-windows.diff` | `6bd797bbdec087e124046e31037ca6417d5028ef` | normal | Enable kFallbackToSWIfGLES3NotSupported for windows |
| 033 | `033-reland-flip-swiftshader-deprecation-to-launched.diff` | `e80b4b262d8fc4483fade77414bf90efe88e3041` | normal | Reland "Flip SwiftShader deprecation to launched." |
| 034 | `034-remove-supports-passthrough-decoders-from-contextgroup.diff` | `2e44f71237504761375c8aaa5408a09185eb00e7` | normal | Remove \|supports_passthrough_decoders\| from ContextGroup constructor. |
| 035 | `035-remove-passthroughcommanddecodersupported.diff` | `ed03688edb6e1c21b64b0dfb9c0eadda8eb7318f` | normal | Remove PassthroughCommandDecoderSupported(). |
| 036 | `036-remove-legacy-code-of-kglimplementationdesktop.diff` | `9e0d8cfb3b9d5ab418ad43729dcd2fde01230044` | normal | Remove legacy code of `kGLImplementationDesktop` |
| 037 | `037-remove-kglimplementationdesktopname-and-kglimplementationapplena.diff` | `78a007680ddf2bc6913f7b8e56e9647cd7c562eb` | normal | Remove `kGLImplementationDesktopName` and `kGLImplementationAppleName` |
| 038 | `038-remove-desktopgl-and-desktopglcoreprofile.diff` | `3389640bcb39f116ba7307265f9f52ef099b3bb0` | normal | Remove DesktopGL and DesktopGLCoreProfile. |
| 039 | `039-check-that-passthrough-command-decoder-is-used-on-launched.diff` | `041cb248e818823caaaabc67db92b16499d0416d` | normal | CHECK that passthrough command decoder is used on launched platforms |
| 040 | `040-remove-legacy-build-defines.diff` | `c83333076cc3b9abb3e158d56f81e7068dfa91d9` | normal | Remove legacy build defines |
| 041 | `041-remove-partial-precision-intrinsics.diff` | `5903f21dcb5efcba530d087686e267609ffd62b5` | normal | Remove 'partial precision' intrinsics |
| 042 | `042-delete-the-legacy-opengl-es-implementation-s-source-code.diff` | `c0a055bfb780981c5e57d4fd05dc841ba5811297` | normal | Delete the legacy OpenGL ES implementation's source code |
| 043 | `043-stop-building-legacy-swiftshader-gl-in-chromium.diff` | `1d450ae99a0f4ade28dd55dac962f8b28d990376` | normal | Stop building legacy SwiftShader GL in Chromium |
| 044 | `044-fix-ash-chrome-msan-errors.diff` | `cbe4499eae04013ad7724b381426efc7f8c6d3b9` | normal | Fix ash-chrome MSAN errors |
| 045 | `045-remove-legacy-swiftshader.diff` | `f383e7b44ddfdcf189b5abe595db2c7aac0db354` | normal | Remove legacy SwiftShader |
| 046 | `046-use-swangle-for-webgl-on-all-platforms.diff` | `ca83d4877f484c087a9aece1d5b8216a47943641` | normal | Use SwANGLE for WebGL on all platforms |
| 047 | `047-use-swangle-for-webgl-on-linux-and-windows.diff` | `afe6fcac77022cb00b9f41e637d618c43bacbc3f` | normal | Use SwANGLE for WebGL on Linux and Windows |
| 048 | `048-installer-delete-some-code-that-is-no-longer-needed.diff` | `dd50cefb7ce844b0f36f2ca173efa3df5392dd8a` | normal | [installer] Delete some code that is no longer needed |
| 049 | `049-re-enable-fsanitize-array-bounds.diff` | `3ccdffbff1f10ca773a1947eb96f370dc56da2fe` | normal | Re-enable `-fsanitize=array-bounds` |
| 050 | `050-m142-add-lru-cache-to-gfx-canvas-getstringwidth-getstringwidthf.diff` | `f68f40924c388e9c2e5f62554f01a0c9906309eb` | normal | [M142] Add LRU cache to gfx:Canvas::GetStringWidth()/GetStringWidthF() |
| 051 | `051-make-strokeinputmodeler-class-concrete-again-and-move-model.diff` | `78108d439176fbda4281ea897712e829f730016a` | normal | Make `StrokeInputModeler` class concrete again, and move model-specific implementation behind a new `InputModelImpl` interface |
| 052 | `052-add-secondary-windows-option-for-windows-graphics-capture.diff` | `412ea40eeb9971c6ca11e8f8789ad4d42e195710` | normal | Add secondary windows option for Windows.Graphics.Capture window capture |
| 053 | `053-windows-use-direct-unbuffered-i-o-when-extracting-archives.diff` | `24101aa8ce1083c4623114a512c2cb4c884140d3` | normal | [Windows] Use direct unbuffered I/O when extracting archives |
| 054 | `054-remove-no-longer-correct-code.diff` | `462310cede4d85b1a989f584ff44b387091ac23c` | normal | Remove no-longer-correct code. |
| 055 | `055-implement-pthread-mutex-t-using-srwlock-on-windows.diff` | `6680723e663ce279fcf56355ff17513f07397a53` | skip | Implement pthread_mutex_t using SRWLOCK on Windows |
| 056 | `056-implement-pthread-mutex-t-using-srwlock-on-windows.diff` | `fdf1db62ef7ffe0f0dc77eac18c814a883fd55a0` | skip | Implement pthread_mutex_t using SRWLOCK on Windows |
| 057 | `057-a11yperformance-add-an-experiment-to-call-uiadisconnectprovider.diff` | `84352669d58e2789cf4d655e0037d73418451770` | normal | [A11yPerformance] Add an experiment to call UiaDisconnectProvider |
| 058 | `058-implement-webp-dsp-init-with-srwlock-for-windows.diff` | `54f23b049e06b2397722c2b3ee8e0e7bc4e6bf9b` | skip | Implement WEBP_DSP_INIT with SRWLOCK for Windows |
| 059 | `059-implement-pthread-mutex-t-using-srwlock-on-windows.diff` | `d77922a23d5a7615fcd42b05c0fcc5b2e2f25e94` | skip | Implement pthread_mutex_t using SRWLOCK on Windows |
| 060 | `060-gdm-window-audio-capture-application-id-heuristic.diff` | `1c058d1fe091acfb268fdf26af27cebc638d58c6` | normal | [gDM] Window audio capture application id heuristic |
| 061 | `061-reland-win-call-compareobjecthandles-directly.diff` | `502ae1c9f3ca0cacf534e58e3c2c1c726c78c51b` | normal | Reland "[Win] Call CompareObjectHandles directly" |
| 062 | `062-webnn-enable-loading-onnxruntime-dll-from-windows-ml-within.diff` | `a0d3fd17aa44f1e1819f303969530bbf214466c8` | normal | WebNN: Enable loading onnxruntime.dll from Windows ML within sandbox |
| 063 | `063-remove-manifest-v2-availability-policy.diff` | `6b2d509c86d688309dcf4a4c625b029849044322` | normal | Remove manifest v2 availability policy |
| 064 | `064-remove-report-ecn-as-a-quic-configuration-option-always-sending.diff` | `d062e0eccf1145c838ab30a55517d1ef91beccf0` | normal | Remove report_ecn as a QUIC configuration option, always sending ACK-ECN instead. |
| 065 | `065-finalize-windows-sdk-update.diff` | `9a6551725381f24413bf607273c0557ca9b10472` | normal | Finalize Windows SDK Update |
| 066 | `066-clipboardchange-event-extend-clipboardmonitor-adds-windows.diff` | `04aebf0ae47f89d92ecf8fb7021d6479c19497d4` | normal | [ClipboardChange event] - Extend ClipboardMonitor, adds Windows listener |
| 067 | `067-win-add-taskbar-manager-for-taskbar-pinning.diff` | `fa7a2cdb164c3fc380c48c44262a989ea57fc7bf` | normal | win: Add taskbar_manager for taskbar pinning |
| 068 | `068-add-d3d12vea-into-veafactory.diff` | `bbf10ba29c26e2330beea3949b5ed2aa88efb8bb` | normal | Add D3D12VEA into VEAFactory |
| 069 | `069-support-web-test-font-sideloading-for-fontdatamanager.diff` | `6764bd04f4701889850944e21e9438bcdba25aef` | normal | Support web test font sideloading for FontDataManager |
| 070 | `070-ensure-windows-does-not-throttle-high-resolution-timers.diff` | `3360a371841ced66376ad938e9343617371898bb` | normal | Ensure Windows does not throttle high resolution timers |
| 071 | `071-reland-get-devicescalefactor-for-the-captured-monitor-screen.diff` | `c58a767a23ab620a78fd92aa9d869881ba8afd25` | normal | Reland "Get DeviceScaleFactor for the captured monitor/screen" |
| 072 | `072-proxy-getlocaleinfo-localenametolcid.diff` | `a5a75196ef378efc537edc3037c643209f6ed4e7` | skip | Proxy GetLocaleInfo() & LocaleNameToLCID() |
| 073 | `073-reland-memory-move-process-memory-info-to-base.diff` | `490c80fbeef7f806646da05175e4430d34ea28b1` | normal | Reland "[memory] Move process memory info to base" |
| 074 | `074-reland-windows-startup-override-prefetch-parameter-on-singleton.diff` | `401d25e97aaa37f9e029b71db0b9aec5847a7d93` | normal | Reland "windows startup: OVERRIDE_PREFETCH_PARAMETER on singleton" |
| 075 | `075-add-ipv6-link-local-scope-id-to-ipendpoint.diff` | `182f32f9b5dcca678b5a6f35b3f17fc71e248f35` | skip | Add IPv6 link local scope ID to IPEndPoint |
| 076 | `076-added-fontdataservice-to-fieldtrial-testing-config.diff` | `f4322297d316ee5f3cd242c0ed22bdd34f826a05` | normal | Added FontDataService to fieldtrial testing config |
| 077 | `077-add-unit-tests-for-the-v8-etw-provider-and-implement-support-for.diff` | `531c83c498a232a8f9f59d921437eced663754ad` | override-deps | Add unit tests for the v8 ETW provider and implement support for |
| 078 | `078-restore-the-windows-parentprocessnamehash-histogram.diff` | `21b15227e9f225e8b84b1fa8ea09d91f21978db4` | normal | Restore the Windows.ParentProcessNameHash histogram |
| 079 | `079-remove-pointereventsfortouch-feature.diff` | `b0fcbd390602e2e029d8d02f53cf5816c31f7196` | normal | Remove PointerEventsForTouch feature |
| 080 | `080-disable-printcompositorlpac-feature-by-default.diff` | `efa380bd1178d49be94a4aae3904d6199b19075b` | normal | Disable PrintCompositorLPAC feature by default |
| 081 | `081-add-encrypted-string-support-in-crypto.diff` | `f6cca05898fa47ccb7a612032f229fcfc134bf0f` | skip | Add encrypted string support in crypto |
| 082 | `082-net-handle-synchronous-read-write-completion-in.diff` | `3eab70f79c8a799afe15b18cd88582f2c0be35af` | normal | [net] Handle synchronous read/write completion in TcpSocketIoCompletionPortWin |
| 083 | `083-only-initialize-mutexes-during-dllmain.diff` | `6b31cf1995f78f26e0f2fe136343ed09bd35f09b` | skip | Only initialize mutexes during DllMain |
| 084 | `084-base-improve-currentwallclockmicroseconds-on-windows.diff` | `a4201e4470e68498f2d885c5693f51d572e4c896` | normal | base: Improve CurrentWallclockMicroseconds() on Windows |
| 085 | `085-base-win-add-an-elevation-util-containing-common-functionality.diff` | `dd275f06681d7bc0989fb235e11a1c131133a315` | normal | base/win: add an `elevation_util` containing common functionality |
| 086 | `086-clean-up-knotreachedisfatal.diff` | `006c93b37f763acae4c48cc144765b420d6c7401` | normal | Clean up kNotReachedIsFatal |
| 087 | `087-threads-use-pthread-once-and-initonceexecuteonce.diff` | `5f3f66c683b699ed3da8167b39199eed69fb8c5a` | skip | threads: Use pthread_once and InitOnceExecuteOnce |
| 088 | `088-use-loadlibraryexw-when-loading-system-dlls.diff` | `6391537050a62900f5a3d7a966a57ddc8f29e2bb` | normal | Use LoadLibraryExW when loading system DLLs |
| 089 | `089-remove-webthreadscheduler-compositortaskrunner.diff` | `fd7a732bd8024d9182b1d237f1cc45319d0d6757` | normal | Remove WebThreadScheduler::CompositorTaskRunner |
| 090 | `090-win-improve-http-scheme-default-program-query.diff` | `7b1c72a2a3ab307d588608c64948e8262ecfe824` | normal | win: Improve HTTP scheme default program query |
| 091 | `091-handle-big-med-little-cores-in-estimatecpufrequency.diff` | `26204b0b038c3980f4b8053771f75d594b041508` | normal | Handle big/med/little cores in EstimateCpuFrequency |
| 092 | `092-settings-remove-obsolete-iswindows10ornewer-flag-and-related.diff` | `b0a01699f91e8692b6e38ae08ca1bd8ca7aa4b4b` | normal | Settings: Remove obsolete 'isWindows10OrNewer' flag and related code. |
| 093 | `093-store-encryptor-key-in-encrypted-memory.diff` | `ebd2c9e558c41fbf3ee45c19ef090f2ff7ae3050` | normal | Store Encryptor key in encrypted memory |
| 094 | `094-replace-gdi32-user32-calls-in-unrar-on-windows-with-lower-level.diff` | `cca10402b07faebfd0a3f5651fad43f14d87a6c2` | normal | Replace gdi32/user32 calls in unrar on Windows with lower level ones |
| 095 | `095-remove-legacy-shellexecute-pinning-from-installer-utils.diff` | `7e816638559c70f903630fd0142e81e97eca8541` | normal | Remove legacy shellexecute pinning from Installer utils. |
| 096 | `096-remove-the-pointer-length-constructor-for-hstringreference.diff` | `ca69d96dfbeef99f5791d756271bac2960272f47` | normal | Remove the pointer/length constructor for HStringReference |
| 097 | `097-remove-base-prereadfile-fallback-on-windows.diff` | `7816ff59a2709bbcc9e9d2c6a9094c6fc19bbd98` | normal | Remove base::PreReadFile() fallback on Windows |
| 098 | `098-refresh-app-bound-encryption-metrics.diff` | `234a525b110b90991b9e8911fca538670e06b558` | normal | Refresh app-bound encryption metrics. |
| 099 | `099-update-skia-flags-related-to-legacy-behavior.diff` | `972ebe2cf911242319321b31839d9872c0a73c4a` | normal | Update Skia flags related to legacy behavior |
| 100 | `100-remove-setinputscope-function-decl.diff` | `c9f77e03ce8060e117e87fa3dfee6b170ba8a771` | normal | Remove SetInputScope function decl. |
| 101 | `101-set-subsystem-version-to-10-0-across-the-board.diff` | `7d18a6547958dd23a10105c447c34876087dd23a` | normal | Set subsystem version to 10.0 across the board. |
| 102 | `102-remove-setinputscope-call.diff` | `d8ea6f3e14936c27d8a51dac42b8021326640f19` | normal | Remove SetInputScope call. |
| 103 | `103-remove-imm32-from-windows.diff` | `cc3c872a63a956767e66a7e938ef9b479dcef9de` | normal | Remove IMM32 from Windows. |
| 104 | `104-pa-create-internal-partition-for-metadata-management.diff` | `6f5a395abd17cada6754f53535a34830c2fd3c8f` | normal | [PA] Create "Internal Partition" for metadata management |
| 105 | `105-remove-skfontmgr-refdefault-and-dependent-apis.diff` | `3f55be91033222d4b1f174c04f26afc261725b69` | normal | Remove SkFontMgr::RefDefault() and dependent APIs |
| 106 | `106-fix-image-will-be-cropped-if-windowcapturerwingdi-used.diff` | `844225a76a98aa3be5aca09c19ab72a5e7b6c38a` | normal | Fix 'Image will be cropped if WindowCapturerWinGdi used' |
| 107 | `107-remove-final-use-of-legacy-skfontmgr-methods.diff` | `fa624b96d056ed5b498dc8f79a9e32c3b7917134` | normal | Remove final use of legacy SkFontMgr methods |
| 108 | `108-media-add-media-foundation-codec-package-install-paths-locator.diff` | `c2d8278f44ca21ec314af4031fea555308b9b882` | normal | media: add media foundation codec package install paths locator |
| 109 | `109-implement-getthreadcputimens-based-on-querythreadcycletime.diff` | `093985eb1df49484f148dce0b0dba877136c6e90` | normal | Implement GetThreadCPUTimeNs based on QueryThreadCycleTime. |
| 110 | `110-updated-gdi-compatibility-patch-for-m123.diff` | `6e7f70b3938d6da0533642f48a60d8307841b521` | normal | Updated GDI compatibility patch for M123+ |
| 111 | `111-extensions-c2s-remove-corner-radius-optional-value-in-hover-card.diff` | `bb8af098bb8b784cd39e40e2737f263b7eeb4ab7` | normal | [Extensions c2s] Remove corner_radius optional value in hover card |
| 112 | `112-qos-tweak-setcurrentthreadqualityofservice-on-windows.diff` | `e90ffab94583760260d750420866853545ba0afc` | normal | [QoS] Tweak SetCurrentThreadQualityOfService on Windows |
| 113 | `113-win-remove-win10-version-check-in-postbrowserstart.diff` | `b4224301f1e33d6ef2837ee68bd63256e6583f18` | normal | win: Remove Win10 version check in PostBrowserStart |
| 114 | `114-combined-revert-of-the-unattended-default-codepaths.diff` | `d81627939bb8c00c62b076104e2ae9e357af9ca9` | normal | Combined Revert of the Unattended Default Codepaths |
| 115 | `115-remove-late-binding-code-for-compareobjecthandles-api.diff` | `49c7710ca436373e330606fed24964fa2c6bd025` | normal | Remove late binding code for CompareObjectHandles API |
| 116 | `116-windows-use-ordinary-imports-for-ro-i-uni-nitialize.diff` | `ec863f413cd4d748a09d06fecd83c32dcf484034` | normal | [windows] Use ordinary imports for Ro{I,Uni}nitialize |
| 117 | `117-enable-testing-of-winsboxwarmupprocessprng.diff` | `8e13e4b80f075b0700527ad1d2c0d610fc30f5ed` | normal | Enable testing of WinSboxWarmupProcessPrng |
| 118 | `118-simplify-dwm-transitions-on-windows.diff` | `392e5f43aae8d225a118145cbc5f5bb104cbe541` | normal | Simplify DWM transitions on Windows |
| 119 | `119-use-processprng-instead-of-rtlgenrandom-on-windows.diff` | `e79649ba4d515a1b5f57e397431d81f079ff158e` | normal | Use ProcessPrng instead of RtlGenRandom on Windows |
| 120 | `120-call-processprng-not-rtlgenrandom-systemfunction036.diff` | `c53f0e2e845304a7300e85f6e28f0d920540c807` | normal | Call ProcessPrng not RtlGenRandom/SystemFunction036 |
| 121 | `121-delete-unused-font-fallback-code.diff` | `469877fbaf6409f8a444c26612e519e80a76e6c8` | normal | Delete unused font fallback code |
| 122 | `122-win-build-bump-msc-ver-to-1934.diff` | `7d3ad5c6af75407e3d1d9a1827a8628f1fd904b5` | normal | [win build] Bump _MSC_VER to 1934. |
| 123 | `123-win-use-the-system-drawn-mica-titlebar-materials-on-windows-11.diff` | `e7304f7eca9ce82d42a48ae2ce19f48f50be051c` | normal | [win] Use the system-drawn Mica titlebar materials on Windows 11 22H2 |
| 124 | `124-remove-gdi-text-support.diff` | `027c71073dcc5cd59e221a326f553d2fc771ab9b` | normal | Remove GDI text support |
| 125 | `125-avoid-busy-waiting-in-sampler-thread-if-windows-supports.diff` | `c19d5d673f4f69de535a9c524e720acaa6773e75` | normal | Avoid busy-waiting in sampler thread if Windows supports precise sleep |
| 126 | `126-introduce-liveticks-on-windows.diff` | `8ea9be6fcd98b893ba908278f0e0bb96d8cf14c8` | normal | Introduce LiveTicks on Windows |
| 127 | `127-remove-onjobempty-and-onprocessempty-from-sandbox-policy.diff` | `0da61a42f2556375cc91c2cbd15d2a7e904b0569` | normal | remove OnJobEmpty and OnProcessEmpty from sandbox policy |
| 128 | `128-remove-processtracker-from-sandbox-events-thread.diff` | `6932a687ee777790e66193fe391b46d0259b62b0` | normal | Remove ProcessTracker from sandbox events thread |
| 129 | `129-remove-joblevel-knone.diff` | `3b15eb42f8c3df8dd4d51da3aba244755bc8f5ef` | normal | Remove JobLevel::kNone |
| 130 | `130-bluetooth-remove-low-energy-support-from-the-non-winrt-backend.diff` | `1457f4f4e9f77d8d5ed18654539f5126cff3015f` | normal | bluetooth: Remove low-energy support from the non-WinRT backend |
| 131 | `131-call-getprocessmitigationpolicy-directly.diff` | `9444f6b1021e3968094c446cd358b4f89e5b7622` | normal | Call GetProcessMitigationPolicy directly |
| 132 | `132-win7dep-remove-win7-code-in-gpu-for-media-foundation-vea.diff` | `dedaa2707f96d456f33e40d906fcbd86f6b1cfc0` | normal | win7dep: remove win7 code in gpu for media_foundation_vea |
| 133 | `133-remove-renderer-side-font-sideloading-on-windows.diff` | `271d9799dd49f4fb20d93427217d6673f8cffee7` | normal | Remove renderer-side font sideloading on Windows |
| 134 | `134-sideload-testing-fonts-in-the-browser-on-windows.diff` | `a85e95125be5fbe44d0892c7cbf4230a0f473222` | normal | Sideload testing fonts in the browser on Windows |
| 135 | `135-win-remove-scopedprotocolentry.diff` | `323beab16b865c075a48b3fcd981444923fa26a9` | normal | win: remove ScopedProtocolEntry |
| 136 | `136-win7dep-call-roactivateinstance-and-rogetactivationfactory.diff` | `7a7a41c9d02f786d2a82eb3fe3920c6b29cc2863` | normal | win7dep: Call RoActivateInstance and RoGetActivationFactory directly |
| 137 | `137-win7dep-update-obsolete-win-version-string.diff` | `635955e06deb13e0608faef263fc51d0d2c1f73b` | normal | win7dep: update obsolete win version string |
| 138 | `138-win7dep-remove-wmi-antivirus-metrics.diff` | `0d90c70857828cf293ca3d7d432ff8ed2f82f5dc` | normal | win7dep: Remove WMI.Antivirus metrics |
| 139 | `139-win7dep-remove-resolvecorewinrtstringdelayload.diff` | `7e3540931d1980b6723f67dd2bf79934007b31ae` | normal | win7dep: Remove ResolveCoreWinRTStringDelayload |
| 140 | `140-enable-mojoipcz-by-default-on-most-platforms.diff` | `4d7d662656d266ee915192ec60e6c1b7c0e9ccd0` | normal | Enable MojoIpcz by default on most platforms |
| 141 | `141-win7dep-remove-hstring-compare-link-with-onecore-lib.diff` | `6f9f47c4c0b4d584f4a83f7bcc4a3d0fad0fcfbb` | normal | win7dep: remove hstring_compare, link with OneCore.lib |
| 142 | `142-win7dep-remove-code-only-needed-for-win7.diff` | `59ea690d1838a90cb1449922b0a5768be755ffef` | normal | win7dep: Remove code only needed for Win7 |
| 143 | `143-win7dep-call-getfirmwaretype-directly.diff` | `75451183be4921d6b788e7d750cf04d4a69b299d` | normal | win7dep: Call GetFirmwareType directly |
| 144 | `144-bluetooth-remove-test-support-for-the-non-winrt-low-energy.diff` | `b8b77ce3e9ad47b1f3b7fb7e33822522692519dc` | normal | bluetooth: Remove test support for the non-WinRT low-energy backend |
| 145 | `145-add-agentinfo-structure-to-client-76.diff` | `c2ba682be08251c46154c6a54125ca5139b44b89` | normal | Add AgentInfo structure to Client (#76) |
| 146 | `146-win7dep-use-windowscreatestringreference-directly.diff` | `b391bab75038dfa9ebc2cb2fcad8e58cc8956ea0` | normal | win7dep: Use WindowsCreateStringReference directly |
| 147 | `147-win7dep-remove-device-gamepad-xinputenable-usage.diff` | `395dcded28622abaa691e2f0a280be166cb669f5` | normal | win7dep: Remove device/gamepad xInputEnable usage |
| 148 | `148-win7dep-call-getpointertype-directly.diff` | `42a6c50d306791be116d3b9ceaa6e9259baa5b64` | normal | win7dep: Call GetPointerType directly |
| 149 | `149-bluetooth-remove-the-knewblewinimplementation-flag.diff` | `24f29d2acd73e8bfca46ed882cc4e62e8d8575ce` | normal | bluetooth: Remove the kNewBLEWinImplementation flag |
| 150 | `150-rendertext-add-feature-flag-to-remove-fontlink-fallbacks.diff` | `736ed6e5da7f81505b547d4b03d31b30ed025a46` | normal | [RenderText] Add feature flag to remove fontlink fallbacks. |
| 151 | `151-win7dep-remove-unsupported-versions-of-windows-from-gpu-tests.diff` | `28bef590ad9233c3580464ac7e6a963fee47995f` | normal | win7dep: Remove unsupported versions of Windows from gpu tests |
| 152 | `152-re-initialize-the-dxgi-capturer-when-the-dpi-of-the-monitor.diff` | `60795e8c7ac95eff82896e4a4b7ade34a46b6e56` | normal | Re-initialize the DXGI capturer when the DPI of the monitor changes |
| 153 | `153-win7dep-remove-wmi-av-code-not-called-on-win10.diff` | `7129f9fd4a70523bcc19b03675860961900ee90b` | normal | win7dep: Remove WMI AV code not called on Win10+ |
| 154 | `154-win7dep-call-registersuspendresumenotification-directly.diff` | `294dfebbaadbc4f808091f9ab0ecfff3e791d936` | normal | win7dep: call RegisterSuspendResumeNotification directly |
| 155 | `155-win7dep-firefox-importer-can-call-setdlldirectoryw-directly.diff` | `55c106525435efd437726155bcceac918dbbfa68` | normal | win7dep: Firefox importer can call SetDllDirectoryW directly |
| 156 | `156-win7dep-remove-win7-code-in-network-fetcher.diff` | `7cf6e2ae1dd30123a85bdf260a94152d39459621` | normal | win7dep: Remove Win7 code in network fetcher |
| 157 | `157-win7dep-remove-support-for-win7-in-win-tracelogging-code.diff` | `88c26c398dde988d27ea58b509a62eb90959e11c` | normal | win7dep: remove support for Win7 in Win TraceLogging code |
| 158 | `158-win7dep-call-shgetknownfolderpath-directly.diff` | `ee3e07d733fc5694049a2aa88dc434b4c38d1d08` | normal | win7dep: Call SHGetKnownFolderPath directly |
| 159 | `159-win7dep-call-winhttp-methods-directly.diff` | `662549cb03d9f50bed531209acf4491b92885148` | normal | win7dep: Call winhttp methods directly |
| 160 | `160-win7dep-use-load-library-search-system32-unconditionally.diff` | `e279161ddcea78accf98e1e07b1956dbcc0430e5` | normal | win7dep: use LOAD_LIBRARY_SEARCH_SYSTEM32 unconditionally |
| 161 | `161-win7dep-remove-pre-win10-dpi-awareness-code.diff` | `7f08fad90ee9a7aaf9505d1d94029edb01a8c420` | normal | win7dep: Remove pre-win10 Dpi awareness code |
| 162 | `162-win7dep-remove-win7-8-code-in-chrome-browser.diff` | `80823df1147faf396ac45c60be62f71aa7fce9d2` | normal | win7dep: remove Win7/8 code in chrome/browser |
| 163 | `163-remove-windows-7-8-1-specific-font-lookup-cache-dir-interface.diff` | `07d52af30745dd2f674820c5ea70823a11ab31be` | normal | Remove Windows 7 & 8.1 specific font lookup cache dir interface |
| 164 | `164-win7dep-remove-win7-8-code-from-chrome.diff` | `2b8c98b8c31b487f9cb92a1d3c3ba90d2c9fc98c` | normal | win7dep: Remove Win7/8 code from chrome/* |
| 165 | `165-partitionalloc-remove-dynamic-gigacage-path-on-windows.diff` | `fe275fc6cfda33393941e850bfcbf28071a90af7` | normal | [PartitionAlloc] Remove dynamic GigaCage path on Windows |
| 166 | `166-win7dep-remove-non-aeroglass-code.diff` | `85a8bf56bee1ca1bb95c781b30128beb8c73b35a` | normal | win7dep: remove non aeroglass code |
| 167 | `167-base-use-discardvirtualmemory-unconditionally-on-windows.diff` | `50cfa76110c087aa6717a651a903b8befc5f2988` | normal | [base] Use DiscardVirtualMemory unconditionally on Windows |
| 168 | `168-remove-win8-checks-in-partition-alloc.diff` | `72d4eca42f5a36ebf442cb5dd4d7214453b7c81c` | normal | Remove win8 checks in partition_alloc |
| 169 | `169-win7dep-remove-win7-8-code-from-ui.diff` | `3792dc10f6f9c01409ea05718663a25e13b69e7c` | normal | win7dep: Remove win7/8 code from ui/* |
| 170 | `170-win7dep-remove-win7-8-code-from-content-and-third-party-blink.diff` | `3682d7432ea6d3a50661ca565759509a57fe3d4c` | normal | win7dep: remove Win7/8 code from content and third_party/blink |
| 171 | `171-win7dep-remove-win7-8-code-in-base.diff` | `4fab588413d7d461a7587f283cc2419d9496aa21` | normal | win7dep: Remove win7/8 code in base/* |
| 172 | `172-win7dep-remove-win7-8-code-from-mojo-for-ipcz.diff` | `3225b0b53ab0d27a0d28e2f8e5a2d3616cbded4e` | normal | win7dep: Remove Win7/8 code from mojo for ipcz |
| 173 | `173-win7dep-remove-win7-8-code-from-c-b-shell-integration.diff` | `4141d1bd474a33bd036a277e9cb5fd300e9c7506` | normal | win7dep: remove win7/8 code from c/b/shell_integration |
| 174 | `174-delete-unused-enumeration-functions-in-chrome-elf.diff` | `ba6460bd04c011606ca31aa027fd7918656abfe0` | normal | Delete unused enumeration functions in chrome_elf |
| 175 | `175-win7dep-remove-win7-8-code-from-gpu.diff` | `2456509b2191fccc11b55e5cb287a9b210a71c45` | normal | win7dep: Remove Win7/8 code from gpu/* |
| 176 | `176-win7dep-remove-win7-8-code-from-services.diff` | `36b5c3f874c11abf1fc87db26eb00790598840eb` | normal | win7dep: remove Win7/8 code from services/* |
| 177 | `177-win7dep-win7-8-removal-cleanup-of-third-party-blink.diff` | `02ba9c6cd5bea39c79abfabdf7f1b370fa8bfee7` | normal | win7dep: Win7/8 removal cleanup of third_party/blink |
| 178 | `178-win7dep-remove-win7-8-code-from-ui-dirs.diff` | `056a891186fbf7b5cd3f857c331ab3ad5a69019d` | normal | win7dep: Remove Win7/8 code from ui dirs |
| 179 | `179-win7dep-remove-dwmcomposition-change-handling.diff` | `d5f0e760f5aed28faabca45be463c7de413d6da1` | normal | win7dep: Remove DWMComposition change handling |
| 180 | `180-win7dep-remove-win7-8-code-from-remoting.diff` | `bb3fd1a408e3cfc0b94e9509667bff0f9bd6ccf4` | normal | win7dep: Remove Win7/8 code from remoting/* |
| 181 | `181-win7dep-remove-win7-8-code-from-media.diff` | `26ba560951d62d61737c053f6fc97a374494a4d0` | normal | win7dep: Remove Win7/8 code from media/ |
| 182 | `182-win7dep-remove-win7-8-code-in-gaiacp.diff` | `717169ec33aae8197e16169d85096bfaaea92fb9` | normal | win7dep: Remove Win7/8 code in gaiacp |
| 183 | `183-win7dep-remove-more-win7-8-code-from-content.diff` | `624270e006ec6a562086c3887dc67621ed76c2e5` | normal | win7dep: Remove more Win7/8 code from content/* |
| 184 | `184-win7dep-remove-win7-8-code-for-setting-default-apps.diff` | `19f32ffcfada3669ae53dc746e7582a4e2911a66` | normal | win7dep: Remove Win7/8 code for setting default apps |
| 185 | `185-win7dep-remove-probeappisdefaulthandlers-and-functions-no.diff` | `57fcad35c4de89862ba6ca366ab6019ddc525964` | normal | win7dep: Remove ProbeAppIsDefaultHandlers and functions no longer used |
| 186 | `186-win7dep-remove-deprecated-win7-8-code-from-installer.diff` | `d278521bbc3298486af54263a397459c17937cc8` | normal | win7dep: Remove deprecated Win7/8 code from installer |
| 187 | `187-win7dep-remove-win7-8-code-from-cb-webapp.diff` | `2f03062aa31309b6bef1a8e5a4736c3e20217602` | normal | win7dep: Remove Win7/8 code from cb/webapp |
| 188 | `188-win7dep-make-installer-updater-fail-pre-win10.diff` | `9c677bc699ff7bf2f6e225ca52452a24a9a4eebb` | normal | win7dep: Make installer/updater fail pre win10. |
| 189 | `189-win7dep-remove-win7-support-from-content.diff` | `439bea7ed8100f158ebe52baebfd1cb8af668f98` | normal | win7dep: Remove win7 support from content |
| 190 | `190-win7dep-remove-win7-8-code-from-some-chrome-browser-dirs.diff` | `73e4f70fcb1913c0da887ae1c42a67d092c989cc` | normal | win7dep: Remove Win7/8 code from some chrome/browser dirs |
| 191 | `191-win7dep-remove-win7-8-code-from-device.diff` | `09c0b0212ff27c0377ed5eff8cb5156fb01a6c2b` | normal | win7dep: Remove win7/8 code from device/ |
| 192 | `192-win7dep-remove-tooltipwin.diff` | `5f7198bd21f95662f50d72fd211df522c7501c1f` | normal | win7dep: Remove TooltipWin |
| 193 | `193-win7dep-remove-win7-8-code-from-components.diff` | `9a0a4140ce523cac5283b1d734accf8a9a6daaac` | normal | win7dep: remove win7/8 code from components |
| 194 | `194-win7dep-remove-obsolete-win7-8-code-from-cbui.diff` | `fb6c6605c9a248bcc42a74bd68fc42dddb51d272` | normal | win7dep: Remove obsolete Win7/8 code from cbui |
| 195 | `195-win7dep-remove-pre-win10-code-from-c-b-win.diff` | `ac3499b534dd3d236d59e0341380d3c813ac36a4` | normal | win7dep: Remove pre Win10 code from c/b/win |
| 196 | `196-win7dep-remove-win7-8-specific-code-in-some-chrome-browser-dirs.diff` | `0c6be2020d0f79977041248dac32db68417d1839` | normal | win7dep: remove Win7/8 specific code in some chrome/browser dirs |
| 197 | `197-win7dep-remove-win7-8-specific-code-in-base-win.diff` | `2ab31ec4b328f1cd3848d4a6f4b5828765719fda` | normal | win7dep: Remove Win7/8-specific code in base/win |
| 198 | `198-win7dep-remove-win7-default-apps-dialog-support.diff` | `6e9ec66e9ff089b4bfdf1deae444d269b4219dbd` | normal | win7dep: remove Win7 default apps dialog support |
| 199 | `199-win7dep-remove-win7-code-in-path-service-and-base-process.diff` | `8c88556609dfe415758593e6c753c77f9d522a9a` | normal | win7dep: Remove Win7 code in path_service and base process |
| 200 | `200-win7dep-remove-win7-support-from-base-debug-test.diff` | `48aaf3cde8001b025b42f4485b5de2922ac212ab` | normal | win7dep: Remove Win7 support from base debug+test |
| 201 | `201-win7dep-remove-win7-8-code-in-base-threading-task.diff` | `fd07a8aefafa6842ce023e013d7dd7a7ca3fd728` | normal | win7dep: Remove Win7+8 code in base/threading+task |
| 202 | `202-win7dep-use-prefetchvirtualmemory-directly.diff` | `aabfcff435633f069c02f0dab8f6cbfc1e4b4c1c` | normal | win7dep: Use ::PrefetchVirtualMemory directly |
| 203 | `203-win7dep-remove-pre-win10-support-in-wmi-integration.diff` | `31bfeba7b7c97536b10d0861835065c29a5d2d30` | normal | win7dep: Remove pre win10 support in WMI integration |
| 204 | `204-create-base-sysinfo-numberofefficientprocessors.diff` | `833562ba069776d7a6bafcd250e4b75479775a88` | normal | Create base::SysInfo::NumberOfEfficientProcessors() |
| 205 | `205-call-setprocessmitigationpolicy-directly-for-win-10.diff` | `c11fc5168add0639555796318bfb63404184ef52` | normal | Call SetProcessMitigationPolicy directly for Win 10+ |
| 206 | `206-windows-cleanup-version-differences-in-service-interception-code.diff` | `88187a354f0a77e7f080fe52963adfc581ae5051` | normal | [Windows] Cleanup version differences in service interception code. |
| 207 | `207-windows-remove-unnecessary-getprocaddress-calls.diff` | `12ae206505bf486712a692a6c7556ea1da5edfce` | normal | [Windows] Remove unnecessary GetProcAddress calls. |
| 208 | `208-windows-remove-remaining-sandbox-windows-version-checks.diff` | `af8bb4e5de9a12c7e9443ca5b50198e8d22c05bd` | normal | [Windows] Remove remaining sandbox Windows version checks. |
| 209 | `209-windows-remove-windows-7-fallback-for-handle-enumeration.diff` | `2cab8367dd145569c2164306e9b2d24c5afdb027` | normal | [Windows] Remove Windows 7 fallback for handle enumeration. |
| 210 | `210-remove-win-8-fallback-handling-in-dwritefontproxy.diff` | `b2e60f07f8f0b85c9fd803243aefb52fc5dad93d` | normal | Remove Win 8 fallback handling in DWriteFontProxy |
| 211 | `211-windows-remove-windows-7-and-8-code-from-process-mitigations.diff` | `b440c289d657721233595435ddddf45dcbb35e0f` | normal | [Windows] Remove Windows 7 and 8 code from process mitigations. |
| 212 | `212-windows-remove-old-sandbox-job-handling-for-windows-7-and-8.diff` | `7ae7dc1604c96d301e0d92d50f11c29787d18187` | normal | [Windows] Remove old sandbox job handling for Windows 7 and 8. |
| 213 | `213-newev-implement-isrunning-binary-signal.diff` | `e86dbe529c7f2b296f73be368da69954196f4c1a` | normal | [NewEV] Implement isRunning Binary Signal |
| 214 | `214-computepressure-cpu-probe-for-windows-using-pdh.diff` | `a3babf2b83dc0e1ab22dabc40b35612c03619017` | normal | [ComputePressure] CPU Probe for Windows using PDH |
| 215 | `215-add-wer-runtime-exception-helper-module-for-windows.diff` | `80520bd937021dfc37a67ca027291491120d3f27` | normal | Add WER runtime exception helper module for Windows |
| 216 | `216-set-selection-range-after-committed-composition-only-for-non.diff` | `78b86cae08358efb5f314f6234f0c9f7af15bb6f` | normal | Set selection range after committed composition only for non-IME input |
| 217 | `217-fix-failing-wgc-tests-on-win10.diff` | `c5b8c8f36b6ba20283074870ef4bdea0e1f51970` | normal | Fix failing WGC tests on Win10 |
| 218 | `218-reland-add-a-more-precise-version-of-averagecpu-on-windows.diff` | `24972c42198703b93772f24f306bd56bb49b827c` | normal | Reland "Add a more precise version of AverageCPU on Windows." |
| 219 | `219-remove-a-bunch-of-stale-default-on-windows-hardware-decode-flags.diff` | `689e7aa6b94febf3f2c8c169768a1769132098b3` | normal | Remove a bunch of stale default on Windows hardware decode flags. |
| 220 | `220-add-automatic-thread-count-selection.diff` | `9636af88b892703ed13ce9216723c63029b6dd1a` | normal | Add automatic thread count selection |
| 221 | `221-3-5-mb-system-wide-footprint-impact-due-to-thread-locals-in.diff` | `070b8db9d03184bac4b8a80a3326e1b2b0506e0b` | normal | 3.5 MB system-wide footprint impact due to thread-locals in libANGLE |
| 222 | `222-partitionalloc-use-thread-local-for-tls-access.diff` | `a04b34f54c5fed7520d402ef9a0a8b81a56b9347` | normal | [PartitionAlloc] Use thread_local for TLS access. |
| 223 | `223-reland-refactor-the-platformthread-api.diff` | `ad5037b4a81cf97c54c5b15fda8ee898f1827e58` | normal | Reland "Refactor the PlatformThread API." |
| 224 | `224-crypto-add-support-for-tpm-backed-keys-on-windows.diff` | `979ee875cb9249d7e5fa20ee2875bfa0c6f9f21f` | normal | crypto: add support for TPM-backed keys on Windows. |
| 225 | `225-require-sse3-on-x86-platforms.diff` | `5bb2864fdd57e45c84459520234b37a01e7a015a` | normal | Require SSE3 on x86 platforms. |
| 226 | `226-libcxx-hook-up-a-number-of-operation-functions-to-their-windows.diff` | `30a674996a0950d095605963db3df0f80e480424` | normal | [libcxx] Hook up a number of operation functions to their windows counterparts |
| 227 | `227-libcxx-implement-the-stat-function-family-on-top-of-native.diff` | `907ff23406b5a12c0217fcc4b384000c4653299a` | normal | [libcxx] Implement the stat function family on top of native windows APIs |
| 228 | `228-mini-installer-retry-file-deletion-until-success-don-t-stop.diff` | `70e1ef5d352655ece7bbb73df152053588654f6b` | normal | [mini_installer] Retry file deletion until success (don't stop deletin'). |
| 229 | `229-partitionalloc-extend-spinningfutex-to-windows.diff` | `d7f053aa4653dd20df166d5b6258ac85893b90dd` | normal | [PartitionAlloc] Extend SpinningFutex to Windows. |
| 230 | `230-make-the-default-stack-size-smaller.diff` | `5c57c216de32a6bf6abd861d6ae6ee58b2b193f5` | normal | Make the default stack size smaller |
| 231 | `231-icu-13845-windows-timezone-detection-when-dst-is-off-map-to-an.diff` | `b4d056ab935921d615e93db159f842179b39acfb` | normal | ICU-13845 Windows timezone detection: When DST is off, map to an Etc/GMT+-hh zone. |
| 232 | `232-loader-sort-physical-devices-on-windows.diff` | `363a95a9b5db5e33e55aafcd36afddecf522185a` | normal | loader: Sort physical devices on Windows |
| 233 | `233-introduce-minifile-a-simple-wrapper-around-a-file-handle.diff` | `2b37317696be987d92de6ebc5a6e9d71e43bb2d8` | normal | Introduce MiniFile, a simple wrapper around a file handle. |
| 234 | `234-clean-up-mini-installer-s-implementation-of-expand.diff` | `d7ad20654fda7192383b63765db43c9daed7a90f` | normal | Clean up mini_installer's implementation of Expand. |
| 235 | `235-remove-disable-win32-lockdown-flag.diff` | `cafd683955ef1d85212ca1400d1376d059f71df2` | normal | Remove disable-win32-lockdown flag. |
| 236 | `236-use-createfiberex-instead-of-createfiber-141.diff` | `17b12a4481daa150e2d1ea3ada086b551b856707` | normal | Use CreateFiberEx instead of CreateFiber (#141) |
| 237 | `237-specify-luid-in-d3d11.diff` | `a2ec926cfcc44bf3cace1bd0795183d18834fcba` | normal | Specify LUID in D3D11 |
| 238 | `238-don-t-kill-other-channels-on-force-uninstall.diff` | `8d8ed5e4ed5c9bae4d7d2bb75a8ffea371248215` | normal | Don't kill other channels on force uninstall |
| 239 | `239-windows-add-dacl-lockdown-and-random-restricted-sid-for-gpu.diff` | `a670e7a23fbebbb27b0ae63880987d7f59661f22` | normal | [Windows] Add DACL lockdown and Random Restricted SID for GPU process. |
| 240 | `240-win-stop-setting-using-v110-sdk71.diff` | `69cb0173e70c3c29fa86982f19ec64b4a8396ceb` | skip | win: Stop setting _USING_V110_SDK71_. |
| 241 | `241-scheduler-replace-use-of-std-thread-with-marl-thread.diff` | `3f69e73ce7639b7d4a81d3b818586d3bacf964a4` | skip | Scheduler: Replace use of std::thread with marl::Thread |
| 242 | `242-enable-intel-shader-cache-for-older-drivers.diff` | `3a2dbe70ec8570ed00370d9f0a37c57ecab6e370` | normal | Enable Intel shader cache for older drivers. |
| 243 | `243-remove-the-deprecated-class-platformfontwin.diff` | `c8dfb92ac51591e06dce6b70bbeab164382efe5a` | normal | Remove the deprecated class PlatformFontWin |
| 244 | `244-implement-handling-for-ms-powerpoint-presentation-mode.diff` | `b588353543b1abab54fc22f3f248c0c816bfefdc` | normal | Implement handling for MS PowerPoint Presentation Mode. |
| 245 | `245-setup-etw-registration-in-chrome-dll.diff` | `a9274264bd203626a6530bebae3e7d4eae12c733` | normal | Setup etw registration in chrome.dll |
| 246 | `246-remove-base-win-getnonclientmetrics.diff` | `997ed997e3338bc2cde828b9d3617aeeba1f586f` | normal | Remove base::win::GetNonClientMetrics |
| 247 | `247-disable-fontsrclocalmatching-on-windows.diff` | `2636d85503e057621cfbfce7fb666caec1560312` | normal | Disable FontSrcLocalMatching on Windows |
| 248 | `248-fix-font-height-off-by-one-due-to-rounding.diff` | `d3045ebd7ab96e5b09d9b0ca7da1d2d4b7832d15` | normal | Fix font-height off-by one due to rounding |
| 249 | `249-use-dxgi-enumadapters-to-collect-gpu-info-instead-of-setupapi.diff` | `5c7dcc22c0e60a049c5404a58f661b9d965c2d82` | normal | Use DXGI EnumAdapters to collect GPU info instead of SetupAPI. |
| 250 | `250-win-sandbox-statically-link-setprocessdeppolicy.diff` | `95e62b61481920eebbcaa21a25f50682cb18249b` | skip | [Win-Sandbox] Statically link SetProcessDEPPolicy. |
| 251 | `251-remove-dynamic-import-of-preferred-ui-api-from-kernel32.diff` | `663525e0097433201ab3a9d374cf0398042cfb0f` | skip | Remove dynamic import of preferred UI API from kernel32. |
| 252 | `252-remove-dynamic-imports-from-windows-versioning.diff` | `a2569889cae33bb13d380f70a5f5892ec206af07` | skip | Remove dynamic imports from Windows versioning. |
| 253 | `253-updated-startupinformation-for-windows-7-api-support-and-memory.diff` | `5695e8e23a36945f986dc0ff043024839bf7c9c3` | normal | Updated StartupInformation for Windows 7 API support and memory handling. |
| 254 | `254-call-regdeletekeyex-directly-instead-of-via-a-wrapper.diff` | `1a5a84945886f72b31882b8abdd497992985595f` | skip | Call RegDeleteKeyEx directly instead of via a wrapper. |
| 255 | `255-gfe-relnote-replace-quicipaddress-with-a-standalone.diff` | `0dfdc0b07865610f66d95c91d2b9a404226c73a6` | skip | gfe-relnote: Replace QuicIpAddress with a standalone implementation. No functional change, not flag protected. |
| 256 | `256-use-getfinalpathnamebyhandlew-to-normalize-file-paths-on-windows.diff` | `84ee78c37199f563d107776508f5ff2aa1ff205e` | skip | Use GetFinalPathNameByHandleW to normalize file paths on Windows. |
| 257 | `257-fix-handle-search-failure-for-handle-slot-stuff.diff` | `535df75ba973adadcf74c761dc07c1103f92a106` | normal | Fix handle search failure for handle slot stuff |
| 258 | `258-implement-the-getfontlist-using-dwrite-instead-of-gdi-api.diff` | `326e11b2bedfdbb2f92766c01bfca34d3661aad7` | normal | Implement the GetFontList using DWrite instead of GDI API. |
| 259 | `259-win-re-enable-libc-on-windows.diff` | `4b298260f5327c09983083055a5775d5ce719cc1` | skip | win: Re-enable libc++ on Windows. |
| 260 | `260-implement-most-itextrangeprovider-getattributevalue-vt-i4.diff` | `f7379e3cb2cd2aa7109a9d5d66f79fdfc6f1df7a` | skip | Implement most ITextRangeProvider::GetAttributeValue VT_I4 Attributes |
| 261 | `261-remove-all-uses-of-shfileoperation-and-replace-with-supported.diff` | `a8bf44a38cd79a3742e59a6bdc67cdbe89a6e8f8` | normal | Remove all uses of SHFileOperation, and replace with supported APIs. |
| 262 | `262-windows-improve-pthread-wrapper.diff` | `9a33184db45f00f4b929a2696229015258e66f3c` | skip | Windows: Improve pthread wrapper |
| 263 | `263-gwp-asan-optimize-sampling-using-thread-local.diff` | `c72ef12f9ff6132ce2368484883fa0a391807f43` | normal | GWP-ASan: Optimize sampling using thread_local |
| 264 | `264-switch-to-psapi-version-2-to-avoid-having-to-load-psapi-dll.diff` | `5dc8c450e4ac2c18d3abd6d75730ff6a35fc2ccc` | normal | Switch to PSAPI_VERSION=2 to avoid having to load psapi.dll |
| 265 | `265-devtools-properly-dispose-remote-debugging-pipe-handles-on.diff` | `4cd80c4dd5f2402dcc274e31747e964d5838f3f8` | normal | DevTools: properly dispose remote-debugging-pipe handles on Windows |
| 266 | `266-replace-the-last-critical-section-with-srwlock.diff` | `eb7d5b69e97f8e7982f59a3ce64da15af4940dfd` | normal | Replace the last CRITICAL_SECTION with SRWLOCK. |
| 267 | `267-implement-aom-once-using-win32-initonce-functions.diff` | `e5eec6c5eb14e66e2733b135ef1c405c7e6424bf` | skip | Implement aom_once using Win32 InitOnce functions. |
| 268 | `268-use-the-ifiledialog-to-implement-selectfiledialog-on-windows.diff` | `24a053badf908d50c49935b34908fdac68bcfda1` | skip | Use the IFileDialog to implement SelectFileDialog on Windows |
| 269 | `269-added-configuration-macro-vma-use-stl-shared-mutex.diff` | `de9181b2ba8cfc5a0c7e29d19399a92b829706b3` | normal | Added configuration macro VMA_USE_STL_SHARED_MUTEX. |
| 270 | `270-allow-kernel-driver-access-for-audio-sandbox.diff` | `b20112dca79d2c9f951fc0bc780e171179c00a45` | normal | Allow kernel driver access for audio sandbox. |
| 271 | `271-delete-implementation-and-usage-of-addie7passwordinfo-and.diff` | `4f32fbdbd98c6346e834c90e49965c01beb9d899` | normal | Delete implementation and usage of AddIE7PasswordInfo and OnIE7PasswordReceived |
| 272 | `272-remove-support-for-importing-passwords-from-ie-6-and-ie-7.diff` | `4688e016f6975b66e36488dd8577b686b6d3dfa1` | normal | Remove support for importing passwords from IE 6 and IE 7+ |
| 273 | `273-add-heap-corruption-chrome-urls.diff` | `eb4a6ff50a1b18459d68ebbd066610cd483b6faa` | normal | Add Heap corruption chrome URLs. |
| 274 | `274-csrss-disconnect-more-thorough-locale-warmup.diff` | `28eb16f0368e39c495d90971324a8d528c028d1a` | normal | CSRSS disconnect: more thorough locale warmup. |
| 275 | `275-read-sdr-slider-on-win10-rs4.diff` | `92ab63bce8d5d3998463f3623c744d73a90eb797` | normal | read SDR slider on win10 rs4 |
| 276 | `276-remove-dynamic-load-and-call-for-getuserdefaultlocalename.diff` | `97d0c581ae51cb117d875b2a44f435a9e8f63ff0` | skip | Remove dynamic load and call for GetUserDefaultLocaleName |
| 277 | `277-adding-third-party-abseil-cpp.diff` | `f4f0f0e2af28098ac58f8548b13d1a1f46d7c846` | skip | Adding //third_party/abseil-cpp. |
| 278 | `278-windows-support.diff` | `b2fc4ab8099b802de934f24adf2da6e4c863bd3c` | skip | Windows support |
| 279 | `279-video-capture-rotate-frames-according-to-camera-orientation-on.diff` | `02bfcdc0ff540f1e3c47960e829145dc0f68fdf0` | normal | [Video capture] Rotate frames according to camera orientation on Windows. |
| 280 | `280-w32pthreads-always-use-vista-api-drop-xp-support.diff` | `9b121dfc32810250938021952aab4172a988cb56` | skip | w32pthreads: always use Vista+ API, drop XP support |
| 281 | `281-make-chrome-shortcut-support-setting-toast-activator-clsid.diff` | `350a8e0f8ab9bf3e17555c395854fa4d8d43f0d6` | normal | Make Chrome shortcut support setting toast activator CLSID |
| 282 | `282-removed-dead-code-behind-legacy-fontmgr-api-flag.diff` | `4815db5938afe88fa9a7f9ab0df38850b4c0093a` | normal | removed dead code behind legacy fontmgr api flag |
| 283 | `283-remove-useless-references-to-unsupported-windows-versions-1.diff` | `af4d0ad7d9233c1023b34c21540256aa424e7773` | skip | Remove useless references to unsupported windows versions (1) |
| 284 | `284-reland-add-windows-implementation-of-getdiscoverynetworkinfolist.diff` | `8f7a5ea7d66888d0c1d5b73e2a56e9b9de714e5e` | skip | Reland "Add Windows implementation of GetDiscoveryNetworkInfoList" |
| 285 | `285-remove-xp-compatibility-etw-thunks.diff` | `dac0996215e1c21aeef4360138eb159923ba755a` | skip | Remove XP compatibility ETW thunks |
| 286 | `286-remove-useless-references-to-unsupported-windows-versions-3.diff` | `4272e0fd06fa417c03289344a49c75054ea4b5f1` | skip | Remove useless references to unsupported windows versions (3) |
| 287 | `287-remove-useless-references-to-unsupported-windows-versions-5.diff` | `ab240ec5732236f4906e8f3734d07dd643832727` | override-base27 | Remove useless references to unsupported windows versions (5) |
| 288 | `288-remove-useless-references-to-unsupported-windows-versions-2.diff` | `bea7178baa44e7506cdf7afaedb9fffa04007842` | skip | Remove useless references to unsupported windows versions (2) |
| 289 | `289-removing-useless-win7-checks-standardize-its-use.diff` | `dddfcf1b9e97593f1321a6744a37e91e8a32d7ab` | normal | Removing useless Win7 checks + standardize its use |
| 290 | `290-move-isfullscreenmode-into-ui-base-fullscreen-win.diff` | `ac869358346b76b1339422ac9766a6aeb997a51a` | skip | Move IsFullScreenMode into //ui/base/fullscreen_win. |
| 291 | `291-save-thread-id-of-joined-thread-in-crash-dump.diff` | `0f0b3b210e12735f095829d1ee1277fe60de5d5b` | normal | Save thread ID of joined thread in crash dump. |
| 292 | `292-gpu-info-util-implement-getsysteminfo-on-windows.diff` | `8f77e5d3235dae4e28a39280ee883fecf3392998` | normal | gpu_info_util: Implement GetSystemInfo on Windows |
| 293 | `293-icu-13027-merge-in-changes-from-branches-shawnste-working-icu4c.diff` | `e9946ec98eb14f485a85f690fb41029d492b03a2` | skip | ICU-13027 - Merge in changes from 'branches/shawnste/working/icu4c' |
| 294 | `294-bound-the-impact-of-system-instability-on-chrome-instability.diff` | `deb62bfb3b4c7c2b78d6b6205766d9cf10ca39a0` | normal | Bound the impact of system instability on chrome instability. |
| 295 | `295-reland-support-multiple-tts-voices-on-windows.diff` | `953322582e01e05f831456fecea0d48af331f16f` | normal | Reland Support multiple TTS voices on Windows. |
| 296 | `296-make-static-initialization-threadsafe-by-default.diff` | `da667f7e960637d2531cf0306fbc2137633e1773` | skip | Make static initialization threadsafe by default |
| 297 | `297-remove-the-wave-based-audio-capture-implementation-for-windows.diff` | `a589a11cc8809c88d62b32a5810d6994fad45aaa` | normal | Remove the wave based audio capture implementation for Windows |
| 298 | `298-add-flag-can-delete-on-close-and-deleteonclose-for-use-on.diff` | `37dd92324bb996ba0c96e27f1e54f8d0f511294c` | normal | Add FLAG_CAN_DELETE_ON_CLOSE and DeleteOnClose for use on Windows. |
| 299 | `299-win-attempt-to-fix-unloaded-modules-list-by-using.diff` | `0567536f86fb10f9663fb30d6ebf08a7c35b975d` | normal | win: Attempt to fix unloaded modules list by using RtlGetUnloadEventTraceEx |
| 300 | `300-make-crashpad-use-the-user-data-dir-rather-than-always-default.diff` | `7433a2b305bbfcb8c469cddab9a1a3ab2c5b70d1` | normal | Make Crashpad use the user data dir, rather than always default location |
| 301 | `301-win-start-crashpad-handler-by-inheriting-connection-data-to-it.diff` | `2d87606bb56bb00ed78ae17f334d7e65af11bcc0` | normal | win: Start crashpad_handler by inheriting connection data to it |
| 302 | `302-call-ncrypt-functions-directly.diff` | `6239919963057a88a3690d621f98a13e62e79dde` | normal | Call NCrypt functions directly. |
| 303 | `303-remove-wow-helper.diff` | `1812d0d777dbe2162e88f6a0a205c8b483008626` | normal | Remove wow_helper. |
| 304 | `304-chromoting-improve-directx-capturer-to-support-multiple-outputs.diff` | `2d618de25a1bc40fbc3726fefdd842761fab61cc` | normal | [Chromoting] Improve DirectX capturer to support multiple outputs |
| 305 | `305-reland-of-link-to-directwrite-directly-instead-of-calling.diff` | `99aa1722463f6eb9d3e39c9d3f9721cb4ddb7584` | normal | Reland of Link to DirectWrite directly, instead of calling LoadLibrary (patchset #1 id:1 of https://codereview.chromium.org/2127313002/ ) |
| 306 | `306-chrome-elf-new-nt-registry-api.diff` | `84fd669f74832ccab02fcbb8b96dc4ed58d11b43` | normal | [Chrome ELF] New NT registry API. |
| 307 | `307-vpx-thread-use-native-windows-cond-var-if-available.diff` | `8cc525e82b639932870e4666c524420ff2c8536a` | skip | vpx_thread: use native windows cond var if available |
| 308 | `308-merge-changes-from-libvpx-master-by-cherry-pick-2016-6-23-7-08.diff` | `2967bf355e1b8e3e89ab0e3cd5196ec930b97182` | skip | Merge changes from libvpx/master by cherry-pick |
| 309 | `309-base-implement-cpu-time-on-windows.diff` | `ee43805a66440d78d20310a9f822dffe87237855` | skip | [base] Implement CPU time on Windows. |
| 310 | `310-switch-windows-crypto-mutex-implementation-to-srwlock.diff` | `156edfe5361ad635c091265eb8035f2c310371d3` | skip | Switch Windows CRYPTO_MUTEX implementation to SRWLOCK. |
| 311 | `311-remove-user32-delay-imports-for-xp-more-gn-imports-match-gyp.diff` | `cc84b6cdb2ba06927c498632c86cb0c81e50e9ec` | normal | Remove user32 delay imports for XP, more GN imports match GYP. |
| 312 | `312-remove-windows-vista-xp-specific-code-from-net-cert-and-net-ssl.diff` | `274a3f4200baf362cdcaabf46f69b535995ba2eb` | normal | Remove Windows Vista/XP specific code from net/cert and net/ssl. |
| 313 | `313-remove-font-subpixel-positioning-flag.diff` | `b331622a5bd93461fbcbff715d4a7b874dd56d55` | normal | Remove font subpixel positioning flag |
| 314 | `314-make-power-create-set-clear-request-direct-calls.diff` | `4cc0ed088316197c71ad14eb29f17915c2a85fc2` | normal | Make Power(Create\|Set\|Clear)Request direct calls |
| 315 | `315-delete-gdi-font-rendering.diff` | `1acd6b6af8c9ef59fe7227faff4585310e5c2ec8` | normal | Delete GDI font rendering |
| 316 | `316-more-accurate-implementation-of-watched-thread-time-for-gpu.diff` | `f5173e2286a6735cdefeda91c9dc5359dc4b23af` | skip | More accurate implementation of watched thread time for Gpu Watchdog. |
| 317 | `317-replace-crypto-once-t-on-windows-with-init-once.diff` | `9dadc3b6e1c2d5e2e8a3b1188c905d5541a75df7` | skip | Replace CRYPTO_once_t on Windows with INIT_ONCE. |
| 318 | `318-bump-the-min-supported-os-version-in-the-installer.diff` | `0d7a972e9b8f1d8031fa9b59c1723abf2fe1c612` | normal | Bump the min-supported OS version in the installer. |
| 319 | `319-migrate-from-critical-section-to-srwlock.diff` | `7a8a904bfdf23bb8cacba471718bc09a0d9a3175` | normal | Migrate from CRITICAL_SECTION to SRWLOCK |
| 320 | `320-remove-xp-condition-variable-affordances.diff` | `f11a6c0284b264679e9a86d9c0a2624204bba793` | normal | Remove XP Condition Variable Affordances |
| 321 | `321-enable-default-dacl-lockdown-for-sandboxed-processes.diff` | `329ab2d697eb8b8968a5451728a75a8e1d85532a` | normal | Enable default DACL lockdown for sandboxed processes. |
| 322 | `322-cleanup-lfh-only-needs-to-be-enabled-on-xp-2003.diff` | `aa3cff336c91fbe2cd8cc6254736564d95c5b230` | skip | Cleanup: LFH only needs to be enabled on XP/2003 |
| 323 | `323-cleanup-remove-windows-xp-vista-version-checks-from-windows.diff` | `f9b843b964801440b50e74b072c70e7ecb0f1921` | skip | Cleanup/Remove Windows XP/Vista version checks from Windows sandbox code |
| 324 | `324-refactored-hwnd-message-handler-to-be-more-readable-changed-the.diff` | `840fc096207741050490badb7730f5a21b761fc4` | normal | Refactored hwnd_message_handler to be more readable. Changed the names of delegate booleans to make more sense. Removed version branches for unsupported versions of Windows. |
| 325 | `325-reland-bootstrap-mojo-ipc-independent-of-chrome-ipc.diff` | `e8b8da4b8f513b7ab03bb2e2eb9156bc828267a5` | normal | Reland: Bootstrap Mojo IPC independent of Chrome IPC |
| 326 | `326-zlib-remove-windows-xp-workaround-for-cpu-feature-detection.diff` | `18ad5f3a40ceab583961ca5dc064e01900514c57` | skip | zlib: Remove Windows XP workaround for CPU feature detection |
| 327 | `327-intercept-createthread-inside-renderer-and-proxy-out-to.diff` | `80958824392b9ea4ec1932f02e2bd98b814591ad` | normal | Intercept CreateThread inside renderer and proxy out to CreateRemoteThread in browser. |
| 328 | `328-remove-xp-specific-code-from-file-pre-reader-win-cc.diff` | `bb4fe7af38b6a9cee46b095e18810295d18e6523` | skip | Remove XP-specific code from file_pre_reader_win.cc. |
| 329 | `329-remove-windows-xp-support-code-in-localewin-cpp.diff` | `ac2e6192636293e1c08f757f2780f950450e2861` | skip | Remove Windows XP support code in LocaleWin.cpp. |
| 330 | `330-add-support-for-countresidentbytes-in-windows.diff` | `b39972df6e73b63050a982db7723b664c2afb729` | normal | Add support for CountResidentBytes in windows |
| 331 | `331-thread-use-native-windows-cond-var-if-available.diff` | `110ad5835ecd66995d0e7f66dca1b90dea595f5a` | skip | thread: use native windows cond var if available |
| 332 | `332-deprecation-message-for-xp-and-vista.diff` | `e89f8dfc6c46b79a391bfd6a0a8e0223eed01807` | skip | Deprecation message for XP and Vista |
| 333 | `333-win-support-x64-reading-x86-wow64.diff` | `bf556829d90992dfb777d8294f5c19e56527eaa2` | normal | win: support x64 reading x86 (wow64) |
| 334 | `334-rust01.diff` | `rust01` | skip |  |
| 335 | `335-rust02.diff` | `rust02` | skip |  |
