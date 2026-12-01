# Linux Logs and Monitoring

## 1. Introduction

Linux logs record system activities, application events, errors, warnings, and security-related information.

System administrators use logs to monitor system health, troubleshoot errors, and investigate problems.

Most Linux log files are stored inside:

```bash
/var/log
```

## 2. Important Linux Log Files

| Log file | Purpose |
|---|---|
| `/var/log/syslog` | General system activity (Ubuntu) |
| `/var/log/auth.log` | Authentication and security events (Ubuntu) |
| `/var/log/kern.log` | Kernel-related messages (Ubuntu) |
| `/var/log/dpkg.log` | Package installation and removal history |

Note: Log file names can differ between Linux distributions and configurations.

## 3. List Log Files

```bash
ls /var/log
```

Displays files and directories inside `/var/log`.

## 4. Read Log Files Using cat

```bash
cat /var/log/syslog
```

Displays the contents of a log file.

For large log files, `less` is usually more convenient.

## 5. Read Logs Using less

```bash
sudo less /var/log/syslog
```

Useful navigation keys:
- `Space` – Next page
- `b` – Previous page
- `/error` – Search for the word error
- `n` – Next search result
- `q` – Quit

## 6. Display the First Lines

```bash
head /var/log/syslog
```

Displays the first 10 lines by default.

To display the first 20 lines:

```bash
head -n 20 /var/log/syslog
```

## 7. Display the Last Lines

```bash
tail /var/log/syslog
```

Displays the last 10 lines by default.

To display the last 20 lines:

```bash
tail -n 20 /var/log/syslog
```

## 8. Monitor Logs in Real Time

```bash
sudo tail -f /var/log/syslog
```

Continuously displays new log entries as they are added.

Press `Ctrl + C` to stop monitoring.

## 9. Search Logs Using grep

```bash
sudo grep "error" /var/log/syslog
```

Searches for lines containing the word `error`.

Search without case sensitivity:

```bash
sudo grep -i "error" /var/log/syslog
```

Display matching line numbers:

```bash
sudo grep -n "error" /var/log/syslog
```

Search for multiple keywords:

```bash
sudo grep -E "error|failed|warning" /var/log/syslog
```

## 10. Monitor System Logs Using journalctl

`journalctl` is used to view logs collected by systemd's journal.

Display all available journal entries:

```bash
sudo journalctl
```

Display the latest entries:

```bash
sudo journalctl -n 20
```

Follow new journal entries in real time:

```bash
sudo journalctl -f
```

View logs for a particular service:

```bash
sudo journalctl -u ssh
```

View logs for the current boot:

```bash
sudo journalctl -b
```

View logs from the last boot:

```bash
sudo journalctl -b -1
```

## 11. Filter Logs by Priority

```bash
sudo journalctl -p err
```

Displays error-level messages and more severe messages.

Common priorities:
- `0` – Emergency
- `1` – Alert
- `2` – Critical
- `3` – Error
- `4` – Warning
- `5` – Notice
- `6` – Informational
- `7` – Debug

## 12. Practical Exercises

1. List all files inside `/var/log`.
2. Read the system log using `less`.
3. Display the first 20 lines of `/var/log/syslog`.
4. Display the last 20 lines of `/var/log/syslog`.
5. Search for the word `error` using `grep`.
6. Search for failed authentication attempts in `/var/log/auth.log`.
7. Monitor new system log entries using `tail -f`.
8. View SSH service logs using `journalctl -u ssh`.
9. Display logs from the current boot.
10. Display error-level journal messages.

## 13. Important Notes

| Command | Purpose |
|---|---|
| `ls /var/log` | List log files |
| `cat` | Display file contents |
| `less` | Read large files |
| `head` | Display first lines |
| `tail` | Display last lines |
| `tail -f` | Monitor new log entries |
| `grep` | Search for specific text |
| `journalctl` | View systemd journal logs |
| `journalctl -u` | View service-specific logs |
| `journalctl -p err` | Filter error-level logs |

## Conclusion

Linux log monitoring is an important system administration skill. It helps administrators identify errors, monitor services, investigate security events, and troubleshoot system problems.
