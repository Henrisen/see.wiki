# For Linux and MacOS

## Quick Install

If you want one quick install command, use this:

```bash
command -v curl >/dev/null 2>&1 || { echo "curl is not installed. Please install curl and try again."; exit 1; } && rm -f ./install && curl -s -O https://raw.githubusercontent.com/Henrisen/see/refs/heads/main/install && chmod +x ./install && sudo ./install
```

## 1. Check if `curl` is installed

Run this command to check if `curl` is installed:

```bash
command -v curl >/dev/null 2>&1 && echo "YES" || echo "NO"
```

If the previous command outputs `YES`, then `curl` is installed and you can continue.

If it returns `NO`, then `curl` is not installed. In this case you should check how to install `curl` on your system and then repeat this Step

## 2. Download the Installer from the Official Github

First, you have to remove any outdated version of the installer from your current working directory if present. Check if the installer is already present and remove it using this command:

```bash
[ -f ./install ] && rm -f ./install
```

This command will use `curl` to download the installer into the current working directory:

```bash
curl -O https://raw.githubusercontent.com/Henrisen/see/refs/heads/main/install
```

## 3. Run the installer

You will need sudo permissions to run the installer. To run the installer, run these commands:

```bash
chmod +x ./install

sudo ./install
```