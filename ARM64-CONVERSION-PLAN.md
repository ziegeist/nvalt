# nvALT: Native Apple Silicon (arm64) Conversion Plan

> **Note for the executing agent:** This plan is self-contained and tool-agnostic. Follow the stages in order; each stage must end with a green build (command in Verification) and one git commit. Cited line numbers are accurate as of the state described in Prerequisites and will drift as edits land — locate by symbol/ID, use line numbers only as hints. Do NOT "fix" deprecation warnings (Carbon/FSRef, CC_MD5): they are expected and the symbols are verified present in the arm64 SDK.

## Prerequisites — required working-tree state

Verified on: Apple Silicon Mac, macOS 26 (Darwin 25.6), Xcode 26.6, repo at commit `4c6cf45` plus local changes.

1. **`SimperiumConfig.h` must exist** (git-ignored): `cp SimperiumConfig-example.h SimperiumConfig.h`. Without it, `SimplenoteSession.m` fails to compile. The placeholder API key means Simplenote sync is non-functional — expected.
2. **12 modified source files must be present** (uncommitted as of this writing — verify with `git status`; Stage 0 commits them). They fix implicit-function-declaration hard errors under modern clang plus one latent bug:
   - `SyncSessionController.m` — `#import <IOKit/pwr_mgt/IOPMLib.h>` (replaces commented-out IOMessage import)
   - `NSFileManager_NV.m` — `#include <sys/xattr.h>`
   - `NSData_transformations.m` — `#include <openssl/err.h>` + `ERR_error_string` → `ERR_error_string_n` (3-arg bug); both removed again in Stage 2
   - `WALController.m` — extern declaration of private CF function `CFHashBytes`
   - `NSString_CustomTruncation.m`, `PrefsWindowController.m`, `GlobalPrefs.m`, `NSString_NV.m` — `#include "BufferUtils.h"`
   - `NotationFileManager.m` — declaration of `volumeCapabilities` (defined `__private_extern__` in `FSExchangeObjectsCompat.c`)
   - `RBSplitView/RBSplitView.m`, `EmptyView.m` — forward declaration of `outletObjectAwoke` (declared in `AppController.h`)
   - `AppController.m` — `#import "NSString_CustomTruncation.h"` (for `ResetFontRelatedTableAttributes`)
3. **Known-good x86_64 build command** (works with all of the above in place):
   ```bash
   xcodebuild -project Notation.xcodeproj -target Notation -configuration ForBuilding \
     ARCHS=x86_64 ONLY_ACTIVE_ARCH=NO MACOSX_DEPLOYMENT_TARGET=10.13 \
     COPY_PHASE_STRIP=NO CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO build
   ```
   Output: `build/ForBuilding/nvALT.app`. (The `MACOSX_DEPLOYMENT_TARGET` and `COPY_PHASE_STRIP` overrides become unnecessary after Stages 1 and 3-4 respectively.)
4. Rosetta 2 is installed on the reference machine — used only to run the Stage-0 baseline binary and the old bundled `multimarkdown` during verification, never by the final app.

## Context

nvALT builds and links with Xcode 26.6 but only as **x86_64** (12 source fixes applied; runs under Rosetta 2). Goal: a **native arm64 app with no Rosetta dependency**. Exploration (3 thorough sweeps) established that the blockers are exactly: two Intel-only static libs (OpenSSL 1.0.2d `libcrypto.a`/`libssl.a` + vendored i386-configured headers in `library/openssl/`), two ancient Intel/PPC frameworks (`Sparkle.framework` 1.5b6, `AutoHyperlinks.framework`), one x86_64-only bundled helper binary (`multimarkdown`, the default preview engine), one arm64-ABI source incompatibility (`GlobalPrefs.m:113` raw variadic IMP call), and a handful of build settings. Everything else — including the heavy deprecated Carbon/FSRef usage (~159 refs, 30 files) and `RegisterEventHotKey` — is verified present in the arm64 SDK stubs and needs **no migration**. No arch-specific code issues exist (endian guards are correct; no asm/SSE).

