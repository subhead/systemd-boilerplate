# systemd Boilerplate Collection

A comprehensive collection of commented boilerplate files for all systemd unit types. Perfect for quick reference, learning, or starting new systemd projects.

## What's Included

This repository contains 8 ready-to-use boilerplate files covering all major systemd unit types:

| Unit Type | File | Description |
|-----------|------|-------------|
| Service | `boilerplate-service.service` | Runs scripts or commands |
| Timer | `boilerplate-timer.timer` | Schedules periodic execution |
| Socket | `boilerplate-socket.socket` | Network socket activation |
| Target | `boilerplate-target.target` | Grouping and boot targets |
| Path | `boilerplate-path.path` | File/directory monitoring |
| Device | `boilerplate-device.device` | Hardware device events |
| Mount | `boilerplate-mount.mount` | Filesystem mounting |
| Automount | `boilerplate-automount.automount` | On-demand mounting |

## Quick Start

### 1. Copy a boilerplate file

```bash
# Example: Create a custom service
cp boilerplate-service.service /etc/systemd/system/myapp.service
```

### 2. Customize the file

Edit the unit file with your specific configuration:

```ini
[Unit]
Description=My Application Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/myapp
User=myapp
Group=myapp
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### 3. Enable and start the service

```bash
# Reload systemd
sudo systemctl daemon-reload

# Enable to start on boot
sudo systemctl enable myapp.service

# Start the service
sudo systemctl start myapp.service

# Check status
sudo systemctl status myapp.service
```

## Unit Type Overview

### Service Unit
**Use case:** Run scripts, applications, or commands

**Key options:**
- `Type=`: Service type (simple, forking, oneshot, etc.)
- `ExecStart=`: Command to execute
- `Restart=`: Restart policy on failure
- `User=`/`Group=`: Run as specific user/group

### Timer Unit
**Use case:** Schedule periodic tasks (cron replacement)

**Key options:**
- `OnCalendar=`: Cron-like schedule
- `Persistent=`: Catch up missed runs
- `RandomizedDelaySec=`: Spread load across systems
- `Unit=`: Service to trigger

### Socket Unit
**Use case:** Socket activation for network services

**Key options:**
- `ListenStream=`: TCP or UNIX socket
- `Accept=`: Per-connection or shared instance
- `SocketUser=`/`SocketGroup=`: Socket ownership

### Target Unit
**Use case:** Group units and define boot levels

**Key options:**
- `Requires=`/`Wants=`: Dependencies
- `After=`: Ordering

### Path Unit
**Use case:** React to file/directory changes

**Key options:**
- `PathModified=`: Trigger on modification
- `PathExists=`: Trigger when file exists
- `Unit=`: Service to start

### Device Unit
**Use case:** React to hardware events

**Key options:**
- `DevicePolicy=`: Device access policy
- `SysFSPath=`: Device sysfs path

### Mount Unit
**Use case:** Automatic filesystem mounting

**Key options:**
- `What=`: Device or source
- `Where=`: Mount point
- `Type=`: Filesystem type
- `Options=`: Mount options

### Automount Unit
**Use case:** On-demand mounting

**Key options:**
- `Where=`: Mount point
- `TimeoutIdleSec=`: Unmount after idle

## Best Practices

### Security
- Use `PrivateTmp=true` for isolated temporary directories
- Set `NoNewPrivileges=true` to prevent privilege escalation
- Use `ReadOnlyPaths=` for read-only filesystem access
- Run services as non-root users when possible

### Reliability
- Use `Restart=on-failure` for critical services
- Set appropriate `RestartSec=` delays
- Use `TimeoutStartSec=` to prevent hanging services
- Enable `Persistent=true` for timers to catch missed runs

### Performance
- Use `RandomizedDelaySec=` to avoid thundering herd
- Set `IOSchedulingClass=` for I/O priority
- Use `CPUSchedulingPolicy=` for CPU scheduling
- Consider `Nice=` for process priority

## Directory Structure

```
systemd-boilerplate/
├── README.md
├── boilerplate-service.service
├── boilerplate-timer.timer
├── boilerplate-socket.socket
├── boilerplate-target.target
├── boilerplate-path.path
├── boilerplate-device.device
├── boilerplate-mount.mount
└── boilerplate-automount.automount
```

## Additional Resources

- [systemd Official Documentation](https://systemd.io/)
- [systemd.unit(5) Manual](https://www.freedesktop.org/software/systemd/man/systemd.unit.html)
- [systemd.service(5) Manual](https://www.freedesktop.org/software/systemd/man/systemd.service.html)
- [systemd.timer(5) Manual](https://www.freedesktop.org/software/systemd/man/systemd.timer.html)

## Contributing

Contributions are welcome! Please ensure:
- All unit files follow systemd best practices
- Comments are clear and helpful
- Options are properly documented
- Security considerations are noted

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

Inspired by the need for clear, well-documented systemd examples that can be used as starting points for real-world applications.

---

**Note:** All files use placeholder values (e.g., `myuser`, `mygroup`, `/path/to/directory`). Replace these with your actual configuration before deployment.