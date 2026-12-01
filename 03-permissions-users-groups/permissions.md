# Linux Permissions, Ownership, Users and Groups

## 1. Linux File Permissions

Linux uses three permission categories:

- User (u): File owner
- Group (g): Group associated with the file
- Others (o): All other users

### Permission types

| Permission | Symbol | Numeric value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

## 2. Checking Permissions

```bash
ls -l
```

Example:

```text
-rwxr-xr-- 1 zaib devops 100 Dec 1 script.sh
```

## 3. Changing Permissions with chmod

```bash
chmod 700 script.sh
chmod 755 script.sh
chmod 750 script.sh
chmod 754 script.sh
```

### Numeric permission calculation

- 7 = read + write + execute
- 5 = read + execute
- 4 = read only
- 0 = no permission

Examples:

- 700 = rwx------
- 755 = rwxr-xr-x
- 750 = rwxr-x---
- 754 = rwxr-xr--

## 4. Changing Ownership

```bash
sudo chown user1 file.txt
sudo chown user1:devops file.txt
```

## 5. Changing Group Ownership

```bash
sudo chgrp devops file.txt
```

## 6. User Management

```bash
sudo useradd user1
sudo passwd user1
sudo userdel user1
sudo userdel -r user1
whoami
id
```

## 7. Group Management

```bash
sudo groupadd devops
sudo usermod -aG devops user1
groups user1
getent group devops
```

## 8. Administrative Privileges

```bash
sudo command
sudo -s
```

- `sudo` executes a command with elevated privileges.
- `sudo -s` opens a privileged shell.

## 9. Practical Exercises

1. Create a user.
2. Create a group named devops.
3. Add the user to the devops group.
4. Create a script file.
5. Apply permission 750.
6. Change the file's ownership.
7. Verify permissions and ownership using ls -l.
