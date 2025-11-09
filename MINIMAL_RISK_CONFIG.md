# Minimal Risk Configuration for BongoCat

If you want to use BongoCat with MINIMAL risk exposure, apply these restrictive settings:

## 1. Disable ALL Network Access

### Firewall Rules (macOS)
```bash
# Block application from all network access
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --add /Applications/BongoCat.app
sudo /usr/libexec/ApplicationFirewall/socketfilterfw --block /Applications/BongoCat.app
```

### Firewall Rules (Linux - iptables)
```bash
# Find application path
BONGOCAT_PATH="/usr/bin/bongocat"

# Block all outgoing connections
sudo iptables -A OUTPUT -m owner --uid-owner $(id -u) -m string --string "$BONGOCAT_PATH" --algo bm -j DROP
```

### Firewall Rules (Windows)
```powershell
# Block in Windows Firewall
New-NetFirewallRule -DisplayName "Block BongoCat" -Direction Outbound -Program "C:\Program Files\BongoCat\BongoCat.exe" -Action Block
```

## 2. Restrict File System Access

### macOS - TCC Database Restrictions
```bash
# Limit to specific directories using sandbox profiles
# Create: ~/Library/Preferences/com.ayangweb.BongoCat.sb

(version 1)
(deny default)
(allow process-exec*)
(allow mach-lookup)

; Only allow reading app bundle
(allow file-read*
    (subpath "/Applications/BongoCat.app"))

; Only allow writing to specific app data
(allow file-write*
    (subpath "~/Library/Application Support/com.ayangweb.BongoCat/custom-models"))

; Deny everything else
(deny file-write* (with no-log))
(deny network* (with no-log))
```

### Linux - AppArmor Profile
```bash
# Create: /etc/apparmor.d/usr.bin.bongocat

#include <tunables/global>

/usr/bin/bongocat {
  #include <abstractions/base>

  # Allow reading app files
  /usr/share/bongocat/** r,

  # Allow writing only to config
  owner @{HOME}/.config/bongocat/** rw,
  owner @{HOME}/.local/share/bongocat/custom-models/** rw,

  # Deny network
  deny network inet,
  deny network inet6,

  # Deny sensitive files
  deny @{HOME}/.ssh/** rw,
  deny @{HOME}/.gnupg/** rw,
  deny @{HOME}/.aws/** rw,
}
```

### Linux - Firejail Sandbox
```bash
# Run in restrictive sandbox
firejail \
  --noprofile \
  --net=none \
  --private-tmp \
  --private-dev \
  --noroot \
  --caps.drop=all \
  --seccomp \
  --nonewprivs \
  --read-only=/usr \
  --read-only=/opt \
  --whitelist=~/.config/bongocat \
  --whitelist=~/.local/share/bongocat \
  /usr/bin/bongocat
```

## 3. Build From Audited Source

```bash
# 1. Clone and checkout specific audited commit
git clone https://github.com/ayangweb/BongoCat
cd BongoCat
git checkout <COMMIT_YOU_AUDITED>

# 2. Verify no changes
git diff HEAD

# 3. Audit all source files
find src src-tauri -name "*.rs" -o -name "*.ts" | xargs wc -l
# Should be ~5000 lines - manually review if feasible

# 4. Check for suspicious patterns
grep -r "fetch\|http\|net\|socket\|eval" src/ src-tauri/src/
# Should only find commented code or imports

# 5. Build with locked dependencies
cd src-tauri
cargo build --release --locked --frozen

# 6. Strip binary (remove debug symbols)
strip target/release/bongo-cat

# 7. Calculate hash for future verification
sha256sum target/release/bongo-cat > VERIFIED_HASH
```

## 4. Runtime Monitoring

### Monitor File Access (macOS)
```bash
# Watch file operations
sudo fs_usage -f filesystem | grep BongoCat

# Should ONLY see:
# - Reads from /Applications/BongoCat.app
# - Reads from ~/Library/Application Support/com.ayangweb.BongoCat
# - Writes to custom-models directory
# - NO writes to ~, ~/.ssh, etc.
```

