# Fixing CCExtractor Library Errors in Tdarr

**Issue**: Tdarr CCExtractor fails with library errors like:
```
error while loading shared libraries: libtesseract.so.4
error while loading shared libraries: liblept.so.5
```

**Cause**: Tdarr bundles its own CCExtractor binary which may have incompatible library dependencies with your system.

**Solution**: Replace the bundled CCExtractor with a symlink to your system's installed version.

---

## Prerequisites

- CCExtractor must be installed on your system
- Verify installation:
  ```bash
  which ccextractor
  # Should output: /usr/bin/ccextractor (or similar)

  ccextractor --version
  # Should display version information
  ```

- If not installed, install via package manager:
  ```bash
  # Debian/Ubuntu
  sudo apt install ccextractor

  # Arch Linux
  sudo pacman -S ccextractor

  # Fedora
  sudo dnf install ccextractor
  ```

---

## Fix Procedure

### For Tdarr Server

1. **Navigate to Tdarr installation directory**:
   ```bash
   cd /path/to/Tdarr/Tdarr_Server
   ```

2. **Backup the original bundled CCExtractor** (optional):
   ```bash
   mv assets/app/ccextractor/linux_x64/ccextractor assets/app/ccextractor/linux_x64/ccextractor.backup
   ```

3. **Create symlink to system CCExtractor**:
   ```bash
   ln -s /usr/bin/ccextractor assets/app/ccextractor/linux_x64/ccextractor
   ```

4. **Verify symlink**:
   ```bash
   ls -l assets/app/ccextractor/linux_x64/ccextractor
   # Should show: ... -> /usr/bin/ccextractor

   ./assets/app/ccextractor/linux_x64/ccextractor --version
   # Should display version without errors
   ```

5. **Restart Tdarr Server**:
   ```bash
   # If running as systemd service:
   sudo systemctl restart tdarr-server

   # If running manually:
   # Stop the server and restart it
   ```

### For Tdarr Node

1. **Navigate to Tdarr Node installation directory**:
   ```bash
   cd /path/to/Tdarr/Tdarr_Node
   ```

2. **Backup the original bundled CCExtractor** (optional):
   ```bash
   mv assets/app/ccextractor/linux_x64/ccextractor assets/app/ccextractor/linux_x64/ccextractor.backup
   ```

3. **Create symlink to system CCExtractor**:
   ```bash
   ln -s /usr/bin/ccextractor assets/app/ccextractor/linux_x64/ccextractor
   ```

4. **Verify symlink**:
   ```bash
   ls -l assets/app/ccextractor/linux_x64/ccextractor
   # Should show: ... -> /usr/bin/ccextractor

   ./assets/app/ccextractor/linux_x64/ccextractor --version
   # Should display version without errors
   ```

5. **Restart Tdarr Node**:
   ```bash
   # If running as systemd service:
   sudo systemctl restart tdarr-node

   # If running manually:
   # Stop the node and restart it
   ```

---

## For Remote Machines

If you have Tdarr Nodes running on remote machines accessible via SSH:

```bash
# SSH into remote machine
ssh <remote-machine>

# Navigate to Tdarr Node directory
cd /path/to/Tdarr/Tdarr_Node

# Remove bundled CCExtractor
rm assets/app/ccextractor/linux_x64/ccextractor

# Create symlink
ln -s /usr/bin/ccextractor assets/app/ccextractor/linux_x64/ccextractor

# Verify
ls -l assets/app/ccextractor/linux_x64/ccextractor

# Restart service
sudo systemctl restart tdarr-node

# Exit SSH session
exit
```

**Repeat this process for each remote Tdarr Node.**

---

## Verification

After applying the fix and restarting:

1. **Check service status** (if using systemd):
   ```bash
   sudo systemctl status tdarr-server
   sudo systemctl status tdarr-node
   ```

2. **Check Tdarr logs** for CCExtractor errors:
   ```bash
   # Example log locations (adjust to your installation):
   tail -f /path/to/Tdarr/Logs/Tdarr_Server_Log.txt
   tail -f /path/to/Tdarr/Logs/Tdarr_Node_Log.txt
   ```

3. **Test subtitle extraction** by processing a file that requires CCExtractor

---

## Troubleshooting

### Symlink not working

**Check symlink target**:
```bash
ls -l assets/app/ccextractor/linux_x64/ccextractor
readlink -f assets/app/ccextractor/linux_x64/ccextractor
```

**Recreate symlink**:
```bash
rm assets/app/ccextractor/linux_x64/ccextractor
ln -s /usr/bin/ccextractor assets/app/ccextractor/linux_x64/ccextractor
```

### CCExtractor still showing errors

**Verify system CCExtractor works**:
```bash
/usr/bin/ccextractor --version
```

**Check permissions**:
```bash
# Ensure ccextractor is executable
chmod +x /usr/bin/ccextractor

# Check Tdarr can access it
sudo -u <tdarr-user> /usr/bin/ccextractor --version
```

### Different architecture

If your system uses a different architecture (e.g., ARM), adjust the path:
```bash
# For ARM 64-bit
ln -s /usr/bin/ccextractor assets/app/ccextractor/linux_arm64/ccextractor

# For other architectures, check available directories
ls -la assets/app/ccextractor/
```

---

## Why This Works

- **Bundled binary**: Tdarr ships with a pre-compiled CCExtractor binary that may be linked against different library versions than your system has installed
- **System binary**: Your system's CCExtractor is compiled and linked against libraries already present on your system
- **Symlink solution**: By replacing the bundled binary with a symlink to the system version, Tdarr uses the correctly-linked CCExtractor

---

## Alternative Solution: Install Missing Libraries

Instead of symlinking, you could install the missing libraries that the bundled CCExtractor expects. However, this approach:
- May not be possible if libraries are too old/new for your distro
- Requires identifying all missing dependencies
- May conflict with system libraries
- **Symlink method is recommended** as it's simpler and more reliable

---

## Applies To

- **Tdarr Version**: All versions that bundle CCExtractor
- **Operating Systems**: Linux (all distributions)
- **Architectures**: x64, ARM64 (adjust paths accordingly)

---

## Additional Notes

- This fix needs to be applied to **both Tdarr Server and all Tdarr Nodes**
- If you update Tdarr, you may need to reapply this fix (updates may overwrite the symlink)
- Consider documenting this in your deployment/update procedures
- This same approach can be applied to other bundled binaries with similar issues (ffmpeg, HandBrake CLI, etc.)

---

**Status**: Tested and working
**Date**: 2025-11-23