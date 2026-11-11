# Self-refresh bundle ID fix

## Problem

When SideStore refreshes itself, `FetchProvisioningProfilesOperation` looks up the
installed app by `customBundleIdentifier` and `resignedBundleIdentifier`.

A normal install can have:

- `bundleIdentifier = com.example.SideStore`
- `customBundleIdentifier = nil`
- `resignedBundleIdentifier = TEAMID.com.example.SideStore`

The lookup misses that record and falls back to constructing a new bundle ID,
which appends the team identifier again:

```text
com.example.SideStore.TEAMID
```

The generated ID does not match the installed app, so self-refresh does not
renew the profile for the app that is actually running.

## Fix

`getPreferredBundleID(for:team:)` now:

1. Matches `InstalledApp.bundleIdentifier` as a fallback.
2. Prefers, in order:
   - `customBundleIdentifier`
   - `resignedBundleIdentifier`
   - active records
   - most recently refreshed records
3. Reuses `InstalledExtension.resignedBundleIdentifier` for app extensions so
   refresh does not register a duplicate App ID for the same extension.

The team check still requires the installed resigned ID to contain the current
team identifier.

## Expected log

Before:

```text
[FetchProvisioningProfiles] Constructed mangled bundleID: com.example.SideStore.TEAMID
```

After:

```text
[FetchProvisioningProfiles] Using preferredBundleID: TEAMID.com.example.SideStore
```

## Verification

Tested with a real device and a self-signed SideStore build:

- The existing bundle ID was preserved after overwrite installation.
- Login state and signing certificate were preserved.
- SideStore self-refresh returned `success`.
- The refresh log used `Using preferredBundleID`.
- The incorrect `Constructed mangled bundleID` line no longer appeared.

Build and package:

```bash
xcodebuild archive \
  -project AltStore.xcodeproj \
  -scheme SideStore \
  -sdk iphoneos \
  -configuration Release \
  CODE_SIGNING_REQUIRED=NO \
  AD_HOC_CODE_SIGNING_ALLOWED=YES \
  CODE_SIGNING_ALLOWED=NO \
  DEVELOPMENT_TEAM=XXXXXXXXXX \
  ORG_IDENTIFIER=com.SideStore \
  -archivePath ./SideStore

make fakesign
make ipa
```
