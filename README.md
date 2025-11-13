# Expo Fingerprint Non-Determinism Reproduction

This repo demonstrates non-deterministic fingerprint generation in Expo due to inconsistent autolinking config output.

## Issue

When running EAS workflows with fingerprint-based build reuse, fingerprints differ between runs even with no code changes, preventing build reuse.

## Non-Deterministic Sources Found

### 1. `rncoreAutolinkingConfig:ios` - Podspec casing
The React Native autolinking config alternates between:
- `"podspecPath": "../../node_modules/expo/Expo.podspec"` (capital E)
- `"podspecPath": "../../node_modules/expo/expo.podspec"` (lowercase e)

### 2. `expoAutolinkingConfig:ios` - Empty packageVersion
The Expo autolinking config alternates between:
- `"packageVersion": ""`
- `"packageVersion": "6.0.0"`

## Evidence

From our production app comparing workflow fingerprints:

```bash
# Comparison 1: Podspec casing difference
$ eas fingerprint:compare ba9da6838bf7690ce915240126d3cf7c80c1d38a 3685d9e5a691fc236adb37e88c749b295728ae65

📝 Modified content: React Native Community autolinking config (iOS)
@@ -127,1 +127,1 @@
-        "podspecPath": "../../node_modules/expo/Expo.podspec",
+        "podspecPath": "../../node_modules/expo/expo.podspec",
```

```bash
# Comparison 2: PackageVersion difference (empty commit, no code changes!)
$ eas fingerprint:compare a0249d6831d2a8aa6f6ad436836040ff8dde36ab 291be3928649fe96d342e73f1fd1ec1c20e5cfed

📝 Modified content: Expo autolinking config (iOS)
@@ -411,1 +411,1 @@
-      "packageVersion": ""
+      "packageVersion": "6.0.0"
```

## Workaround

We had to add normalizations in `fingerprint.config.js`:

```javascript
const config = {
  fileHookTransform: (source, chunk, isEndOfFile, _encoding) => {
    // Normalize Expo podspec path casing
    if (source.type === 'contents' && source.id === 'rncoreAutolinkingConfig:ios') {
      return chunk.replace(
        /"podspecPath":\s*"(.*)\/expo\.podspec"/gi,
        '"podspecPath": "$1/Expo.podspec"'
      );
    }

    // Normalize empty packageVersion
    if (source.type === 'contents' && source.id === 'expoAutolinkingConfig:ios') {
      return chunk.replace(/"packageVersion":\s*""/g, '"packageVersion": null');
    }

    return chunk;
  },
};
```

## Environment

- Expo SDK 54
- EAS Workflows with fingerprint job
- iOS builds
- Bare workflow

## Expected Behavior

Autolinking configs should be generated deterministically so identical code produces identical fingerprints.

## Actual Behavior

Autolinking configs contain non-deterministic values that change between workflow runs.
