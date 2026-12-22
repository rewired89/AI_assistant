# Roadmap

- [x] Phase 0 architecture docs, repo, protocol schema (sim-level)
- [x] Phase 1 skeleton: config validation, tests, interfaces
- [~] Phase 4 protocol: codec, auth, simulated device, client done; wss transport + reconnect done (sim, loopback); binary audio frames done (sim); secret provisioning + rotation done (sim); OTA (signed A/B, trial, auto rollback) done (sim)
- [~] Phase 5 power: state machine + persistence in simulator only; real hardware and measurements pending
- [ ] Phase 2 minimal physical device (blocked on board)
- [~] Phase 3 sprite engine: sprite format + browser pixel editor + preview done (desk rig only); device renderer and screen specs need the board
- [~] Phase 6: tamagotchi state model + behavior engine done (tested); onboarding done (tested, scripted); routine recognition + spoken memory control done (tested)
- [~] Phase 7 memory: store, vault, retention, extraction rules done; LLM extractor and a friendly review UI pending (CLI review tool exists)
- [~] Phase 8 voice: pipeline + fakes done and tested (sim, loopback TLS); LLM responder + proactive speech done against fakes + stub server; real STT/TTS/LLM runs, wake word pending
- [~] Phase 9 psychology engine: implemented + synthetic-scenario tests; NEEDS clinician review before real use
- [~] Part XVII Daily Psychology Discoveries: engine, validation, delivery, voice controls done (sim); 6 entries verified at abstract level, needs owner spot-check and more entries
- [~] Productivity (voice notes, dictation, lists, phone app): notes + lists + phone app + journal tab done (sim/HTTP); reminders done (sim/HTTP, `docs/reminders.md`); audio notes, OS notifications next
- [ ] Phase 6 rest, 7 memory, 8 AI + voice, 9 psychology, 10 personality tuning, 11 art, 12 Cubone on same core

Next concrete steps: (1) board arrives: fill `hardware.md`, dump flash; (2) WebSocket+TLS transport with the same tests; (3) tamagotchi state model with bounded decay and persistence tests; (4) memory store with consent and deletion.

## After the board bring-up (next steps, in priority order)
Status: buttons, screen, touch, sprites, sleep, speaker, mic, voice loop all ran on the real board with the owner. Still a desk rig, not a gift.
1. **Where does the host live?** DECIDED (owner, direction not final): on HER MacBook Air (M1, RAM unverified, maybe 16 GB) on her home Wi-Fi, so nothing is exposed to the internet and the robot reaches it over the LAN. Her data stays on her machine under her passphrase; the owner keeps maintenance through signed update packs she approves, NOT remote access to her data. Open risks: Mac sleeps/lid closed = robot offline; host code untested on macOS/Apple Silicon; needs a one-click installer (she has no terminal); Wi-Fi discovery by name (mDNS) instead of a fixed IP; model speed and memory unmeasured on her Mac. First step: one test session on her Mac (check_llm timing, Whisper, Kokoro). Original options were: The robot dials the host over Wi-Fi. If she lives elsewhere, the robot cannot reach the Minisforum without a decision: (a) router port-forward + dynamic DNS (breaks under CGNAT), (b) a VPN (WireGuard on the board, or a relay), or (c) a small host at her home. Blocks everything below. OWNER DECISION NEEDED.
2. **Wi-Fi setup without a computer.** FIRST VERSION WRITTEN (firmware v0.11, setup hotspot + phone page, untested on the board). Still open: the device key lives in flash unencrypted; the host certificate must match the typed address; no multi-network list. Wi-Fi name/password and device key are compiled in. She needs a way to join her own Wi-Fi (setup hotspot or phone page), and the key must not sit unencrypted in flash (NVS/flash encryption UNVERIFIED).
3. **Host as a service.** `python -m tools.deploy service --config deploy/companion.yaml` writes a systemd unit that runs from the repo folder with the .venv python (the unit from `init` assumed an installed package). Installing it on the Minisforum is the owner's next test.
4. **Reliability.** ES7210 mic sometimes starts quiet or NACKs (restart rather than retry), reconnect after Wi-Fi loss, watchdog.
5. **Reply speed.** About 6 to 8 s now; target 3 s: speak the first sentence while the rest is written, smaller or quantized model, faster TTS.
6. **Power.** A 200 mAh LiPo (602025) was found inside the case, unplugged, and its plug does not fit the board's MX1.25 BAT socket (see docs/hardware.md, Battery found). Needs a matching MX1.25 battery or adapter with VERIFIED polarity, then a bring-up test (charge flag, ADC, unplug USB, GPIO2 gate). Earlier note: Until verified, USB power only; never drive the battery gate (GPIO2) low.
7. **Case/enclosure**, clinician review of psychology scripts, privacy review (her data lives on the owner's machine: consent and who can read it).

### Using her outside the house (idea, nothing built, all UNVERIFIED)
The board is Wi-Fi only. Outside she would join her phone's hotspot (needs multi-network Wi-Fi setup on the board). Ways to reach the host:
- **She carries the Mac**: robot and Mac on the same phone hotspot. No tunnel, but the Mac must be with her and awake.
- **Home host + relay**: a small rented server forwards raw TCP to her home machine over a tunnel that the home machine opens outward (works behind CGNAT). TLS stays end to end (pinned CA on the board), so the relay only sees encrypted bytes. Needs an always-on home host (a sleeping laptop is offline).
- **Third-party tunnel services that terminate TLS** (e.g. Cloudflare Tunnel) are easier but see her audio in plain form at their edge: not recommended for her private content.
- **Cellular** needs a different board/module and a data plan: not planned.
Also needed: a battery (none detected, capacity unknown), and an offline mode (face and touch work locally; voice does not). Auth stays as today: per-device key, HMAC before anything else, rate limits.