### Monitor File Access (Linux)
```bash
# Using inotify-tools
inotifywait -m -r ~/.config/bongocat ~/.local/share/bongocat

# Or audit subsystem
sudo auditctl -w ~/.ssh -p wa -k ssh-access
sudo ausearch -k ssh-access | grep bongocat
# Should return NOTHING
```

### Monitor Network (All Platforms)
```bash
# Linux
sudo nethogs | grep bongocat
# Should show ZERO network activity

# macOS
sudo lsof -i -P | grep BongoCat
# Should return NOTHING (if network blocked)

# Watch DNS queries
sudo tcpdump -i any 'port 53' | grep bongocat
# Should return NOTHING
```

## 5. Periodic Security Checks

### Weekly Checklist
```bash
#!/bin/bash

echo "=== BongoCat Security Check ==="

# 1. Check binary hasn't changed
echo "[1/5] Verifying binary integrity..."
sha256sum -c VERIFIED_HASH || echo "⚠️  BINARY CHANGED!"

# 2. Check for unexpected files
echo "[2/5] Checking for unexpected files..."
find ~/.config/bongocat ~/.local/share/bongocat -type f -mtime -7

# 3. Check firewall still blocks app
echo "[3/5] Verifying firewall rules..."
sudo iptables -L OUTPUT -v | grep bongocat || echo "⚠️  FIREWALL RULE MISSING!"

# 4. Check for network connections
echo "[4/5] Checking network connections..."
CONNECTIONS=$(sudo lsof -i -P | grep -c bongocat)
[ "$CONNECTIONS" -eq 0 ] || echo "⚠️  UNEXPECTED NETWORK ACTIVITY!"

# 5. Check sensitive file access
echo "[5/5] Checking audit logs..."
sudo ausearch -ts yesterday -k ssh-access | grep bongocat && echo "⚠️  ACCESSED .ssh DIRECTORY!"

echo "=== Check Complete ==="
```

## 6. Don't Import Untrusted Models

```bash
# Before importing any custom model:

# 1. Scan directory
find /path/to/model -type f

# 2. Check file types
file /path/to/model/**/*

# 3. Check for symlinks (could escape sandbox)
find /path/to/model -type l
# Should return NOTHING

# 4. Check file sizes (DoS protection)
du -sh /path/to/model
# Should be < 100MB

# 5. Inspect JSON files manually
less /path/to/model/*.json
# Look for suspicious paths, URLs, commands

# 6. Verify no executables
find /path/to/model -type f -executable
# Should return NOTHING or only .so/.dylib files
```

## 7. Alternative: Air-Gapped Build

For maximum paranoia:

```bash
# 1. Build on air-gapped system
# - Disconnect from internet
# - Transfer source via USB
# - Build with pre-downloaded dependencies

# 2. Transfer binary via USB to usage system

# 3. Usage system:
# - Never connect BongoCat to internet
# - Disable updates in config
# - Run in sandbox

# This eliminates ALL remote attack vectors
```

## 8. Emergency Response

If you suspect compromise:

```bash
# 1. Immediately kill process
killall BongoCat

# 2. Check recent file modifications
find ~ -type f -mmin -60 -ls

# 3. Check for new files in sensitive locations
ls -lat ~/.ssh ~/.gnupg ~/.aws

# 4. Check command history
history | grep -i "ssh\|password\|key\|secret"

# 5. Rotate credentials if necessary
# Change passwords for any accounts accessed during suspicious period

# 6. Remove application
rm -rf /Applications/BongoCat.app
rm -rf ~/Library/Application\ Support/com.ayangweb.BongoCat
```

## Summary

Using these protections:
- ✅ Network exfiltration: BLOCKED
- ✅ File access: SEVERELY LIMITED
- ✅ Supply chain: MITIGATED (build from audited source)
- ❌ Input capture: STILL ACTIVE (required for functionality)

**Remaining risk:**
The application can still see your keystrokes and mouse movements. This is INHERENT to its design and cannot be removed without breaking it.

**Accept this risk ONLY if:**
- You trust the code you audited
- You've applied all protections above
- You accept that something with keystroke access is running
- You understand the app could theoretically log inputs (even if it doesn't)
