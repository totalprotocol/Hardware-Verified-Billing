
# Sentinel Core – Black Box Integration Kit  
## Hardware‑Verified Billing for 5G/6G Non‑Terrestrial Networks (NTN)

**You don’t buy the chip. You buy the keys to the kingdom.**  
Get instant access to our encrypted **Black Box** – a complete set of integration files, binary blobs, documentation, and licenses that let you deploy Sentinel Core inside your own infrastructure.

[![License: Commercial Subscription](https://img.shields.io/badge/License-Commercial%20Subscription-red)](https://github.com/totalprotocol/sentinel-core)
[![ESA ARTES Compatible](https://img.shields.io/badge/ESA%20ARTES-Compatible-blue)](https://www.esa.int)
[![GSMA Foundry Ready](https://img.shields.io/badge/GSMA%20Foundry-Ready-orange)](https://www.gsma.com/foundry)

---

## 📡 What is Sentinel Core? (In Plain English)

Today’s satellite internet and hybrid 5G+space networks have a huge problem: **nobody can trust the bill**.

- Software can be hacked.
- Location data can be faked.
- Operators lose **15–20% of revenue** to fraud and errors.

**Sentinel Core fixes this forever.**  
It is a tiny hardware logic module (a *bulletproof accountant*) that lives inside your network equipment. It stamps every single data session with a **cryptographic proof** – like an unbreakable receipt – that says:

> *“This user really consumed exactly X MB, from this location, at this quality of service.”*

The proof is **zero‑knowledge** – it reveals nothing about *what* you did, only *how much* you owe. And because it’s burned into silicon, nobody – not even an insider – can fake it.

---

## 🧠 What You Get – The Black Box

We do **not** sell the chip. We sell **access to the complete integration package** that turns your existing hardware into a Sentinel Core‑powered system.

When you purchase a subscription, you receive an encrypted ZIP archive (the **Black Box**) containing:

```
sentinel_core_blackbox/
├── firmware/
│   ├── sentinel_core_bitstream.bit      # FPGA bitstream (Xilinx, Intel)
│   ├── asic_firmware.bin                # For rad‑hard ASIC (NDA)
│   └── checksums.sha256                 # Integrity verification
├── docs/
│   ├── integration_guide.pdf            # Step‑by‑step, 50+ pages
│   ├── api_reference.pdf                # Attestation & verification API
│   ├── deployment_checklist.pdf         # Go‑live checklist
│   └── tvla_certification_report.pdf    # Side‑channel test results
├── software/
│   ├── libsentinel_verifier.so          # Verification library (C/Python)
│   ├── orchestrator_demo.py             # Dynamic pricing example
│   └── cli_tools/                       # verify, flash, monitor
├── licenses/
│   ├── enterprise_license.pdf           # Your perpetual license (node‑locked)
│   └── evaluation_license.pdf           # 90‑day trial terms
└── support/
    ├── telegram_bot_qsg.pdf             # How to use @tec_support_bot
    └── escalation_matrix.pdf            # 24/7 human support
```

> **No source code of the core is provided.** You get **binary blobs, documentation, and integration tools** – everything you need to deploy, but the secret sauce stays in the Black Box.

---

## 🚀 Why Buy Access to the Black Box?

| Your Benefit | What It Means |
|--------------|----------------|
| **Immediate time‑to‑market** | No 2‑year R&D. Download, flash, integrate – live in weeks. |
| **Lower risk** | Pre‑certified for 3GPP, ESA radiation standards, TVLA side‑channel immunity. |
| **Predictable cost** | Fixed annual subscription per node (gNB). No surprise engineering bills. |
| **Continuous updates** | New bitstreams, security patches, and certification renewals included. |
| **24/7 support** | Telegram bot + human engineers. We help you integrate. |
| **Legal coverage** | Full commercial license with indemnification. |

---

## 💰 Subscription Plans (Pay per node / per gNB)

All plans include **instant Black Box download**, documentation, and support.

| Plan | Price (€/year) | Best for | What’s Inside |
|------|----------------|----------|----------------|
| **Evaluation** | €0 (90 days) | Proof‑of‑concept | 1 node, 1k sessions/day, community support |
| **Enterprise** | €4,900 | Terrestrial gNBs | Unlimited sessions, 24/7 Telegram support, TVLA‑certified |
| **Space‑grade** | €14,900 | LEO/MEO satellites | Rad‑hard binary + offline store‑and‑forward |
| **Moonlight** | €49,900 | Lunar / deep space | Custom radiation spec, extended temperature, priority support |

**Bulk discounts** for >100 nodes.  
**Academic / research** – free non‑commercial license (email from .edu domain).

---

## 🧪 Trial Program – Test Sentinel Core Before You Buy

We offer three trial levels to match your technical needs and business stage.  
**All trials include full Black Box access** (binaries, docs, SDK) but with **time‑ or feature‑limited** binaries.

> **Important:** To prevent reverse engineering and protect our IP, every trial requires signing a **Standard Evaluation Agreement** (SEA) and proof of corporate identity.

### Trial Level 1 – Sandbox (Free, 30 days)

**Best for:** Developers, researchers, early POC.

| Feature | Details |
|---------|---------|
| **What you get** | Python emulator of Sentinel Core (software‑only), full API docs, test vectors, integration examples |
| **Hardware required** | None (runs on any Linux x64) |
| **Limitations** | ❌ No hardware acceleration (slow attestations: ~50 ms)<br>❌ No side‑channel protection<br>❌ No offline store‑and‑forward<br>✅ Full API compatibility |
| **Goal** | Let your team write and test integration code without buying FPGA boards. |

**How to get it:**  
Email `totalprotocol@proton.me` with “Sandbox Trial” + your .edu or corporate email. You will receive a Docker image and a 30‑day license key.

### Trial Level 2 – Lab Trial (Safe, 90 days)

**Best for:** Operators with FPGA testbeds (Xilinx, Intel) who want real performance numbers.

| Feature | Details |
|---------|---------|
| **What you get** | Time‑limited FPGA bitstream (90 days), full SDK, integration guide, Telegram support |
| **Hardware required** | Your own FPGA board (RFSoC, Agilex, etc.) |
| **Limitations** | ⏱️ Bitstream stops working after 90 days (no hidden backdoors – the logic simply refuses to sign attestations)<br>❌ No radiation‑hardened version<br>❌ No Peltier thermal migration (emulated) |
| **Performance** | ✅ Full hardware speed: <1 ms attestation, >50k sessions/sec |
| **Support** | Private Telegram channel with @tec_support_bot |

**How to get it:**  
Send a signed **Standard Evaluation Agreement** (we provide template) and a short description of your test setup (FPGA model, gNB stack). We’ll reply within 24h with a download link and a unique bitstream locked to your FPGA’s ID.

### Trial Level 3 – Pilot (Paid Trial, 6–12 months)

**Best for:** Tier‑1 operators who want to run Sentinel Core on live network nodes (1–2 gNBs) before committing to fleet deployment.

| Feature | Details |
|---------|---------|
| **What you get** | Fully functional, time‑limited license (6–12 months) with **no performance limits** – includes rad‑hard binary, Peltier logic, offline mode |
| **Cost** | 30% of the annual Enterprise/Space‑grade license fee (credited toward final purchase) |
| **Support** | 24/7 dedicated engineer, weekly integration calls |
| **Deliverable** | At the end of Pilot, you receive a **full fraud analysis report** (see “The Hook” below). |

**Why pay for a trial?**  
Because you get real, business‑ready insights – not just a tech demo.

---

## 🔥 The Hook – Why Clients Convert After Trial

We built a **data‑driven conversion mechanism** into every trial (even Sandbox and Lab).

> *During the trial period, your Sentinel Core instance (even the emulator) collects anonymised statistics about attempted fraud, misrouted sessions, and billing discrepancies in your test traffic.*

At the end of the trial:
- **If you buy a full license** → You receive a **detailed forensic report** showing every anomaly detected during the trial, plus all historical ZK‑proofs (verifiable forever).
- **If you do not buy** → The data is permanently deleted (we don’t keep customer data after 30 days, by policy and by design).

**Result:** Your team gets actual proof of value *before* spending big money. And once you see how many billing errors Sentinel Core caught in your own testbed, you’ll want the production license to start saving real revenue.

---

## 📡 How to Get the Black Box (Including Trials)

1. **Choose your plan** (or trial level) and email **totalprotocol@proton.me** with:
   - Company name, country, use case.
   - Number of nodes (gNBs / satellites).
   - Desired plan (Evaluation / Enterprise / Space‑grade / Moonlight) or trial level.

2. **Sign the license** (PDF) – we’ll send it within 4 business hours.

3. **Pay** (only for paid plans and Pilot trial) via crypto (USDC, BTC) or wire transfer (EU bank account provided).

4. **Receive** a one‑time download link to the encrypted Black Box (password sent separately via encrypted channel).

5. **Flash & integrate** following the integration guide (≤ 1 week for a skilled team).

---

## 🛠️ Quick Integration Example (After You Get the Black Box)

```bash
# 1. Program an FPGA (e.g., Xilinx RFSoC)
./flash_sentinel.sh --bitstream sentinel_core_bitstream.bit --pcie /dev/xvc

# 2. Deploy the verifier library
sudo make install-libsentinel

# 3. In your 5G stack (srsRAN / Open5GS) – see integration guide
#    Add a hook to call `sentinel_attest(session_id, ...)`

# 4. Verify attestations
./verify_proof --proof session_123.bin --public-key pubkey.pem
```

Expected output:
```
Proof valid. Session attested: 156.3 MB downlink, beam 42, QoS=5.
No user data exposed. Fraud probability < 0.01%.
```

---

## 🧪 Certification & Compliance (Included in the Black Box Docs)

- **3GPP Releases 17, 18, 19** – transparent & regenerative payloads  
- **ESA ECSS‑Q‑ST‑60‑13C** – radiation tolerance (TID >50 krad)  
- **ISO/IEC 17825:2024** – TVLA side‑channel resistance (Level 4)  
- **NIST Zero Trust Architecture** – hardware‑rooted attestation  
- **GDPR / ePrivacy** – zero‑knowledge proofs, no user data exposure  

---

## 🤖 Support

- **Telegram bot:** [@tec_support_bot](https://t.me/tec_support_bot) – automated checks, licence status, and human escalation 24/7.  
- **Email:** totalprotocol@proton.me – for sales, legal, and custom integration.  
- **Response SLA:**  
  - Critical issues (billing down) → 1 hour  
  - Normal support → 12 hours  
  - Evaluation plan → best effort (community bot only)

---

## 🏆 Why This Is the New Industrial Standard

- **First hardware‑verified billing for NTN** – not a software patch.  
- **100% European technology stack** – Poseidon ZK‑hash, Peltier migration, X‑FAB/ST ASICs.  
- **Ready for ESA Moonlight** – offline billing for cis‑lunar economy.  
- **Proven performance** – <1 ms latency, >50k attestations/sec, <2 W in space.  

> *“You don’t need to own the chip. You just need the keys to the Black Box.”*

---

## 📄 License

The Black Box and its contents are **proprietary** and licensed, not sold.  
You may not reverse‑engineer, redistribute, or use without a valid subscription.  
See the `licenses/` folder inside the Black Box for full terms.

---

## ❓ Trial FAQ

**Q: Can I extend the trial if I need more time?**  
A: Yes, once. For Lab trial, extension is +30 days at 50% of the Pilot deposit. For Pilot, we negotiate based on progress.

**Q: Do you offer a free Pilot?**  
A: No. Pilot is paid because it involves dedicated engineering time and real network integration. However, the fee is 100% credited toward your first annual license.

**Q: What if the bitstream stops working mid‑test?**  
A: The timer is set to 90 days from first power‑up. We send a reminder 14 days and 7 days before expiry. If you need a few more days, request a short extension.

**Q: Can we run the trial on a live satellite?**  
A: No – only on ground testbeds. For in‑orbit trials, please contact us for a separate “Space Pilot” contract (ESA ARTES partners get priority).

---

## ⭐ Star this repo

If you believe that trust in telecom should be **physical, not negotiable**, star ⭐ this repository.  
Join the **TOTAL Protocol** consortium – we are building the backbone of the cislunar economy.

---

**Ready to stop losing revenue to fraud?**  
👉 **Email totalprotocol@proton.me** with your node count and use case.  
We’ll get you the Black Box within 24 hours.
```



