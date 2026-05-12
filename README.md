# Tailscale + SSH - Global Access to Terminal

## 1. Install Tailscale on Linux Mint

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

## 2. Start Tailscale

```bash
sudo tailscale up
```

- Login using the URL shown
- Authenticate using GitHub

## 3. Install Tailscale on Other Devices

### macOS

https://tailscale.com/download/macos

### iPhone

Install Tailscale from App Store

- Login using the same GitHub account
- Authenticate VPN

---

## 4. Find Your Tailscale IP

```bash
tailscale ip -4
```

Example:

```bash
100.x.x.x
```

---

## 5. SSH Into Your Linux Mint System

```bash
ssh username@tailscale-ip
```

Example:

```bash
ssh srijit@100.x.x.x
```

---

## 6. iPhone Terminal Access

Install Terminus on iPhone

Connect using:

```bash
ssh username@tailscale-ip -p 22
```

Example:

```bash
ssh srijit@100.x.x.x -p 22
```

---

# Benefits

- Secure remote access
- No port forwarding
- Encrypted VPN
- Works globally# TailScale
ssh access to your terminal from anywhere.
