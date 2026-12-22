---
name: ios-build-and-test
description: Build, test, launch and screenshot an iOS app on a Mac with Xcode. Use when a task asks to compile an Xcode project or Swift package for iOS, run unit or UI tests on an iOS Simulator, reproduce a crash, check a screen visually, or attach Simulator screenshots and test results to a pull request. Works on a local Mac or a hosted Mac such as a Macswarm Pod.
license: MIT
compatibility: macOS with Xcode and at least one iOS Simulator runtime
---

# Build and test iOS on a Mac

You are on macOS with Xcode installed. Prove changes on a Simulator before you call a task done: a green build is not a passing test, and a passing test is not a screen anyone has looked at.

## 1. Check the machine

```bash
sw_vers -productVersion
xcodebuild -version
xcrun simctl list runtimes available
```

If `xcodebuild` is missing, stop and report it. Do not install Xcode yourself.

If a MobileBuildMCP (formerly XcodeBuildMCP) server is connected, you may use its build, test, launch and screenshot tools instead of the commands below. The steps and the evidence you collect stay the same.

## 2. Find the project, scheme and destination

```bash
ls *.xcworkspace *.xcodeproj Package.swift 2>/dev/null
xcodebuild -list -json                 # add -workspace X.xcworkspace or -project X.xcodeproj
xcrun simctl list devices available --json
```

- Prefer the `.xcworkspace` when one exists (CocoaPods and multi-project setups need it).
- For a standalone Swift package (`Package.swift` with no `.xcworkspace` or `.xcodeproj`), leave `CONTAINER` empty (`CONTAINER=""`) and run `xcodebuild` from the package directory without `-workspace` or `-project`.
- Use the scheme named in the repository's `AGENTS.md` or `CLAUDE.md`. If none is named and there is more than one app scheme, ask before guessing.
- Pick a Simulator by UDID, not by name, so the command does not depend on which device models are installed. Prefer one that is already `Booted`.

Store the choices once for the session. Use one `CONTAINER` value for every `xcodebuild` call: either `-workspace` or `-project`, not both. For a standalone Swift package, use an empty `CONTAINER`.

```bash
CONTAINER="-workspace App.xcworkspace"   # or CONTAINER="-project App.xcodeproj", or CONTAINER="" for Package.swift only
SCHEME="App"
UDID="<udid from simctl>"
DEST="platform=iOS Simulator,id=$UDID"
```

## 3. Build

```bash
xcodebuild $CONTAINER -scheme "$SCHEME" -destination "$DEST" \
  -derivedDataPath .build/DerivedData build 2>&1 | tail -n 80
```

Read the first `error:` line, not the last one. Fix the cause and rebuild. Never commit with a failing build.

On a shared Mac, builds may queue behind other agents. Keep working on something that does not need the compiler while you wait; do not start a second build of the same scheme.

## 4. Test

```bash
xcodebuild $CONTAINER -scheme "$SCHEME" -destination "$DEST" \
  -derivedDataPath .build/DerivedData \
  -resultBundlePath .build/Results.xcresult test 2>&1 | tail -n 80
```

Read the test summary from the result bundle:

```bash
# Xcode 16 and later:
xcrun xcresulttool get test-results summary --path .build/Results.xcresult
# Xcode 15 and earlier (get test-results is unavailable):
xcrun xcresulttool get object --path .build/Results.xcresult --format json
```

- Run only the affected tests first with `-only-testing:Target/Class/testName`, then the full suite before you open a PR.
- When a test fails, quote the failing test name and its assertion message in your report.
- Delete `.build/Results.xcresult` before rerunning; `xcodebuild` refuses to overwrite it.

## 5. Launch and look

Skip this step when building or testing a Swift package or library target that produces no `.app` bundle.

```bash
xcrun simctl boot "$UDID" 2>/dev/null || true
APP=$(find .build/DerivedData/Build/Products -name "*.app" -path "*iphonesimulator*" | head -n 1)
BUNDLE_ID=$(/usr/libexec/PlistBuddy -c 'Print CFBundleIdentifier' "$APP/Info.plist")
EXEC_NAME=$(xcodebuild $CONTAINER -scheme "$SCHEME" -destination "$DEST" \
  -derivedDataPath .build/DerivedData -showBuildSettings 2>/dev/null \
  | awk -F' = ' '/^[[:space:]]*EXECUTABLE_NAME = /{print $2; exit}')
# Fallback if build settings omit it:
[ -n "$EXEC_NAME" ] || EXEC_NAME=$(/usr/libexec/PlistBuddy -c 'Print CFBundleExecutable' "$APP/Info.plist")
xcrun simctl install "$UDID" "$APP"
xcrun simctl launch --console-pty "$UDID" "$BUNDLE_ID" &
LAUNCH_PID=$!
sleep 5
mkdir -p .build/screens
xcrun simctl io "$UDID" screenshot ".build/screens/01-launch.png"
kill "$LAUNCH_PID" 2>/dev/null || true
wait "$LAUNCH_PID" 2>/dev/null || true
```

- Take one screenshot per screen you changed, numbered in the order a user reaches them.
- For crashes, collect the log with the app process name, not the scheme name: `xcrun simctl spawn "$UDID" log show --last 5m --predicate "process == \"$EXEC_NAME\""`.
- Reset state between runs with `xcrun simctl uninstall "$UDID" "$BUNDLE_ID"` rather than erasing the device, which other agents may be using.

## 6. Report

Your final message and the PR description include:

1. The scheme, the Simulator (model and iOS version) and the Xcode version.
2. Build result, and test totals from the `xcresulttool` summary.
3. The screenshots, attached or committed under a path the reviewer can open.
4. Anything you could not verify, stated plainly.

Do not commit `.build/`. Add it to `.gitignore` if it is missing.
