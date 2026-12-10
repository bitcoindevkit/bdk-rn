# Running the Test Suite (Android)

The `tests/` directory contains a standalone test app that uses the library as a tarball dependency (similar to how end-users would consume it). This app is **not** part of the workspace and is completely decoupled from the library development.

You can use the following workflow to run the tests locally on an Android emulator, or to develop features on the library by first making changes to the local `bdk-ffi` repository and then running through the workflow with new/modified tests.

## Prerequisites

Before you start, you need:

- The library build prerequisites, with the submodule patches applied (see [Build](build.md)).
- An Android emulator or device that is already running (`adb devices` should list it).
- JDK 17 for the Gradle build (this is what CI uses). JDK 24 and newer fail at `:bdk-rn:configureCMakeRelWithDebInfo`, with only a `WARNING: A restricted method in java.lang.System has been called` message. If your default JDK is newer, point `JAVA_HOME` at a JDK 17 before running the tests.
- An Esplora regtest server reachable from the emulator at `http://10.0.2.2:3002` (port 3002 on your machine), for the background sync tests.

## Running the Tests

```shell
# From the repo root: build the library and create bdk-rn-<version>.tgz
just build-tarball-android

# Then run the tests
cd tests
just test
```

`just test` does the rest on its own:

1. Reinstalls the tarball and the test app's JS dependencies with pnpm.
2. Builds a release APK with the JS bundle inside, so no Metro server is needed, and installs it on the emulator.
3. Launches the app and collects its output into `tests/tests.log`.
4. Prints the results, and exits with a non-zero status if any test fails.

The test app installs the tarball named in `tests/package.json` (currently `file:../bdk-rn-1.2.0-dev.tgz`), so update that line when the library version changes.

It doesn't rebuild the tarball. Run `just build-tarball-android` again whenever you change `bdk-ffi` or the library code. To build for the emulator's ABI only, pass it, e.g. `just build-tarball-android arm64-v8a` on an Apple Silicon Mac.

## Test Development Workflow

1. Make changes to `bdk-ffi` or the library code.
2. From the repo root, rebuild the tarball: `just build-tarball-android`.
3. Add or modify tests in `tests/tests/`.
4. Run the tests: `cd tests && just test`.
