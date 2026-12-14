# Chess 50 — engine corresponding-source set

Prepared 15 December 2026 for the permanent-package Google Play Internal Testing candidate, application source checkpoint 7153a57. Package identity: com.jraestudio.chess50. No release APK/AAB or Play version has been produced for this source set. Final version code/name and delivered-payload comparison must be recorded in RELEASE-MANIFEST.json before distribution.

## Downloads and provenance

| Archive | Engine/source revision | Covers |
| --- | --- | --- |
| stockfish-lite-native-arm64.zip | nmrugg/stockfish.js 0d5dd7944f88c817c07a26bc4fb1905d5f9c46d6 | Stockfish 19 Lite ARM64 baseline and DotProd executables, native startup patch, network, compiler wrapper and build/installation instructions |
| stockfish-js-19.0.1-lite-single.zip | Same pinned Stockfish.js v19.0.1 source | Unmodified single-threaded Lite JavaScript/WASM hint engine, exact network and build inputs |
| berserk-14-native-arm64.zip | jhonnold/berserk 8ae895a6151695be4a50d4fb65b0c131659c513a | Berserk 14 ARM64 scalar executable, exact embedded network, Pyrrhic source, compiler wrapper and build/installation instructions |

SHA256SUMS.txt identifies the source archives. ENGINE-BINARIES.sha256 identifies the accepted executable/worker/network bytes to which this source set corresponds; filenames are application payload paths, not binary downloads. The original source archives are unchanged from the previously prepared source set. A later application version may reuse this source set only if its covered payloads remain identical and that version is explicitly recorded.

## Building the engines

Extract each ZIP separately into a fresh directory without spaces. Start with its README-BUILD.md and internal SHA256SUMS. Do not overlay the native and browser Stockfish archives.

- **Native Stockfish:** Windows Android NDK r30 (30.0.16248370), MSYS/Git Bash, GNU Make 4.4.1 and patch. Set ANDROID_NDK_ROOT to the installed NDK's MSYS-style path; run bash build-android.sh. Both aarch64-linux-android29 variants use LITE_NET=yes, NO_SYZYGY=yes, lto=no and 16 KiB linker alignment. The included patch changes uci.loop() to uci->loop(); the version label is 19 Lite Native. Outputs and their application filenames are listed in README-BUILD.md. The patch and dated modification notice are included.
- **Browser Stockfish.js:** Node/npm, GNU Make and activated Emscripten 6.0.9. In engine/, install the declared terser 5.51.2 build dependency as directed, then run npm run build-single-lite (node build.js --single-threaded --lite -f). The included network is the exact Lite build input. Serve the matching generated JavaScript and WASM together.
- **Berserk:** Windows NDK r30, MSYS/Git Bash and GNU Make 4.4.1. Set ANDROID_NDK_ROOT; run bash build-android.sh. The build uses API 29, ARCH=arm64, ARM64=-march=armv8-a, PIE, scalar evaluation and 16 KiB linker alignment. No local engine-source modification is applied.

The build tools are general-purpose prerequisites, not bundled proprietary Chess 50 tools. No engine rebuild was performed during preparation, and byte-for-byte rebuild reproducibility is not claimed. Use the recorded accepted hashes to identify distributed executables, not as a claim that every toolchain reproduces those hashes.

## Installation and notices

Native engines are standalone PIE processes, despite their .so packaging names. Android packages them in lib/arm64-v8a with native extraction enabled (useLegacyPackaging=true) and preserves bytes with keepDebugSymbols. The app launches them from nativeLibraryDir using UCI stdin/stdout. Each ZIP describes standalone ARM64 shell installation. Use DotProd only on a supporting CPU. General standalone instructions do not assert that a modified engine can be installed into the signed Chess 50 app.

Stockfish and Berserk engine source is GPL-3.0-or-later. Retain original copyright notices, AUTHORS, GPL text and modification notices. Stockfish.js non-engine code has the bundled MIT notice; the Stockfish Lite network is CC0 1.0. Berserk includes its official GPL release network and Pyrrhic's MIT notice. incbin and Android NDK notices are retained. notices/ also contains Arasan and Fathom MIT notices; Arasan 26.0 and its separate network have no MIT corresponding-source publication requirement and no Arasan source archive is included.

Individual file licenses control. No additional restriction is imposed on recipients' rights in covered components. These downloads do not grant rights in independent Chess 50 application code, calibration research or original artwork, and those materials are not included. Whether further application/integration material is legally required is a separate review question; this source set alone is not legal clearance for distribution.
