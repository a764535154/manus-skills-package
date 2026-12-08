# Expo Mobile template README

Managed Mobile is the fixed Cloud Expo Router / React Native / TypeScript / NativeWind starter
with Express/tRPC and Drizzle. Plain-local Mobile, chosen through Work Locally before switching
or initializing, is outside these fixed-starter restrictions.

## Product inputs and runtime

Use `applicationKind: mobile_app`. Mobile accepts no `features`, framework, template, scaffold,
platform or port choices; managed server and database are enabled. Revision 1 installs:

```json
{"runtime":{"port":8081,"endpoints":[{"name":"api","port":3000}]},"preview":{"device":{"connect":"exps://{host:primary}","openWith":{"name":"Expo Go","ios":"https://apps.apple.com/app/id982107779","android":"https://play.google.com/store/apps/details?id=host.exp.exponent"}}}}
```

These Mobile values are fixed even though the generic Runtime schema supports other values.
Mobile's canonical repository must remain Manus-managed; native builds do not accept
a GitHub-canonical repository.

Mobile has no Stripe or Shopify integration. When the user asks to add Stripe or Shopify
(including payments or a store built on them), reply that Mobile Dev does not support it and stop:
do not enable either integration, write Stripe or Shopify code, or ask for their keys. Build a
self-managed integration only if the user explicitly insists after that reply, using the user's
own keys as ordinary secrets (not the platform's fixed Stripe key names).

Init materializes the frozen starter and installs its lockfile, but does not start Metro/API
or establish the user table required by the starter's OAuth/API paths.

The platform supplies current addresses in `EXPO_PACKAGER_PROXY_URL`, `EXPO_WEB_PREVIEW_URL`,
`EXPO_APP_QR_URL`, `REACT_NATIVE_PACKAGER_HOSTNAME`, and `EXPO_PUBLIC_API_BASE_URL`.
Device Preview uses the current Metro endpoint, not a permanent Cloud hostname; do not hardcode,
persist or request these addresses from the user. The starter's environment loader exposes
public OAuth/application values; server API/signing credentials stay out of native and Web bundles.

## Metro/API startup and recovery

Run `pnpm db:push` as a finite command before the starter's first OAuth/API traffic and require
success. It synchronizes the starter schema. After attach or Sandbox replacement, repeat it
only for changed migrations or a required schema not yet established.

Metro and the API are two platform-managed processes. Declare one entry per listener with
`webdev.config PUT runtime/dev-commands`; do not start them in a terminal or with `service=true`,
and do not use the combined `pnpm dev`:

| Entry | Command | Port |
| --- | --- | --- |
| `api` | `pnpm dev:server` | 3000 |
| `metro` | `pnpm dev:metro` | 8081 |

Read the returned state, or `GET runtime/dev-commands` later; Mobile Preview requires both
entries running and both ports listening. `CI=1` or `CI=true` disables Metro watch/reloads in
this bundled Expo CLI. Do not put it in a declared command; CI mode is for finite
check/test/database commands.

After attach, replacement or a later turn, closed ports do not imply missing dependencies.
Use finite `pnpm install --prefer-offline` only if `node_modules` is missing or a finite check
reports missing packages, then `restart` the affected entries through `runtime/dev-commands`.

## Expo Go authorization

Web Preview works before Expo authorization. Dashboard Connect Expo reuses or saves the attached
Session's Expo build credential and sends a token-free preparation request. For that request,
call `webdev.config` with `method: GET`, `path: env` and require `runtime_sync: applied`;
this refreshes private environment values even when the config revision is unchanged.
Never retrieve or print the credential. Token entry belongs to the Dashboard form, not chat
or source files; the phone must sign into Expo Go with the same Expo account.

Restart only Metro with the refreshed shell environment on its declared port; preserve the API
process and verify both listeners. Existing Metro does not inherit the new environment.
On sync failure, report it rather than claiming readiness. Dashboard shows the QR after
environment synchronization; that does not prove Metro restarted or a phone connected.

## Expo SDK upgrade

Expo Go from the App Store and Google Play opens one Expo SDK only; the current starter targets
it (SDK 58). A project whose `package.json` declares an older `expo` fails on the phone with
"Project is incompatible with this version of Expo Go", while Web Preview keeps working. An
iPhone cannot install an older Expo Go, so upgrade the project rather than the phone, when the
user wants phone preview or reports that error. Run finite commands in the project directory:

1. `npx expo install expo@^58.0.0 --fix`, then `npx expo install --fix`, until
   `npx expo install --check` reports no mismatch. The first command exits non-zero after a
   config-plugin hint for `app.config.ts`; that hint is optional. Expo does not manage
   `nativewind`: when `package.json` depends on it, also run `pnpm add nativewind@^4.2.7`,
   because earlier versions make Metro exit when a new class appears while it is running.
2. `npx expo-doctor@latest` must pass. pnpm keeps peers it installed for the old SDK, such as
   `@expo/dom-webview` and `@react-native/metro-config`: for each one doctor or pnpm reports at
   an old version, run `pnpm add -D <package>@<expected version>`, then `pnpm remove <package>`.
3. `pnpm check` must pass. Starter files need these edits; apply them to project code that copied
   the same patterns:
   - From SDK 57: in `components/ui/icon-symbol.tsx` and `icon-symbol.ios.tsx`, type `color` as
     React Native `ColorValue`; the fallback casts it to the `MaterialIcons` `color` prop type.
   - From SDK 54, also: remove the `@react-navigation/*` dependencies, importing
     `PlatformPressable` from `expo-router/react-navigation` and the `BottomTabBarButtonProps`
     type from `expo-router/js-tabs`; run `npx expo install @expo/metro-runtime expo-asset` and
     add `"expo-asset"` to `plugins`; delete `newArchEnabled` and `android.edgeToEdgeEnabled`
     from `app.config.ts`; add `"expo/types"` to `types` in `tsconfig.json`; in
     `icon-symbol.tsx` declare `IconMapping` as
     `Partial<Record<Extract<SymbolViewProps["name"], string>, ...>>` checked with `satisfies`;
     in `lib/theme-provider.tsx` use `useSystemColorScheme() === "dark" ? "dark" : "light"`.

   Remaining errors come from APIs removed between the two SDKs; see
   https://expo.dev/changelog/sdk-58 and, from SDK 54, the SDK 55 to 57 changelogs.
4. `restart` the `metro` entry through `runtime/dev-commands`, verify Web Preview, then ask the
   user to scan again. Only their phone confirms Expo Go opens the project.

## Starter-specific implementation

The fixed tree is `app/`, `components/`, `hooks/`, `lib/`, `server/`, and `drizzle/`.
Preserve `appSlug`, scheme and generated iOS/Android identifiers in `app.config.ts`, except during initial setup of a copied Mobile project (see "Copied Mobile project identity" below).
The supplied OAuth, database, storage and service adapters belong to this starter, not a
universal Web SDK.

- Use React Native components and NativeWind; isolate Web DOM code behind a platform boundary.
- The installed adapter calls `remapProps(Pressable, { className: false })`: style `Pressable`
  containers with `style`/`StyleSheet`; child `Text` still accepts NativeWind classes.
- React Native Web's `Alert.alert` is a no-op in this starter. For destructive confirmation,
  retain native confirmation on native and use a controlled modal or platform-gated
  `window.confirm` on Web so callbacks work on both.
- Plan screens and tap-by-tap flows for portrait, one-handed use.

## Copied Mobile project identity

When `webdev.attach_project` reports `[copied_mobile_identity]`, refresh the copied app's identity before finishing setup or building:

1. Update `app.config.ts` (or `app.json` if static) with the supplied `appName`, `appSlug`, and `rawBundleId` (keeping `scheme` derived from the updated bundle ID), and remove any inherited `extra.eas.projectId` or `owner`.
2. Replace every remaining occurrence of the inherited bundle ID literal across the project—in particular `bundleId` in `constants/oauth.ts` so native OAuth `deepLinkScheme` matches the new `manus<bundleTimestamp>` scheme registered in `app.config.ts`—and update `SESSION_COOKIE_SUFFIX` in `constants/const.ts` and `shared/const.ts` (if present) to the supplied `bundleTimestamp`.
3. Run `pnpm check` and save a checkpoint so the first native build creates an independent EAS project instead of binding to the source app.
4. In the user-facing summary, briefly note that the copy's app identity was refreshed for independent builds without exposing internal config key names unless asked.

## Native branding assets

New Mobile projects require a distinct square launcher icon without baked-in rounded corners
before the first checkpoint containing application work. This is a delivery requirement, not
a claim that the checkpoint API rejects a missing icon; no particular provider or paid tool
is required. Carry the same identity through the configured files:

```text
assets/images/icon.png
assets/images/splash-icon.png
assets/images/favicon.png
assets/images/android-icon-foreground.png
assets/images/android-icon-background.png
assets/images/android-icon-monochrome.png
```

Update their branding references in `app.config.ts` while preserving application identifiers.
Register that icon through the [Mobile guide's project-logo metadata contract](../../guides/mobile.md#project-logo-metadata) before checkpointing.
Metadata sync does not replace native bundle files or waive icon delivery; bundled files and
managed URLs have separate lifecycles under [Storage](../../references/storage.md).

## Native verification and build handoff

Expo Web, Expo Go and native release artifacts are different execution surfaces. A Web screenshot
does not verify camera, notifications, haptics, deep links or native storage; use deterministic
unit coverage or an actual device check for requested native-only features, and state gaps.
A raw Metro 404 does not establish that a managed asset is absent; use Dashboard/public Preview
without changing its stored path merely because Metro cannot serve it.

Android APK (Personal Use), Android AAB (Google Play), and iOS/TestFlight builds are user actions
in the Dashboard UI. Do not run Android/iOS release builds inside Sandbox, Expo/EAS builds in the
resident dev process, or open Manus Dashboard in the browser to click build buttons for the user.
Keep source, configuration, relevant checks and the accepted checkpoint ready for the user's
Dashboard action; claim a release artifact only after its actual build result.
