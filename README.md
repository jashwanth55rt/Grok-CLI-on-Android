# Grok CLI on Android (Termux + Ubuntu)

Complete guide to installing and running the official xAI Grok CLI on Android using Termux and Ubuntu (proot-distro). Includes the fix for the DNS login issue that affects native Termux.

> ⚠️ **Note:** Native Termux can hit DNS-related login failures. Running Grok CLI inside Ubuntu (proot-distro) is a reliable workaround — see [Troubleshooting](#-troubleshooting).

---

## 📋 Requirements

- Android device
- [Termux](https://f-droid.org/en/packages/com.termux/) (latest version, from F-Droid)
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

Run the following **inside Ubuntu**:

```bash
apt update
apt install -y curl git

curl -fsSL https://x.ai/cli/install.sh | bash
```

Verify the install:

```bash
grok --version
```

---

## 🔑 Login

```bash
grok login
```

A URL and a device code will be printed to the terminal.

1. Open the URL in your browser.
2. Sign in to your xAI account.
3. Enter the device code shown in the terminal.
4. Return to Termux — the session will pick up automatically.

---

## ▶️ Usage

**Interactive mode:**

```bash
grok
```

**Single prompt:**

```bash
grok "Hello"
```

---

## 🔄 Update

```bash
grok update
```

---

## 🚀 Relaunching later

Every time you reopen Termux, re-enter Ubuntu before starting Grok:

```bash
proot-distro login ubuntu
grok
```

---

## ⚠️ Troubleshooting

### DNS error

```
dns error: failed to lookup address information
```

**Fix:** Run Grok inside Ubuntu rather than native Termux:

```bash
proot-distro login ubuntu
```

---

## 📄 License

This repository contains installation instructions only. Grok CLI is developed and maintained by **xAI**.

- Official installer: https://x.ai/cli/install.sh
- Official website: https://x.ai

---

## 🔗 Credits

Guide maintained by **Infinity Codes Free**

- YouTube: https://www.youtube.com/@Infinitycodesfree
- Telegram: https://t.me/Infinitycodesfree

---

## ⭐ Support

If this guide helped you, please star this repository and share it with others.

Happy coding! 🚀
