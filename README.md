# Phone Harness × Claude Code — Setup Guide

Companion giveaway page for **@kiru.tech** (Katalyst Productions) Reel 018 (*"Claude Code can now use your phone for you"*).

- **Live Guide:** `https://skillahollic.github.io/claude-code-phone-harness/`
- **Official Phone Harness Repo:** https://github.com/phone-harness/phone-harness (MIT License)
- **Official Website:** https://phone-harness.com

## Official Setup Prompt (paste into Claude Code)

```text
Install or upgrade phone-harness to the latest stable version with uv using Python 3.12, register the skill from `phone-harness skill`, then read https://github.com/phone-harness/phone-harness/blob/main/onboarding.md and walk me through it. Follow https://github.com/phone-harness/phone-harness/blob/main/install.md if setup or connection fails.
```

## Quick Summary (Verified 2026-12-30)

- **Local Phone Harness CLI:** 100% free & MIT open source — works on your own iPhone or Android with no jailbreak, no Xcode, and no app installed on the phone.
- **iPhone (Mac — Recommended):** macOS 15+ with Apple iPhone Mirroring paired to an iOS 18+ iPhone (+ Accessibility & Screen Recording permissions). Experimental Windows/Linux personal iPhone support is also available via BetterMirroring.
- **Android (Mac / Windows / Linux):** `adb` over USB debugging or Wi-Fi Wireless debugging (`phone-harness android pair CODE`).
- **Phone Harness Cloud (Optional):** New accounts start with $5 free credit (100 free Cloud Android minutes at 5¢/min); Plus Cloud Android is $20/mo; dedicated real Cloud iPhones start at $64/mo annual ($80/mo monthly).
- **Claude Code Requirement:** Requires a paid Claude plan (Pro / Max / Ultra / Team / Enterprise) or pay-as-you-go Anthropic API credits (`ANTHROPIC_API_KEY`). Phone Harness also works with Codex, Grok Bot, Hermes Agent, and OpenClaw.
