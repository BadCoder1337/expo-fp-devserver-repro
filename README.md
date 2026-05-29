# Repro: dev server recomputes `@expo/fingerprint` on every manifest request

Minimal reproducible example for: with `runtimeVersion: { policy: "fingerprint" }`, the
Expo dev server (`@expo/cli`) recomputes the **full project fingerprint on every manifest
request** (uncached), making the manifest endpoint take multiple seconds per request. On a
real-world project this is ~13 s, which exceeds the **iOS** dev-client launcher's connection
timeout (~10 s) → `error loading app, failed to connect to http://<host>:8081`, while Android
(more tolerant) connects. Symptom looks like "Metro only works on Android."

This repo is a **blank `create-expo-app`** with only `expo-updates` added and the fingerprint
runtime version policy enabled — nothing else.

## Environment

- expo: 56.0.8
- @expo/cli: 56.1.13
- expo-updates: 56.0.17
- @expo/fingerprint: 0.19.3
- Node: 24.15.0 (also reproduces unrelated to Node version)
- macOS

## The only non-default config

`app.json`:

```json
"runtimeVersion": { "policy": "fingerprint" },
"updates": { "url": "https://example.com/manifest" }
```

## Steps to reproduce

```bash
npm install
DEBUG='expo:start:server:middleware:resolveRuntimeVersion*' npx expo start --port 8082
```

In another terminal, hit the manifest endpoint a few times (the dev client fetches this
*before* the bundle):

```bash
for i in 1 2 3; do
  curl -s -o /dev/null -w "manifest #$i: %{http_code} in %{time_total}s\n" \
    -H "expo-platform: ios" \
    -H "Accept: multipart/mixed,application/expo+json,application/json" \
    http://localhost:8082/
done
```

## Actual result

Every manifest request takes several seconds, and **does not cache** — the resolver runs on
every single request:

```
manifest #1: 200 in 5.06s
manifest #2: 200 in 4.32s
manifest #3: 200 in 3.54s
```

The DEBUG output shows `runtimeversion:resolve` being invoked **once per request**:

```
expo:start:server:middleware:resolveRuntimeVersion Using expo-updates runtimeversion:resolve CLI for runtime version resolution
expo:start:server:middleware:resolveRuntimeVersion Using expo-updates runtimeversion:resolve CLI for runtime version resolution
expo:start:server:middleware:resolveRuntimeVersion Using expo-updates runtimeversion:resolve CLI for runtime version resolution
```

This is a **blank app** and it's already 3.5–5 s/request. On a real project (many native
modules) it is ~13 s/request, which is what trips the iOS launcher timeout.

A `curl` timing breakdown confirms the cost is entirely server-side (not network):

```
dns=0.00004s  connect=0.0003s  TTFB=~Ns  total=~Ns
```

## Expected result

The dev manifest should not recompute the full fingerprint on every request. It should cache
the resolved runtime version for the dev-server session (invalidating on watched-file changes,
which Metro already tracks), so the dev client can connect promptly.

## Confirming the cause

Set a static `runtimeVersion` (no policy) in `app.json` and restart — the manifest drops to
sub-second and both platforms connect:

```json
"runtimeVersion": "1.0.0"
```

```
manifest #1: 200 in 1.9s
manifest #2: 200 in 1.6s
manifest #3: 200 in 2.2s
```

## Root cause (code path)

`@expo/cli`:
`ManifestMiddleware` → `resolveRuntimeVersionWithExpoUpdatesAsync`
(`src/start/server/middleware/resolveRuntimeVersionWithExpoUpdatesAsync.ts`) spawns
`expo-updates runtimeversion:resolve` on every request → `resolveRuntimeVersionAsync` → for
`policy === 'fingerprint'` calls `createFingerprintAsync(...)` with **no caching**.

`EXPO_UPDATES_FINGERPRINT_OVERRIDE` does not help: it is only honored in
`expo-updates/utils/createFingerprintForBuildAsync` (the build path), not in
`resolveRuntimeVersionAsync` (the dev-server path).

## Suggested fix

- Cache the resolved fingerprint runtime version per dev-server session and invalidate on
  watched-file changes, instead of recomputing per manifest request; **or**
- Honor `EXPO_UPDATES_FINGERPRINT_OVERRIDE` (or add an explicit dev-only opt-out) in
  `resolveRuntimeVersionAsync`; **or**
- At minimum, document that `runtimeVersion: { policy: "fingerprint" }` makes the dev manifest
  slow and can break dev-client connections on platforms with a shorter launcher timeout (iOS).
