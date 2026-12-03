# nodejs-mobile patch inventory

This repository is Node.js for Mobile Apps built on the upstream Node.js tree.
This file lists the adaptations that are applied on top of a pristine Node.js
release, so a future Node upgrade has a checklist instead of archaeology.

Current line: **Node.js 24.23.0** (`update-v24.23.0`).
Baseline for the diff below: the official `node-v24.23.0` source tarball.
79 files differ after ignoring line endings (two are whitespace-only;
`README.md` is replaced wholesale, see mobile-only files). Regenerate the list
with:

```sh
git archive HEAD | tar -x -C /tmp/export
diff -rq --strip-trailing-cr /tmp/node-v24.23.0 /tmp/export | grep '^Files '
```

## Build system (required for any mobile target)

| File | Change |
| --- | --- |
| `common.gypi` | Add `ios` platform branches (deployment target 14.0, host tools use the macOS SDK), fix `-m32`/`-m64` conditions for cross builds (nodejs/node#57748). |
| `node.gyp` | iOS static-library snapshot stub handling, skip `cctest` for Android shared builds, add `ios` to js2c / large-code-pages OS lists. |
| `node.gypi` | Link `CoreFoundation`/`Security` on iOS, restrict `openssl-cli` to non-mobile targets, define `NODE_MOBILE` for Android/iOS. |
| `configure.py` | Add `--ios-simulator`, map `--dest-os=ios` to GYP `OS=ios`. |
| `android_configure.py` | Export host `CC`/`CXX`, set `android_ndk_sysroot`, configure with `--with-intl=none --shared`. |
| `tools/gyp/pylib/gyp/generator/make.py` | Teach the make generator about the `ios` flavor (upstream only knows `mac`). |
| `tools/gyp/pylib/gyp/generator/ninja.py` | Same, plus host/target object-dir separation via `$|OBJ`. |
| `tools/gyp/pylib/gyp/common.py` | Accept `ios` where `mac` toolchain handling is required. |
| `tools/gyp/pylib/gyp/xcode_emulation.py` | Always expand Xcode settings when cross-compiling from x64 macOS to iOS. |
| `tools/v8_gypfiles/v8.gyp` | Mobile host/target settings for V8 targets. |
| `tools/v8_gypfiles/toolchain.gypi` | iOS host architecture fallback (x86_64 host for arm64 target). |

## Dependencies (`deps/`)

| File | Change |
| --- | --- |
| `deps/uv/uv.gyp` | Android host toolset sources, `_LARGEFILE_SOURCE` for 32-bit/API<24 Android. |
| `deps/uv/src/unix/fs.c` | Guard `copy_file_range` where large offsets are unavailable (32-bit Android). |
| `deps/zlib/zlib.gyp` | Include NDK `cpufeatures` headers on Android (`android_ndk_path`). |
| `deps/openssl/openssl_no_asm.gypi` | Reuse the no-assembly settings for android. |
| `deps/cares/config/android/ares_config.h` | `getservby*_r` guards for Android. |
| `deps/cares/config/darwin/ares_config.h` | Whitespace-only drift (kept for diff stability). |
| `deps/v8/src/trap-handler/trap-handler.h` | Disable the V8 trap handler everywhere on mobile. |
| `deps/v8/src/trap-handler/handler-inside-posix.cc` | Follow-up guards for the disabled trap handler. |
| `deps/v8/src/trap-handler/handler-outside.cc` | Same. |
| `deps/v8/src/base/platform/platform-posix.cc` | iOS arm64 16KB page-size rounding. |
| `deps/v8/src/heap/base/asm/x64/push_registers_asm.cc` | Guard by `V8_TARGET_ARCH_ARM`. |

## Runtime sources (`src/`, `lib/`)

| File | Change |
| --- | --- |
| `src/node.cc` | Skip `tcsetattr` on iOS devices. |
| `src/node_credentials.cc` | Android uses `getgrnam`/`getpwuid` instead of the `_r` variants. |
| `src/node_env_var.cc` | Skip env vars that enumerate but cannot be resolved when cloning (`KVStore::Clone`); bionic strips e.g. `LD_PRELOAD`. Ported from the digidem/fogtape patch series. |
| `src/node_internals.h` | Adjust POSIX API guards for Android API < 21. |
| `src/node_metadata.h` | Add `NODE_VERSIONS_KEY_MOBILE`. |
| `src/node_metadata.cc` | Populate `process.versions.mobile` from `node_mobile_version.h`. |
| `src/crypto/crypto_context.cc` | iOS uses the reduced trust evaluation path (macOS-only APIs guarded). |
| `src/debug_utils.cc` | Split Android logcat output at 1023 bytes. |
| `lib/internal/modules/cjs/loader.js` | Read `NODE_PATH` directly; `safeGetenv` is unavailable on mobile. |
| `src/node_mobile_version.h` | Mobile version stamp; **must be bumped with every Node upgrade**. |

## Tests and status files

- `test/common/index.js`, `test/common/index.mjs` — export `isAndroid` / `isIOS`.
- `test/parallel/parallel.status`, `test/sequential/sequential.status` — Android
  and iOS SKIP sections.
- `test/message/message.status`, `test/message/testcfg.py` — mobile message-test
  adaptation.
- About 45 `test/parallel/*` and `test/sequential/*` files carry `isAndroid` /
  `isIOS` guards or relaxed expectations; see the appendix for the full list.
- `test/parallel/test-mobile-worker-env-clone.js` — regression test for the
  env-clone fix above (new file, not upstream).

## Mobile-only files (no upstream counterpart)

| Path | Purpose |
| --- | --- |
| `android-configure` | Android configure entry point. |
| `android-patches/` | Build-time patches (see constraints below). |
| `tools/android_build.sh` | Builds and copies `libnode.so` per ABI. |
| `tools/copy_libnode_headers.sh` | Stages headers for the mobile SDK layout. |
| `tools/ios_framework_prepare.sh` | Builds and packages `NodeMobile.xcframework`. |
| `tools/ios-framework/` | Xcode project and Objective-C++ wrapper for iOS. |
| `tools/mobile-test/` | Android/iOS device test bundles and helper scripts. |
| `doc_mobile/` | Mobile-specific documentation, changelog, releasing notes. |
| `.github/workflows/build-mobile.yml` | Android (3 ABIs) and iOS CI builds. |
| `README.md` | Moved to the mobile project description. |

## Upgrade procedure

1. Fetch the pristine upstream tree for the target version.
2. Three-way merge Node-owned files: base = previous pristine tree, ours = this
   branch, theirs = new pristine tree. Leave repository-only files untouched.
3. Resolve conflicts file by file. Normalize CRLF before merging; some historical
   blobs carry CRLF and produce whole-file conflicts otherwise.
4. Verify: version macros, GYP files parse (`ast.literal_eval`), Python/JS syntax,
   `android-patches` behavior, and the 16KB flag placement (see below).
5. Bump `src/node_mobile_version.h` and add a `doc_mobile/CHANGELOG.md` entry.
6. Build all four targets in CI before release; the device suites under
   `tools/mobile-test/` remain the runtime gate.

## Known constraints

- **16KB page size**: the linker flag belongs on the Android `Build` step only.
  Workflow-level `LDFLAGS` leaks into the make-based iOS jobs.
- `android-patches/trap-handler.h.patch` no longer applies to 24.x because
  `trap-handler.h` is edited directly; `android_configure.py` tolerates the
  failure (`patch -f`, exit code ignored). A failed dry-run is expected.
- The polywasm WebAssembly polyfill used by fogtape is specific to their
  trimmed "lite" runtime and is intentionally not included here.
- `deps/base64` is not part of the 24.x tarball; older leftovers were removed.

## Reference

Methodology and patch series: `fogtape/nodejs-mobile` (recipe branch) and
`digidem/nodejs-mobile`. Their "recipe + expected tree hash + CI replay" model
is the suggested direction for future upgrades.

## Appendix: files differing from node-v24.23.0

```
android_configure.py
common.gypi
configure.py
deps/cares/config/android/ares_config.h
deps/cares/config/darwin/ares_config.h
deps/nghttp2/lib/Makefile.msvc
deps/openssl/openssl_no_asm.gypi
deps/uv/src/unix/fs.c
deps/uv/uv.gyp
deps/v8/src/base/platform/platform-posix.cc
deps/v8/src/heap/base/asm/x64/push_registers_asm.cc
deps/v8/src/trap-handler/handler-inside-posix.cc
deps/v8/src/trap-handler/handler-outside.cc
deps/v8/src/trap-handler/trap-handler.h
deps/zlib/zlib.gyp
doc/api/os.md
lib/internal/modules/cjs/loader.js
node.gyp
node.gypi
src/crypto/crypto_context.cc
src/debug_utils.cc
src/node.cc
src/node_credentials.cc
src/node_env_var.cc
src/node_internals.h
src/node_metadata.cc
src/node_metadata.h
test/common/index.js
test/common/index.mjs
test/fixtures/keys/dns-cert1.cnf
test/message/message.status
test/message/testcfg.py
test/parallel/parallel.status
test/parallel/test-aborted-util.js
test/parallel/test-assert-deep.js
test/parallel/test-assert.js
test/parallel/test-dgram-bind-fd.js
test/parallel/test-dgram-membership.js
test/parallel/test-dgram-socket-buffer-size.js
test/parallel/test-fs-copyfile.js
test/parallel/test-fs-lchmod.js
test/parallel/test-fs-mkdir.js
test/parallel/test-fs-open-flags.js
test/parallel/test-fs-promises.js
test/parallel/test-fs-read-file-sync-hostname.js
test/parallel/test-fs-readdir-stack-overflow.js
test/parallel/test-fs-readdir-ucs2.js
test/parallel/test-fs-realpath-native.js
test/parallel/test-fs-realpath.js
test/parallel/test-fs-rmdir-recursive.js
test/parallel/test-fs-stat.js
test/parallel/test-fs-watch.js
test/parallel/test-fs-watchfile.js
test/parallel/test-http-response-setheaders.js
test/parallel/test-http2-respond-file-error-dir.js
test/parallel/test-net-connect-options-fd.js
test/parallel/test-os.js
test/parallel/test-parse-args.mjs
test/parallel/test-process-constants-noatime.js
test/parallel/test-process-dlopen-error-message-crash.js
test/parallel/test-process-getactiveresources-track-active-requests.js
test/parallel/test-process-getactiveresources.js
test/parallel/test-process-versions.js
test/parallel/test-repl-options.js
test/parallel/test-runner-concurrency.js
test/parallel/test-signal-handler.js
test/parallel/test-watch-mode-files_watcher.mjs
test/sequential/sequential.status
test/sequential/test-async-wrap-getasyncid.js
test/sequential/test-fs-watch.js
test/sequential/test-gc-http-client-onerror.js
tools/gyp/pylib/gyp/common.py
tools/gyp/pylib/gyp/generator/make.py
tools/gyp/pylib/gyp/generator/ninja.py
tools/gyp/pylib/gyp/xcode_emulation.py
tools/test.py
tools/v8_gypfiles/toolchain.gypi
tools/v8_gypfiles/v8.gyp
```

Note: `README.md` also differs because it is replaced wholesale by the mobile
project description; it is listed under mobile-only files above.
