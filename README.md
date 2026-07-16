# Grok-CLI-on-Android
Complete guide to installing and running the official xAI Grok CLI on Android with Termux and Ubuntu (proot). Includes fixes for common DNS issues.

# 🚀 Grok CLI on Android (Termux + Ubuntu)

Run the **official xAI Grok CLI** on an Android device using **Termux** and **Ubuntu (proot-distro)**.

> ⚠️ Native Termux may encounter DNS-related login issues. Running Grok inside Ubuntu (proot-distro) provides a reliable workaround.

---

## 📋 Requirements

- Android device
- Termux (latest version)
- Stable internet connection
- xAI account

---

## 📦 Installation

### 1. Update Termux

```bash
pkg update && pkg upgrade -y
```

### 2. Install Ubuntu (proot)

```bash
pkg install proot-distro -y
proot-distro install ubuntu
proot-distro login ubuntu
```

---

## 📥 Install Grok CLI

Inside Ubuntu run:

```bash
apt update
apt install -y curl git

curl -fsSL https://x.ai/cli/install.sh | bash
```

Verify installation:

```bash
grok --version
```

---

## 🔑 Login

```bash
grok login
```

A browser link and device code will be displayed.

1. Open the URL in your browser.
2. Sign in to your xAI account.
3. Enter the displayed device code.
4. Return to the terminal.

---

## ▶️ Usage

Interactive mode:

```bash
grok
```

Single prompt:

```bash
grok "Hello"
```

---

## 🔄 Update

```bash
grok update
```

---

## 🚀 Launch Again

Whenever you reopen Termux:

```bash
proot-distro login ubuntu
grok
```

---

## ⚠️ Troubleshooting

### DNS Error

Example:

```
dns error: failed to lookup address information
```

Run Grok inside Ubuntu using:

```bash
proot-distro login ubuntu
```

instead of native Termux.

---

## 📄 License

This repository contains installation instructions only.

Grok CLI is developed and maintained by **xAI**.

Official installer:

https://x.ai/cli/install.sh

Official website:

https://x.ai

---

## ⭐ Support

If this guide helped you, please ⭐ Star this repository and share it with others.

Happy coding! 🚀
