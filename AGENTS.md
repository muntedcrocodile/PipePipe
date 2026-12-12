# Project instructions

## Device validation

A debug build tested successfully on the connected physical Android device is sufficient to validate app behavior. Do not require a separate optimized/release APK device-test pass before committing, merging, or releasing the same changes. Optimized release builds must still compile successfully and be signed for distribution.

Use the installed android-adb skill and ForkKeeper's exclusive renewable lease for every phone operation.

## Upstream syncs and releases

When syncing the fork with upstream, push the result to `main` on both forks (with `--force-with-lease` if the history was rewritten) as soon as the build and tests pass, unless they find a major issue. This publishes the signed release that the owner installs through Obtainium. Do not stop to ask before publishing.
