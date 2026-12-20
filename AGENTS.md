# AGENTS.md

## Scope

This is a WebdriverIO starter for Android app tests. The checked-in path is
WebdriverIO + Appium/UiAutomator2 + Mocha with TypeScript. The Android emulator
workflow is the CI reference. Do not claim support for iOS, Cucumber, real
devices, or parallel device sessions without a matching configuration and run.

## Where to look first

| If the change touches… | Read… |
| --- | --- |
| Runner, device, APK, lifecycle, or reporters | [wdio.conf.ts](wdio.conf.ts) and the [Android workflow](.github/workflows/android-emulator.yml) |
| Commands and dependencies | [package.json](package.json), [the lockfile](package-lock.json), and the Node version in the Android workflow |
| Test cases, selectors, or inputs | [The login spec](test/specs/test.e2e.ts), [page objects](test/pageobjects/), [fixtures](test/data/), and [fixture types](test/types/data.ts) |

For a docs change, verify every command, path, capability, and report claim
against those files. If the README and config disagree, call out the mismatch;
do not make the code match an unverified example.

## Editing tests

- Keep locators and screen interactions in page objects; keep assertions about
  the user-visible outcome in specs. Confirm new locators against the demo app
  or captured element data. Prefer a stable accessibility ID or resource ID;
  keep a working XPath if there is no verified replacement.
- Await device commands and use retrying WebdriverIO assertions for observable
  state. Use `browser.waitUntil` only for a concrete condition not covered by a
  matcher. Do not hide a failure with a fixed delay, longer timeout, retry, or
  weaker assertion.
- Keep the JSON/CSV cases independently named and preserve the existing per-test
  app relaunch unless changing that lifecycle is the point of the task.
- Use synthetic demo data only. Do not commit real credentials, APKs, generated
  reports, or screenshots containing secrets. Do not target production apps
  or external device farms from this repo without explicit authorization.

## Verification

- Use the repo's locked dependencies: `npm ci` on the Node version supported by
  the lockfile and used by CI. Do not add dependencies to make a docs example work.
- For Android setup, use `adb devices -l` to check the intended emulator and
  make sure the exact APK named in `wdio.conf.ts` exists. Use the APK download
  in the Android workflow rather than guessing from the latest release.
- When Android is available, run the affected spec first:
  `npm run wdio -- --spec ./test/specs/test.e2e.ts`. Use `npm run wdio` for the full suite and
  inspect the JUnit/Allure results if a run fails.
- Without the emulator or APK, verify only checks that can run and report
  Android E2E as **not run**. A CLI help command or a passing docs check is
  not a passing test suite.

Keep changes scoped. In the PR, list the exact checks and their outcomes, and
call out the platform or behavior you did not verify.
