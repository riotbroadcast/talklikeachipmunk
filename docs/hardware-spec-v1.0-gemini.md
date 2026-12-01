# Design Specification: "Talk Like A Chipmunk" Portable Party Unit (v1.0)

> **Source:** Draft proposed by Gemini for future consideration and discussion.
> This is a starting point for thinking about a physical hire unit; nothing here
> has been built, tested, or committed to.

**Project:** Self-Contained, Battery-Powered Pitch-Shifting Party Lectern
**Target Market:** Brisbane DIY Dry-Hire Kids' Parties & B2B Event Hire
**Key Design Constraints:** Under 20 kg total weight (target: **16–18 kg**), sedan-boot friendly, zero user-accessible tuning knobs, 3–6 hour park-party battery runtime, idiot-proof operation.

## 1. Mechanical & Enclosure Design

* **Form Factor:** Freestanding kids' lectern where the lower pedestal doubles as the ported/sealed speaker enclosure.
* **Material:** **12 mm structural birch or marine plywood** (lighter and more impact-resistant than MDF). Reinforce with heavy-duty metal corner protectors, rubber feet, and a recessed side carry handle.
* **Target Weight:** **15–17 kg** (base unit) + **1–2 kg** (battery) = **16–18 kg total** (strictly under Uber Direct's 20 kg limit).
* **Service Access:** Lockable rear hatch for battery swapping and internal maintenance.
* **User Controls (Minimalist):**
  * 1x Recessed Master Power Switch (illuminated).
  * 1x Recessed Master Volume Knob (hard-limited in software so it cannot clip or blow the speaker).
  * 1x Bluetooth Pairing Button (or auto-discoverable A2DP sink named `TalkLikeAChipmunk`).

## 2. Audio, Microphone & DSP Architecture

* **Microphone (Ditching Push-to-Talk):**
  * **Capsule:** Rugged **dynamic cardioid microphone** (e.g., SM58-style head) to reject ambient party noise and prevent feedback howling.
  * **Mount:** **450–500 mm heavy-duty bendable gooseneck** bolted directly to a slanted lectern top flange (adjusts easily from toddler to adult height). *Upgrade option for heavy abuse: recessed telescoping mic-stand clutch.*
* **DSP & Bluetooth Brain:**
  * **Hardware:** **Raspberry Pi 4 Model B (2GB)** + compact USB XLR Audio Interface (e.g., Behringer UM2/UMC22) for low-latency mic preamping.
  * **OS:** Raspberry Pi OS Lite configured with a **read-only filesystem** (prevents SD card corruption when power is switched off abruptly).
  * **Audio Routing:** PipeWire or JACK running headless on boot.
  * **DSP Chain:**
    1. **Noise Gate** (keeps mic completely muted until a child speaks, eliminating open-mic feedback).
    2. **Real-Time Pitch Shifter** (Rubber Band or Calf Pitch plugin tuned for chipmunk formants).
    3. **Hard Brickwall Limiter** (protects the speaker and kids' ears from screaming).
  * **Background Music:** PipeWire simultaneously accepts **Bluetooth A2DP audio** from a parent's phone and mixes it cleanly into the amplifier at a balanced background level.
* **Amplifier & Speaker:**
  * **Amp:** 100W Class-D Mono/Stereo board (**TPA3116D2** or **TPA3255**).
  * **Driver:** **8" Full-Range PA Driver** (with whizzer/phase cone, e.g., SB Acoustics SB20FRPC30-8) or **8" 2-Way Coaxial PA Driver** (80–100W RMS). Delivers crisp intelligibility in the 2 kHz–8 kHz chipmunk vocal band plus solid mid-bass for party music from a single cutout.

## 3. Power System Design (Park Party Battery)

* **Power Draw:** ~25–35W average at party volume (requires ~180–250 Wh for a safe 5–6 hour buffer).
* **Recommended Architecture:** **Swappable 18V Power Tool Batteries** (e.g., Ozito PXC 18V 5.2Ah or 4.0Ah from Bunnings).
  * *Why:* Avoids building a 240V mains charger inside a wooden box (eliminating Australian electrical compliance/test-and-tag headaches), keeps chargers at home, and allows instant battery swaps between hires.
  * **Runtime:** ~3 hours per 5.2Ah battery (94 Wh); ~6 hours with dual batteries.
  * **Wiring:**
    * Mount an 18V battery dock adapter inside the rear hatch.
    * Wire a **Low-Voltage Disconnect (LVD) module** set to **15.0V** immediately after the dock (prevents over-discharging and killing batteries if left switched on).
    * Run the **Class-D Amp** directly off the 18V rail.
    * Run a **DC-DC Buck Converter (18V to 5V 3A)** to power the Raspberry Pi 4.
* **Alternative Option (Set-and-Forget):** Internal **12V 20Ah LiFePO4 battery** (~2.1–3.0 kg, 7–8 hrs runtime) charged via an external Anderson/XLR port with an external 12V LiFePO4 charger.

## 4. Bill of Materials (Estimated Per Unit — AUD)

| Component | Local AU Prototype Source | Local AU Cost | International Bulk (AliExpress/Alibaba) |
|---|---|---|---|
| **Lectern Enclosure** (12 mm ply, glue, paint, hardware) | Bunnings | $90 – $120 | $45 – $70 (flat-pack kiosk) |
| **Raspberry Pi 4 (2GB)** + microSD + heatsink | Core Electronics / Pi Australia | ~$110 – $130 | $40 – $65 (Orange Pi / Pi 4) |
| **USB XLR Audio Interface** (e.g., Behringer UM2) | StoreDJ / Mannys / Amazon AU | $65 – $95 | $25 – $40 |
| **Class-D Amp Board** (TPA3116D2/TPA3255) | Jaycar / Wagner / eBay AU | $30 – $50 | $15 – $25 |
| **8" Coaxial / Full-Range Speaker Driver** | Wagner Online / Speakerbits | $80 – $110 | $30 – $50 |
| **Dynamic Cardioid Mic + 450 mm Gooseneck** | Jaycar / Wagner / Mega Music | $50 – $95 | $18 – $30 |
| **Battery System** (2x Ozito 18V 4Ah–5.2Ah + Charger + Dock + LVD + 5V Buck) | Bunnings / eBay AU | $150 – $220 | $90 – $140 |
| **Misc. Hardware** (switches, grille, XLR mount, wire) | Jaycar / Altronics | $40 – $55 | $15 – $25 |
| **TOTAL BUILD COST (Battery-Powered)** | **Est. Weight: 16–18 kg** | **~$615 – $875 AUD** | **~$278 – $445 AUD** *(ex. shipping)* |

## 5. Commercialization, IP & Logistics Plan

* **IP Protection:**
  * Register **"Talk Like A Chipmunk"** and logo as a **Trademark** with IP Australia (Class 41 for entertainment/party hire; add Class 9/28 if selling hardware later).
  * Skip patents (pitch-shifting is prior art); consider a **Registered Design** only if the physical lectern silhouette becomes uniquely iconic.
* **Go-To-Market Business Model:**
  1. **Phase 1 (Local Dry-Hire):** Rent units for $120–$200/weekend. Pays off hardware in 5–8 hires.
  2. **Phase 2 (Partner Distribution):** Partner with Brisbane jumping castle, soft-play, and photo booth operators to offer it as an upsell add-on (20–30% commission) — they handle delivery in their existing weekend vans.
  3. **Phase 3 (B2B Turnkey Sales):** Sell complete, bulletproof units ($1,500–$3,000+) to party hire companies interstate.
* **Hands-Off Courier Logistics (Brisbane Metro, 10 km Radius):**
  * **Weekend Couriers (Sat/Sun):** Use **Sherpa** or **GoPeople** ($60–$110 round trip). *Note: Uber Direct enforces a strict 20 kg weight cap and $500 value limit.*
  * **Cost-Saving Hack:** Default to **Friday afternoon drop-off / Monday morning pickup** to unlock cheaper weekday courier rates ($40–$50 round trip) and avoid weekend surcharges.
  * **Operational Safeguards:** Take a $100–$200 refundable security bond, include a laminated packing checklist inside the lid, and require a quick SMS photo of the packed unit at the front door before dispatching the return courier.

---

## Updates / decisions in progress (Stephen, Dec 2026)

- **Microphone candidate:** [Redback C0363](https://www.altronics.com.au/) dynamic cardioid mic — cheap, locally stocked, rugged enough for kid abuse. Replaces the SM58-style placeholder in §2. Still to confirm: output level and whether the UM2 preamp has enough gain.
- **User controls (parent-only, hidden under the device):** replace the three separate controls in §1 with a **single USB-HID rotary encoder + push-button** module (e.g. a small "knob" board that enumerates as a HID device on the Pi). Interaction model:
  - **Rotate** → master volume.
  - **Press + rotate** → pitch shift, clamped to **−12 to +12 semitones**.
  - **Long-press** → mute / un-mute (or power soft-toggle).
  - Mounted on the underside so kids can't fiddle; parents reach under to tweak.
- Implication: the DSP chain in §2 needs a tiny HID listener daemon that maps encoder events to the pitch-shifter and amp-volume stages.

## Open questions / things to discuss later

- Does the Redback C0363 have enough output for the UM2's preamp, or do we need an inline booster (e.g. Cloudlifter clone)?
- Which specific HID encoder board to use? Options: an Arduino Pro Micro / RP2040 flashed as an HID keyboard+consumer-control device, or an off-the-shelf "macro knob" (cheap on AliExpress). Pro Micro gives us full control over the event map.
- Is the gooseneck actually tough enough for kids, or do we need the telescoping clutch version from day one?
- Latency budget for the Pi 4 + USB interface + Rubber Band chain — is it under ~20 ms end-to-end? Worth prototyping before committing to this stack.
- Do we want a "chipmunk / robot / monster / deep voice" selector on the back for variety, or stay strictly one-trick for simplicity?
- Fete/school-fair version: does the hire unit double as the fete booth, or do we build a bigger mains-powered version for that?
- Insurance / public liability for hire — needs costing.
- Branding on the physical unit: reuse the poster artwork as a vinyl wrap on the lectern front?
