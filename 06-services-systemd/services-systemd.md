# Linux Services and systemd

## 1. Introduction

A service is a background program that performs tasks without requiring direct user interaction.

Examples:
- SSH service
- Web server (Nginx)
- Cron service
- Networking service

**systemd** is a system and service manager used by many Linux distributions, including Ubuntu. It manages services and controls the boot process.

## 2. Check Service Status

```bash
systemctl status ssh
```

Displays the current status of the SSH service.

Common service states:
- `active (running)` – Service is running.
- `inactive (dead)` – Service is stopped.
- `failed` – Service encountered an error.

## 3. Start a Service

```bash
sudo systemctl start ssh
```

Starts the SSH service immediately.

## 4. Stop a Service

```bash
sudo systemctl stop ssh
```

Stops the SSH service.

## 5. Restart a Service

```bash
sudo systemctl restart ssh
```

Stops and starts the service again.

## 6. Reload a Service

```bash
sudo systemctl reload nginx
```

Asks a service to reload its configuration without performing a full restart, if the service supports it.

## 7. Enable a Service

```bash
sudo systemctl enable ssh
```

Configures the service to start automatically during system boot.

## 8. Disable a Service

```bash
sudo systemctl disable ssh
```

Prevents the service from starting automatically during system boot. It does not necessarily stop a currently running service.

## 9. Enable and Start Together

```bash
sudo systemctl enable --now ssh
```

Enables the service at boot and starts it immediately.

## 10. List Running Services

```bash
systemctl list-units --type=service --state=running
```

Displays currently running service units.

To list all service units:

```bash
systemctl list-units --type=service --all
```

## 11. Check Whether a Service Is Enabled

```bash
systemctl is-enabled ssh
```

Shows whether a service is configured to start automatically at boot.

## 12. View Service Logs

```bash
journalctl -u ssh
```

Displays logs for the SSH service.

To follow new log entries:

```bash
journalctl -u ssh -f
```

## 13. Practical Exercises

1. Check the status of the SSH service.
2. Start the SSH service.
3. Stop the SSH service.
4. Restart the SSH service.
5. Check whether SSH is enabled.
6. Enable SSH to start automatically at boot.
7. List all currently running services.
8. View SSH service logs using `journalctl`.

**Note:** If SSH is not installed, check before installing it. On Ubuntu, you can install the server package using:

```bash
sudo apt install openssh-server
```

## 14. Important Notes

| Command | Purpose |
|---|---|
| `systemctl status` | Check service status |
| `systemctl start` | Start a service |
| `systemctl stop` | Stop a service |
| `systemctl restart` | Restart a service |
| `systemctl reload` | Reload service configuration |
| `systemctl enable` | Start automatically at boot |
| `systemctl disable` | Disable automatic startup |
| `systemctl is-enabled` | Check boot enablement |
| `journalctl -u` | View service logs |

## Conclusion

systemd helps Linux administrators manage background services, control startup behaviour, and troubleshoot service-related issues.
