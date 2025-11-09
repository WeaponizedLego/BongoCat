# Security Hardening Checklist for BongoCat Fork

## Critical Fixes (Do First)

### 1. Fix Auto-Updater Security
**File:** `src-tauri/tauri.conf.json`

```diff
  "updater": {
-   "dangerousInsecureTransportProtocol": true,
+   "dangerousInsecureTransportProtocol": false,
    "endpoints": [
-     "http://api.upgrade.toolsetlink.com/...",
-     "https://gh-proxy.com/..."
+     "https://github.com/YOUR-USERNAME/BongoCat/releases/latest/download/latest.json"
    ]
  }
```

**OR** disable auto-updates entirely:
```json
"updater": {
  "active": false
}
```

### 2. Restrict File System Permissions
**File:** `src-tauri/capabilities/default.json`

```diff
  "permissions": [
-   "fs:read-all",
-   "fs:write-all",
+   "fs:read-app-data",
+   "fs:read-resource",
+   "fs:write-app-data",
    {
      "identifier": "fs:scope",
      "allow": [
-       "**/*"
+       "$APPDATA/custom-models/**",
+       "$RESOURCE/assets/**"
      ]
    },
```

### 3. Add Path Validation
**File:** `src-tauri/src/utils/fs_extra.rs`

```rust
use std::path::{Path, PathBuf};
use tauri::api::path::app_data_dir;

#[command]
pub async fn copy_dir(
    app_handle: tauri::AppHandle,
    from_path: String,
    to_path: String
) -> Result<(), String> {
    // Validate paths
    let from = Path::new(&from_path);
    let to = Path::new(&to_path);

    // Get allowed base directory
    let app_data = app_data_dir(&app_handle.config())
        .ok_or("Failed to get app data dir")?;
    let allowed_base = app_data.join("custom-models");

    // Ensure destination is within allowed directory
    let canonical_to = to.canonicalize()
        .map_err(|e| format!("Invalid destination path: {}", e))?;

    if !canonical_to.starts_with(&allowed_base) {
        return Err("Destination path outside allowed directory".to_string());
    }

    // Validate source exists and is a directory
    if !from.exists() {
        return Err("Source path does not exist".to_string());
    }
    if !from.is_dir() {
        return Err("Source must be a directory".to_string());
    }

    let mut options = CopyOptions::new();
    options.content_only = true;

    create_dir_all(&to_path).map_err(|err| err.to_string())?;
    copy(from_path, to_path, &options).map_err(|err| err.to_string())?;

    Ok(())
}
```

### 4. Enable Content Security Policy
**File:** `src-tauri/tauri.conf.json`

```diff
  "security": {
-   "csp": null,
+   "csp": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' asset: https://i0.hdslb.com",
-   "dangerousDisableAssetCspModification": true,
+   "dangerousDisableAssetCspModification": false,
    "assetProtocol": {
      "enable": true,
      "scope": {
-       "allow": ["**/*"]
+       "allow": ["$RESOURCE/**", "$APPDATA/**"]
      }
    }
  }
```

### 5. Pin Dependencies with Cargo.lock
**Commands:**
```bash
# Generate and commit Cargo.lock
cd src-tauri
cargo update
git add Cargo.lock
git commit -m "chore: add Cargo.lock for reproducible builds"
```

## High Priority Fixes

### 6. Add Model File Validation
**File:** `src/utils/live2d.ts`

```typescript
// Add validation before parsing
const MAX_FILE_SIZE = 50 * 1024 * 1024; // 50MB limit
const MAX_FILES = 1000; // Max files in model directory

public async load(path: string) {
  this.initApp()
  this.destroy()

  // Validate directory size
  const files = await readDir(path)

  if (files.length > MAX_FILES) {
    throw new Error(`Model directory contains too many files (max: ${MAX_FILES})`)
  }

  const modelFile = files.find(file => file.name.endsWith('.model3.json'))

  if (!modelFile) {
    throw new Error('Model configuration file not found')
  }

  const modelPath = join(path, modelFile.name)

  // Validate file size
  const modelText = await readTextFile(modelPath)
  if (modelText.length > MAX_FILE_SIZE) {
    throw new Error('Model file too large')
  }

  let modelJSON
  try {
    modelJSON = JSON.parse(modelText)
  } catch (e) {
    throw new Error('Invalid JSON in model file')
  }

  // Validate JSON structure
  if (!modelJSON.Version || !modelJSON.FileReferences) {
    throw new Error('Invalid model file structure')
  }

  // Rest of existing code...
}
```

### 7. Use Crates.io Dependencies
**File:** `src-tauri/Cargo.toml`

Check if these are available on crates.io:
```toml
[dependencies]
# Prefer published versions
rdev = "0.5.3"  # If available
# Otherwise, use specific commit hash:
rdev = { git = "https://github.com/kunkunsh/rdev", rev = "specific-audited-commit-hash" }
```

## Medium Priority

### 8. Add Integrity Checks
Create a manifest for bundled models:
```json
// src-tauri/assets/models/manifest.json
{
  "models": {
    "standard": {
      "hash": "sha256-...",
      "version": "1.0.0"
    }
  }
}
```

### 9. Restrict IPC Commands
**File:** `src-tauri/capabilities/default.json`

Add command-level restrictions:
```json
{
  "identifier": "app:allow-copy-custom-models",
  "allow": [
    {
      "command": "copy_dir",
      "args": {
        "to_path": {
          "validator": "^\\$APPDATA/custom-models/[a-zA-Z0-9_-]+$"
        }
      }
    }
  ]
}
```

## Build & Release Security

### 10. Set Up Secure Build Pipeline

**.github/workflows/security.yml:**
```yaml
name: Security Checks

on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Rust Security Audit
        run: |
          cargo install cargo-audit
          cd src-tauri && cargo audit

      - name: Dependency Check
        run: |
          npm audit --production

      - name: SAST Scan
        uses: github/codeql-action/analyze@v2

  build:
    needs: audit
    # ... rest of build
```

### 11. Code Signing
Enable code signing in your build process:
- macOS: Apple Developer certificate
- Windows: Code signing certificate
- Linux: GPG signatures

## Verification Commands

After implementing fixes, verify:

```bash
# Check file permissions are restricted
grep -A5 '"fs:' src-tauri/capabilities/default.json

# Verify no dangerous flags
grep -i dangerous src-tauri/tauri.conf.json

# Check CSP is enabled
grep '"csp"' src-tauri/tauri.conf.json

# Verify Cargo.lock exists
ls -l src-tauri/Cargo.lock

# Audit dependencies
cd src-tauri && cargo audit
```

## Testing Checklist

- [ ] Custom model import only works in allowed directory
- [ ] Path traversal attempts are blocked
- [ ] Updates only happen over HTTPS (or disabled)
- [ ] Large/malformed models are rejected
- [ ] Application runs with minimal permissions
- [ ] No console errors about CSP violations
- [ ] Dependencies are pinned and audited

## Maintenance

- [ ] Set up Dependabot for automated dependency updates
- [ ] Run `cargo audit` monthly
- [ ] Review security advisories for Tauri
- [ ] Keep Rust/Node/Tauri updated to latest stable
