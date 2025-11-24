# Setting Up Tdarr as a Systemd Service

This guide covers creating and managing systemd services for Tdarr Server and Tdarr Node on Linux systems.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Tdarr Server Service](#tdarr-server-service)
- [Tdarr Node Service](#tdarr-node-service)
- [Service Management](#service-management)
- [Troubleshooting](#troubleshooting)
- [Advanced Configuration](#advanced-configuration)

---

## Prerequisites

### 1. Tdarr Installation

Ensure Tdarr is installed and working when run manually:

```bash
# Test Tdarr Server
cd /path/to/Tdarr/Tdarr_Server
./Tdarr_Server
# Verify it starts without errors, then stop with Ctrl+C

# Test Tdarr Node
cd /path/to/Tdarr/Tdarr_Node
./Tdarr_Node
# Verify it starts without errors, then stop with Ctrl+C
```

### 2. User Account

Determine which user will run Tdarr:
- Should have read/write access to media files
- Should have read/write access to Tdarr installation directory
- Should have access to hardware encoding devices (if applicable)

```bash
# Example: Check user's group memberships
groups <username>

# For hardware encoding, user may need to be in these groups:
# - video (for GPU access)
# - render (for /dev/dri/renderD* devices)
```

### 3. Network File Systems (Optional)

If Tdarr accesses media on network mounts (NFS, SMB, etc.):
- Ensure mounts are configured in `/etc/fstab`
- Services will wait for these to mount before starting

---

## Tdarr Server Service

### Create Service File

1. **Create service file**:
   ```bash
   sudo nano /etc/systemd/system/tdarr-server.service
   ```

2. **Add the following content**:
   ```ini
   [Unit]
   Description=Tdarr Server
   After=network-online.target remote-fs.target
   Wants=network-online.target
   Requires=remote-fs.target

   [Service]
   Type=simple
   User=<username>
   WorkingDirectory=/path/to/Tdarr/Tdarr_Server
   ExecStart=/path/to/Tdarr/Tdarr_Server/Tdarr_Server
   Restart=always
   RestartSec=10

   [Install]
   WantedBy=multi-user.target
   ```

3. **Customize the service**:
   - Replace `<username>` with the user that should run Tdarr
   - Replace `/path/to/Tdarr/` with your actual Tdarr installation path
   - Example path: `/home/myuser/Tdarr/Tdarr_Server`

### Enable and Start

```bash
# Reload systemd to recognize new service
sudo systemctl daemon-reload

# Enable service to start on boot
sudo systemctl enable tdarr-server

# Start service now
sudo systemctl start tdarr-server

# Check status
sudo systemctl status tdarr-server
```

---

## Tdarr Node Service

### Create Service File

1. **Create service file**:
   ```bash
   sudo nano /etc/systemd/system/tdarr-node.service
   ```

2. **Add the following content**:
   ```ini
   [Unit]
   Description=Tdarr Node
   After=network-online.target remote-fs.target
   Wants=network-online.target
   Requires=remote-fs.target

   [Service]
   Type=simple
   User=<username>
   WorkingDirectory=/path/to/Tdarr/Tdarr_Node
   ExecStart=/path/to/Tdarr/Tdarr_Node/Tdarr_Node
   Restart=always
   RestartSec=10

   [Install]
   WantedBy=multi-user.target
   ```

3. **Customize the service**:
   - Replace `<username>` with the user that should run Tdarr
   - Replace `/path/to/Tdarr/` with your actual Tdarr installation path
   - Example path: `/home/myuser/Tdarr/Tdarr_Node`

### Enable and Start

```bash
# Reload systemd to recognize new service
sudo systemctl daemon-reload

# Enable service to start on boot
sudo systemctl enable tdarr-node

# Start service now
sudo systemctl start tdarr-node

# Check status
sudo systemctl status tdarr-node
```

---

## Service Management

### Basic Commands

```bash
# Start a service
sudo systemctl start tdarr-server
sudo systemctl start tdarr-node

# Stop a service
sudo systemctl stop tdarr-server
sudo systemctl stop tdarr-node

# Restart a service
sudo systemctl restart tdarr-server
sudo systemctl restart tdarr-node

# Check service status
sudo systemctl status tdarr-server
sudo systemctl status tdarr-node

# Enable service (start on boot)
sudo systemctl enable tdarr-server
sudo systemctl enable tdarr-node

# Disable service (don't start on boot)
sudo systemctl disable tdarr-server
sudo systemctl disable tdarr-node

# View service logs
sudo journalctl -u tdarr-server -f
sudo journalctl -u tdarr-node -f

# View recent logs (last 100 lines)
sudo journalctl -u tdarr-server -n 100
sudo journalctl -u tdarr-node -n 100
```

### After Configuration Changes

If you edit the service file, reload and restart:

```bash
# Edit service file
sudo nano /etc/systemd/system/tdarr-server.service
sudo nano /etc/systemd/system/tdarr-node.service

# Reload systemd
sudo systemctl daemon-reload

# Restart service
sudo systemctl restart tdarr-server
sudo systemctl restart tdarr-node
```

---

## Troubleshooting

### Service Won't Start

**Check service status**:
```bash
sudo systemctl status tdarr-server
sudo systemctl status tdarr-node
```

**Check logs**:
```bash
sudo journalctl -u tdarr-server -n 50
sudo journalctl -u tdarr-node -n 50
```

**Common issues**:

1. **Wrong path**: Verify paths in service file are correct
   ```bash
   ls -la /path/to/Tdarr/Tdarr_Server/Tdarr_Server
   ls -la /path/to/Tdarr/Tdarr_Node/Tdarr_Node
   ```

2. **Permission denied**: Ensure user has execute permissions
   ```bash
   chmod +x /path/to/Tdarr/Tdarr_Server/Tdarr_Server
   chmod +x /path/to/Tdarr/Tdarr_Node/Tdarr_Node
   ```

3. **User doesn't exist**: Verify user in service file exists
   ```bash
   id <username>
   ```

4. **Network mounts not ready**: Service may start before NFS mounts are available
   - Service file already includes `remote-fs.target` dependency
   - Check mount status: `mount | grep nfs`

### Service Crashes or Restarts

**Check if service is restarting repeatedly**:
```bash
sudo systemctl status tdarr-server
# Look for "Active: active (running)" vs "Activating (auto-restart)"
```

**View crash logs**:
```bash
sudo journalctl -u tdarr-server --since "10 minutes ago"
```

**Common causes**:
- Missing dependencies (libraries, ffmpeg, etc.)
- Configuration file errors
- Port already in use
- Insufficient permissions

### Service Running but Not Accessible

**Check if Tdarr is listening on expected port**:
```bash
# Tdarr Server typically uses port 8265
sudo netstat -tlnp | grep 8265

# Or with ss
sudo ss -tlnp | grep 8265
```

**Check firewall**:
```bash
# Example for ufw
sudo ufw status

# Example for firewalld
sudo firewall-cmd --list-all
```

**Test local access**:
```bash
curl http://localhost:8265
```

---

## Advanced Configuration

### Environment Variables

Add environment variables to service file:

```ini
[Service]
Environment="VARIABLE_NAME=value"
Environment="ANOTHER_VAR=another_value"
```

**Example: Custom FFmpeg path**:
```ini
[Service]
Environment="FFMPEG_PATH=/usr/local/bin/ffmpeg"
```

### Custom Restart Behavior

Adjust restart settings:

```ini
[Service]
Restart=on-failure          # Only restart on failure
RestartSec=30               # Wait 30 seconds before restart
StartLimitBurst=5           # Max 5 restart attempts
StartLimitIntervalSec=300   # Within 5 minutes
```

### Running on Specific Network Interface

Wait for specific network interface to be ready:

```ini
[Unit]
After=network-online.target sys-subsystem-net-devices-eth0.device
Wants=network-online.target
BindsTo=sys-subsystem-net-devices-eth0.device
```

Replace `eth0` with your network interface name.

### Resource Limits

Limit CPU and memory usage:

```ini
[Service]
CPUQuota=50%              # Limit to 50% of one CPU core
MemoryLimit=2G            # Limit to 2GB RAM
```

### Nice Level (Priority)

Set process priority:

```ini
[Service]
Nice=10                   # Lower priority (range: -20 to 19)
```

### Security Hardening

Add security restrictions:

```ini
[Service]
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/path/to/Tdarr /path/to/media
```

**Note**: `ProtectHome=true` may interfere with Tdarr accessing media files in home directories. Adjust as needed.

---

## Multiple Nodes on Same Machine

If running both Server and Node on the same machine:

### Option 1: Separate Services (Recommended)

Keep separate service files as shown above.

### Option 2: Combined Service

Create a single service that starts both:

```ini
[Unit]
Description=Tdarr Server and Node
After=network-online.target remote-fs.target
Wants=network-online.target
Requires=remote-fs.target

[Service]
Type=forking
User=<username>
WorkingDirectory=/path/to/Tdarr

# Start server in background, then start node
ExecStart=/bin/bash -c '/path/to/Tdarr/Tdarr_Server/Tdarr_Server & /path/to/Tdarr/Tdarr_Node/Tdarr_Node'

# Kill both processes on stop
ExecStop=/usr/bin/pkill -f Tdarr_Server
ExecStop=/usr/bin/pkill -f Tdarr_Node

Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Note**: Separate services are recommended for better control and logging.

---

## Remote Node Setup

For Tdarr Nodes on remote machines:

1. **SSH into remote machine**:
   ```bash
   ssh <remote-machine>
   ```

2. **Create service file on remote machine**:
   ```bash
   sudo nano /etc/systemd/system/tdarr-node.service
   ```

3. **Use the Tdarr Node service configuration** (see above)

4. **Enable and start**:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable tdarr-node
   sudo systemctl start tdarr-node
   sudo systemctl status tdarr-node
   ```

5. **Check from local machine**:
   - Open Tdarr Web UI
   - Go to "Nodes" section
   - Verify remote node appears and is connected

---

## Service File Locations Reference

- **System services**: `/etc/systemd/system/`
- **User services**: `~/.config/systemd/user/` (not covered in this guide)

---

## Dependencies Explained

### [Unit] Section

```ini
After=network-online.target remote-fs.target
```
- Service starts after network is online AND remote filesystems are mounted

```ini
Wants=network-online.target
```
- Service wants network to be online, but will start even if network isn't ready (soft dependency)

```ini
Requires=remote-fs.target
```
- Service requires remote filesystems to be mounted (hard dependency)
- If remote filesystems fail to mount, service won't start

**If you don't use network mounts**, you can simplify to:
```ini
[Unit]
Description=Tdarr Server
After=network-online.target
Wants=network-online.target
```

---

## Verification Steps

After setting up services:

1. **Reboot machine** to test auto-start:
   ```bash
   sudo reboot
   ```

2. **After reboot, check services**:
   ```bash
   sudo systemctl status tdarr-server
   sudo systemctl status tdarr-node
   ```

3. **Check Tdarr Web UI** (usually `http://<server-ip>:8265`)

4. **Verify nodes are connected** in Tdarr UI → Nodes section

5. **Test encoding job** to ensure everything works

---

## Uninstalling Services

To remove Tdarr services:

```bash
# Stop and disable services
sudo systemctl stop tdarr-server
sudo systemctl disable tdarr-server
sudo systemctl stop tdarr-node
sudo systemctl disable tdarr-node

# Remove service files
sudo rm /etc/systemd/system/tdarr-server.service
sudo rm /etc/systemd/system/tdarr-node.service

# Reload systemd
sudo systemctl daemon-reload
sudo systemctl reset-failed
```

---

## Additional Resources

- **Systemd Documentation**: `man systemd.service`
- **Tdarr Documentation**: https://docs.tdarr.io/
- **Systemd Unit Files**: https://www.freedesktop.org/software/systemd/man/systemd.unit.html

---

**Guide Version**: 1.0
**Date**: 2025-11-23
**Tested On**: Debian-based systems (Ubuntu, Debian), Arch Linux
**Tdarr Version**: 2.11.01+
