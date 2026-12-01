# Linux Package Management (APT)

## 1. Introduction

APT (Advanced Package Tool) is a package management system used in Debian-based Linux distributions such as Ubuntu.

It helps us install, update, upgrade, search, and remove software packages.

## 2. Update Package Lists

```bash
sudo apt update
```

- Refreshes the package information from configured repositories.
- It does not upgrade installed software.

## 3. Upgrade Installed Packages

```bash
sudo apt upgrade
```

- Installs available updates for installed packages.
- Helps keep the system secure and updated.

## 4. Install a Package

```bash
sudo apt install nginx
```

- Installs the Nginx web server.
- APT automatically handles required dependencies.

## 5. Remove a Package

```bash
sudo apt remove nginx
```

- Removes the installed package.
- Usually keeps its configuration files.

## 6. Completely Remove a Package

```bash
sudo apt purge nginx
```

- Removes the package and its system-wide configuration files.

## 7. Search for Packages

```bash
apt search nginx
```

- Searches available package information for a matching package.

## 8. Display Package Information

```bash
apt show nginx
```

- Displays package details such as version, dependencies, and description.

## 9. List Installed Packages

```bash
apt list --installed
```

- Displays packages currently installed on the system.

## 10. Remove Unused Dependencies

```bash
sudo apt autoremove
```

- Removes packages that were installed as dependencies but are no longer required.

## 11. Practical Exercises

1. Update the package list.
2. Search for the `tree` package.
3. Display information about the `tree` package.
4. Install the `tree` package.
5. Verify its installation using:

```bash
tree --version
```

6. Remove the package:

```bash
sudo apt remove tree
```

## 12. Important Notes

- `apt update` refreshes package information.
- `apt upgrade` upgrades installed packages.
- `apt install` installs software.
- `apt remove` removes software but generally keeps configuration files.
- `apt purge` removes software and its system-wide configuration files.
- `apt autoremove` removes unused dependencies.
- `sudo` is used when administrative privileges are required.

## Conclusion

APT makes software installation and maintenance easier on Ubuntu Linux. It helps administrators manage packages, install updates, and maintain system security.