**Decisions:** Sparkle → remove entirely (feeds dead, upstream dead, binary links a libcrypto dylib macOS no longer ships). Output → **arm64-only** (universal later is just an ARCHS change).

## Approach — 6 stages, each independently buildable

One git commit per stage. Stages 1–5 keep building x86_64 so every step is verifiable; Stage 6 flips the arch.

### Stage 0 — Baseline
Commit the 12 pending fixes on a branch. Build one known-good x86_64 app (current command) and set it aside — it's the reference for the encrypted-DB cross-compatibility test and multimarkdown output diffing. (Using Rosetta once for verification is fine; the shipped app won't depend on it.)

### Stage 1 — Build settings + arm64 ABI fix (still x86_64)
- `GlobalPrefs.m:113` — replace the raw IMP call with a cast call:
  `((void (*)(id, SEL, SEL, id))self->runCallbacksIMP)(self, @selector(notifyCallbacksForSelector:excludingSender:), selector, originalSender);`
  (LinkingEditor's IMPs only feed `method_setImplementation` — leave them.)
- `project.pbxproj`: `MACOSX_DEPLOYMENT_TARGET` → `11.0` (4 places: :2118, :2201, :2286, :2313); `ENABLE_STRICT_OBJC_MSGSEND` NO→YES (:2115, :2310 — proves the IMP fix at compile time); delete `SECTORDER_FLAGS` block (:2290-2295); delete `-pg`/`GENERATE_PROFILING_CODE` from Development (:2192, :2203, :2210 — already breaks x86_64 today); optionally drop `GCC_FAST_OBJC_DISPATCH` (:2154) and re-point `libz.dylib` absolute ref (:413) to `usr/lib/libz.tbd`, `sourceTree = SDKROOT`.
- `Info.plist`: delete `LSMinimumSystemVersionByArchitecture` dict (:174-178 — lists only x86_64).
- Expect a new wave of deprecation warnings at target 11.0 (Carbon/FSRef, CC_MD5 later) — warnings only, do not "fix" them.

### Stage 2 — OpenSSL → CommonCrypto/Foundation (still x86_64)
- `NSData_transformations.h`: remove `#include <openssl/evp.h>` (:11) and the two `…WithCipher:(EVP_CIPHER*)…` declarations — this un-poisons all 17 transitively-including TUs. Public surface becomes just `encryptAESDataWithKey:iv:` / `decryptAESDataWithKey:iv:`.
- `NSData_transformations.m`: collapse `encrypt/decryptDataWithCipher:` (:409-520) into one static helper using one-shot `CCCrypt(kCCEncrypt/kCCDecrypt, kCCAlgorithmAES, kCCOptionPKCS7Padding, key 32B, iv 16B, …)` (`<CommonCrypto/CommonCryptor.h>`) — byte-identical ciphertext to the EVP path (PKCS#7 both). Keep existing key/IV length validation; replace `ERR_error_string_n` (:508) with logging the `CCCryptorStatus`. Rewrite `-encodeBase64WithNewlines:` (:344-371) as `[self base64EncodedStringWithOptions: withNewlines ? (NSDataBase64Encoding64CharacterLineLength|NSDataBase64EncodingEndLineWithLineFeed) : 0]`. Delete dead `-MD5Digest` (:215-221) and the disabled `PKCS5_PBKDF2_HMAC_SHA1` `#else` branch (:174-181). Remove `<openssl/bio.h>`/`<openssl/err.h>` includes.
- `NSString_NV.m`: rewrite `-decodeBase64WithNewlines:` (:564-583) with `initWithBase64EncodedString:options:NSDataBase64DecodingIgnoreUnknownCharacters` (autoreleased — file is MRC). All three live base64 call sites pass `withNewlines:NO` (verified), so encode output is byte-exact.
- `NotationFileManager.m` (:115-132): `MD5_*` → `CC_MD5_CTX`/`CC_MD5_Init/Update/Final` (`<CommonCrypto/CommonDigest.h>`, `CC_LONG` casts) inside `#pragma clang diagnostic ignored "-Wdeprecated-declarations"`. **Must stay MD5** — persisted volume-UUID derivation; CC_MD5 is bit-identical.
- Keep `pbkdf2.c`, `hmacsha1.c`, `broken_md5.c`, `idea_ossl.c` untouched (OpenSSL-free, part of persisted crypto format).
- pbxproj: remove libcrypto/libssl entries (ID table below); delete `"$(PROJECT_DIR)/library/**"` from both `HEADER_SEARCH_PATHS` (:2193-2196, :2280-2283 — `library/` contains only openssl); delete stale `LIBRARY_SEARCH_PATHS = /usr/local/Cellar/openssl/1.0.2/lib/` (:2200, :2285). Then `git rm -r library/ libcrypto.a libssl.a`.

### Stage 3 — Remove Sparkle (still x86_64)
- `AppController.m`: delete import (:53), feed defines (:61-62), and the whole load-and-wire block (:352-378); in its place hide the now-dead menu items: `[sparkleUpdateItem setHidden:YES]; [[statBarMenu itemWithTag:902] setHidden:YES];`
- `AppController.h`: **no change** — keep the `sparkleUpdateItem` ivar (:85). Deleting it without editing all six localized `MainMenu.xib` outlet lines is a guaranteed `NSUnknownKeyException` launch crash; keeping it costs nothing. **Touch no xibs.**
- `Info.plist`: delete `SU*` keys (:228-233).
- pbxproj: remove Sparkle + dsa_pub.pem entries (ID table). `git rm -r Sparkle.framework dsa_pub.pem`.

### Stage 4 — AutoHyperlinks → NSDataDetector (still x86_64)
- `AttributedPlainText.m`: delete import (:23); rewrite `-addLinkAttributesForRange:` (:204-235) with a static `NSDataDetector` (`NSTextCheckingTypeLink`, created once, never released — MRC) using `enumerateMatchesInString:[self string] options:0 range:changedRange` — enumerating the full string with the range drops the old substring+offset math. Preserve the `/.file/` URL filter (:227-229) verbatim; keep the fall-through to `_addDoubleBracketedNVLinkAttributesForRange:` (:235).
- pbxproj: remove AutoHyperlinks entries (ID table). `git rm -r AutoHyperlinks.framework`. The now-empty framework-embed CopyFiles phase stays (harmless no-op; removing phases requires editing the target's buildPhases list — don't).
- From here the app itself links cleanly as arm64; preview still needs Stage 5.

### Stage 5 — arm64 multimarkdown
- Bundled binary is MMD 4.7.1, x86_64-only; the app passes it **zero CLI args**, stdin→stdout (`NSString_MultiMarkdown.m:94-119`) — so MMD-6 flag churn is irrelevant. Clone `fletcher/MultiMarkdown-6` outside the repo, `cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_DEPLOYMENT_TARGET=11.0 && cmake --build build` (arm64 on this host).
- Before swapping: pipe fixtures (plain paragraph, headings/links, `Title: foo` metadata note) through old (`arch -x86_64 ./multimarkdown`) and new; both should emit snippets for non-metadata input. Escape hatch if MMD-6 output shape differs: add `@"-s"` to the args array — one line.
- Overwrite the checked-in `multimarkdown` with the arm64 binary. **No pbxproj change** — existing Resources CopyFiles entry with CodeSignOnCopy handles it.

### Stage 6 — arm64 build + full verification
```bash
xcodebuild -project Notation.xcodeproj -target Notation -configuration ForBuilding \
  ARCHS=arm64 ONLY_ACTIVE_ARCH=NO CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO build
```
(No `MACOSX_DEPLOYMENT_TARGET` / `COPY_PHASE_STRIP` overrides needed anymore — the PPC-strip problem died with the frameworks.) If the bundle comes out unsigned, `codesign --force --deep -s - nvALT.app` — arm64 macOS refuses unsigned code; ad-hoc suffices locally.

## pbxproj removal mechanics (Stages 2-4)

objectVersion 51 ASCII plist — edit by **object ID, never line number**. Each artifact has up to 4 entries: PBXBuildFile line(s), build-phase `files` list line(s), PBXFileReference, PBXGroup child. After each artifact: `grep -c '<IDs>' project.pbxproj` → 0; after each stage: `plutil -lint` + `xcodebuild -list` both pass.

| Artifact | PBXBuildFile ID(s) | PBXFileReference ID |
|---|---|---|
| libcrypto.a | `5C367EE91DA2C06F0043C8EC` | `5C367EE81DA2C06F0043C8EC` |
| libssl.a | `5C367F3D1DA2C2B20043C8EC` | `5C367F3C1DA2C2B20043C8EC` |
| Sparkle.framework | `5C8BCF6A1DA25C810036FA7E` (link), `213623FC0B92AA6E008C0830` (embed) | `213623E50B92AA4E008C0830` |
| AutoHyperlinks.framework | `93365DDF1D9AD651005A230B` (link), `93365DE01D9AD6AA005A230B` (embed) | `93365DDE1D9AD651005A230B` |
| dsa_pub.pem | `5CF96DA9132EA29D0079B3FD` (resources) | `5C49E553131C72FD00696B68` |
| multimarkdown — KEEP | `93365DE11D9AD97B005A230B` | `9335C40C148EC7AC009CE623` |

## Risk register

1. **Encrypted-DB compatibility** (high impact / low likelihood): key derivation untouched; CCCrypt AES-256-CBC+PKCS#7 is bit-identical. Test both directions vs the Stage-0 binary (see verification), including note sizes at exact 16-byte multiples (padding edge).
2. **Base64**: all live callers use no-newline mode → byte-exact encode; decode strictly more lenient. Nuance only in dead `withNewlines:YES` wrappers.
3. **NSDataDetector drift**: may link more (bare domains, mailto) and may drop exotic schemes AutoHyperlinks accepted. Smoke-test `http://`, `www.`, bare domain, `mailto:`, `nv://find/foo`; if `nv://` linking regresses and matters, add a tiny supplemental regex pass — don't resurrect the framework.
4. **pbxproj corruption**: ID-grep-to-zero + plutil/xcodebuild-list gates, one commit per stage.
5. **MD5 volume UUID**: persisted — must remain MD5, never "modernize" to SHA.

## Verification

- Per stage (1-5): x86_64 build succeeds (`ARCHS=x86_64 ONLY_ACTIVE_ARCH=NO CODE_SIGN_IDENTITY="-" CODE_SIGNING_REQUIRED=NO`, no deployment-target override after Stage 1); pbxproj lint gates.
- Stage 6 binary checks: `lipo -info` on `nvALT.app/Contents/MacOS/nvALT` → `arm64`; same for `Contents/Resources/multimarkdown`; `otool -L` shows no libcrypto/Sparkle/AutoHyperlinks; `codesign -dv` valid; `grep -rni 'openssl\|sparkle\|autohyperlinks' --include='*.[hm]' .` → empty.
- Native launch: run the app, confirm Activity Monitor shows Kind = "Apple"; no exceptions in Console.
- Functional smoke (arm64): create/search/delete note + relaunch persistence; Markdown preview (default MMD engine) + one `Title:`-metadata note; URL auto-link matrix (risk 3) incl. `/.file/` exclusion; `nv://` URL import (exercises new base64 decode); encrypted-DB cross-round-trip both directions vs Stage-0 x86_64 binary (Rosetta used once, for verification only); "Check for Updates…" absent from app + status-bar menus.

## Critical files

`NSData_transformations.h/.m`, `NSString_NV.m`, `NotationFileManager.m` (crypto/base64) · `AppController.m` (Sparkle excision; header untouched) · `AttributedPlainText.m` (NSDataDetector) · `GlobalPrefs.m:113` (IMP cast) · `Notation.xcodeproj/project.pbxproj` + `Info.plist` (settings/refs) · `multimarkdown` (replaced binary). Reused as-is: `pbkdf2.c`, `hmacsha1.c`, `broken_md5.c`, `idea_ossl.c`, existing CopyFiles phases.
