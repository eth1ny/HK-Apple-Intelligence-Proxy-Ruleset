# HK-Apple-Intelligence-Proxy-Ruleset

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[简体中文](README.md) | **English**

Proxy routing ruleset designed for **Hong Kong iPhones (and other compatible Apple devices)** to enable and stably use **Apple Intelligence** and **Siri**.
Without turning on global proxy mode, this ruleset routes only the essential domains for Apple Intelligence, Private Cloud Compute (PCC), Siri, and Apple Relay / Mask through a supported region node, preserving direct connections for everyday apps.

> Original Gist: [eth1ny/c7aff98bb593e527f71583429eeabec9](https://gist.github.com/eth1ny/c7aff98bb593e527f71583429eeabec9)

---

## Table of Contents

- [Use Cases](#use-cases)
- [Prerequisites & Important Notes](#prerequisites--important-notes)
- [Ruleset Files & Subscription URLs](#ruleset-files--subscription-urls)
- [Client Setup Guides](#client-setup-guides)
  - [1. Shadowrocket](#1-shadowrocket)
  - [2. Surge](#2-surge)
  - [3. Loon](#3-loon)
  - [4. Quantumult X](#4-quantumult-x)
  - [5. Clash / Mihomo / Stash](#5-clash--mihomo--stash)
  - [6. sing-box](#6-sing-box)
- [Rule Coverage](#rule-coverage)
- [FAQ](#faq)
- [License](#license)

---

## Use Cases

1. **Daily Apple Intelligence Usage in Rule-Based Proxy Mode**
   - Hong Kong Apple devices are not hardware-locked against Apple Intelligence, but restricted network environments can cause Siri, Writing Tools, Summaries, Genmoji, and Private Cloud Compute (PCC) requests to fail or fail to activate.
   - With this ruleset, you can stay in **Rule Mode** all day so local apps connect directly while only Apple AI traffic goes through your proxy.

2. **Fixing Stuck "Preparing" or "Downloading" During Initial Setup**
   - Activating Apple Intelligence for the first time requires downloading on-device models and completing region/entitlement checks with Apple servers. Routing these endpoints through a supported region improves activation reliability.

3. **Multi-Client & Multi-Device Consistency**
   - In addition to **Shadowrocket**, this repository maintains ready-to-use formats for **Surge, Loon, Quantumult X, Clash / Mihomo / Stash, and sing-box** across iPhone, iPad, Mac, and router setups.

---

## Prerequisites & Important Notes

> [!IMPORTANT]
> **Do NOT route this ruleset to Hong Kong or Mainland China nodes.**
> Point it to a region where Apple Intelligence is officially supported (e.g., **United States, Singapore, Japan, or Taiwan** — **US nodes** are recommended for the most complete feature availability).

Before using this ruleset, make sure your device meets these requirements:
- **Supported Hardware**: iPhone 15 Pro / 15 Pro Max, iPhone 16 series or newer, and Apple Silicon iPad / Mac models.
- **OS Version**: iOS 18.1+ / iPadOS 18.1+ / macOS Sequoia 15.1+.
- **Language & Region**: Configure a supported language and region combination under **Settings -> Apple Intelligence & Siri**. If you use the ChatGPT integration in Siri, also route OpenAI / ChatGPT domains to a supported region node.
- **Rule Priority**: Place this ruleset **above** `FINAL` / `MATCH` and any broad `APPLE` `DIRECT` rules in your proxy configuration so it is not shadowed by direct Apple rules.

---

## Ruleset Files & Subscription URLs

| Client | Type | File | Raw URL |
| :--- | :--- | :--- | :--- |
| **Shadowrocket** | Ruleset (`.list`) | [`rules/shadowrocket/apple-intelligence-hk.list`](rules/shadowrocket/apple-intelligence-hk.list) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/shadowrocket/apple-intelligence-hk.list` |
| **Shadowrocket** | Module (`.sgmodule`) | [`rules/shadowrocket/apple-intelligence-hk.sgmodule`](rules/shadowrocket/apple-intelligence-hk.sgmodule) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/shadowrocket/apple-intelligence-hk.sgmodule` |
| **Surge / Generic** | Ruleset (`.list`) | [`rules/surge/apple-intelligence-hk.list`](rules/surge/apple-intelligence-hk.list) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.list` |
| **Surge** | Module (`.sgmodule`) | [`rules/surge/apple-intelligence-hk.sgmodule`](rules/surge/apple-intelligence-hk.sgmodule) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.sgmodule` |
| **Loon** | Plugin (`.plugin`) | [`rules/loon/apple-intelligence-hk.plugin`](rules/loon/apple-intelligence-hk.plugin) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/loon/apple-intelligence-hk.plugin` |
| **Quantumult X** | Filter (`.list`) | [`rules/quantumult-x/apple-intelligence-hk.list`](rules/quantumult-x/apple-intelligence-hk.list) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/quantumult-x/apple-intelligence-hk.list` |
| **Clash / Mihomo / Stash** | Classical (`.yaml`) | [`rules/clash/apple-intelligence-hk.yaml`](rules/clash/apple-intelligence-hk.yaml) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/clash/apple-intelligence-hk.yaml` |
| **sing-box** | Rule-set Source (`.json`) | [`rules/sing-box/apple-intelligence-hk.json`](rules/sing-box/apple-intelligence-hk.json) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/sing-box/apple-intelligence-hk.json` |

---

## Client Setup Guides

### 1. Shadowrocket

**Option A: Add Remote Ruleset (Recommended)**
1. Open Shadowrocket -> **Config** -> tap the `i` icon next to your active config -> **Edit Configuration** -> **Rule**.
2. Tap `+` in the top-right corner and select **`RULE-SET`**.
3. Paste the URL:
   ```text
   https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/shadowrocket/apple-intelligence-hk.list
   ```
4. Set **Policy** to your supported non-HK/non-CN proxy group (e.g., `PROXY` or `US`).
5. Drag this rule **above all `APPLE` direct rules and `FINAL`**, then save.

**Option B: Edit Config File Directly**
Add this line at the top of `[Rule]` (above `FINAL` and Apple direct rules):
```ini
RULE-SET,https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/shadowrocket/apple-intelligence-hk.list,PROXY
```

**Option C: Install as Module**
In Shadowrocket's **Modules** tab, tap `+` and paste the `.sgmodule` URL (defaults to policy group `PROXY`).

---

### 2. Surge

**Option A: Use `RULE-SET` (Recommended)**
Add this line at the top of `[Rule]` (above Apple direct rules and `FINAL`):
```ini
RULE-SET,https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.list,AppleAI
```
*(Replace `AppleAI` with your own policy group name, such as `PROXY` or `US`.)*

**Option B: Install Surge Module**
Install a new module with:
```text
https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.sgmodule
```
*(Defaults to policy group `PROXY`.)*

---

### 3. Loon

**Option A: Install Plugin (Recommended)**
1. Open Loon -> **Plugins** -> tap `+` in the top-right corner.
2. Paste the plugin URL:
   ```text
   https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/loon/apple-intelligence-hk.plugin
   ```
3. Bind `AppleAI` to your US/Singapore proxy group in the plugin settings.

**Option B: Remote Rule**
Add under `[Remote Rule]`:
```ini
https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.list, policy=AppleAI, tag=Apple Intelligence, enabled=true
```

---

### 4. Quantumult X

Add under `[filter_remote]` (place above any Apple direct remote filters):
```ini
https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/quantumult-x/apple-intelligence-hk.list, tag=Apple Intelligence, force-policy=AppleAI, update-interval=86400, opt-parser=false, enabled=true
```
*(Replace `force-policy=AppleAI` with your target policy name; `force-policy` overrides the policy suffix in each rule line.)*

---

### 5. Clash / Mihomo / Stash

Add to `rule-providers` and `rules`:
```yaml
rule-providers:
  apple_intelligence_hk:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/clash/apple-intelligence-hk.yaml"
    path: ./ruleset/apple_intelligence_hk.yaml
    interval: 86400

rules:
  # Ensure this rule appears before GEOSITE,apple / MATCH
  - RULE-SET,apple_intelligence_hk,AppleAI
```
*(Replace `AppleAI` with your proxy group name.)*

---

### 6. sing-box

Reference in `route.rule_set` and `route.rules`:
```json
{
  "route": {
    "rule_set": [
      {
        "tag": "apple-intelligence-hk",
        "type": "remote",
        "format": "source",
        "url": "https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/sing-box/apple-intelligence-hk.json",
        "download_detour": "proxy"
      }
    ],
    "rules": [
      {
        "rule_set": "apple-intelligence-hk",
        "outbound": "AppleAI"
      }
    ]
  }
}
```
> If your sing-box client requires compiled `.srs` binaries, download `rules/sing-box/apple-intelligence-hk.json` and run `sing-box rule-set compile apple-intelligence-hk.json`.

---

## Rule Coverage

Includes **26 core rules** (12 `DOMAIN`, 13 `DOMAIN-SUFFIX`, and 1 `DOMAIN-KEYWORD`), covering:
- **Siri & Apple Intelligence Endpoints**: `guzzoni.apple.com`, `api-siri-prod.apple.com`, `seed.siri.apple.com`, `smoot.apple.com`, and keyword `siri`
- **Private Cloud Compute / Apple Relay / Mask**: `apple-relay.*`, `mask*.apple-dns.net`, `mask*.icloud.com`, `cp4.cloudflare.com`, `apple-carry-relay.cloudflare.com`
- **Apple Location & Status Helpers**: `gspe1-ssl.ls.apple.com`, `ls.apple.com`, `gateway.icloud.com`, `probe.icloud.com`, `metrics.icloud.com`, `wps.apple.com`, `apps.mzstatic.com`

---

## FAQ

1. **Why is Apple Intelligence still unavailable after adding the ruleset?**
   - **Rule order**: Your config likely has a broad `APPLE` `DIRECT` rule (such as `GEOSITE,apple,DIRECT`) placed **before** this ruleset. Move this ruleset to the top.
   - **Node region**: Make sure the bound proxy group does not use Hong Kong, Mainland China, or another unsupported region.
   - **Refresh state**: Toggle Airplane Mode or restart your device after updating rules and switching nodes.

2. **Does this affect App Store downloads, iCloud backups, or local apps?**
   - No. Only Siri, Apple Relay/Mask, and related location/status domains are matched; all other traffic continues to follow your existing rules.

---

## License

Released under the [MIT License](LICENSE). Issues and Pull Requests are welcome.
