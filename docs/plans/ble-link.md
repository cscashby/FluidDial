# BLE link between FluidNC and FluidDial

Replace the wired UART between the FluidNC controller and the FluidDial pendant with
Bluetooth Low Energy, using the radios already built into both boards. The hard
requirement is that this must not degrade FluidNC's real-time motion performance.

## Why BLE (and not Classic)

The two boards force the choice:

| Board | MCU | Bluetooth radio | What the firmware does today |
|-------|-----|-----------------|------------------------------|
| Controller | original ESP32 | Classic + BLE | Classic SPP only (`bt` build); no BLE |
| Pendant | ESP32-S3 | BLE only | UART and WiFi/TCP; no Bluetooth |

FluidNC's existing Bluetooth is Classic SPP, but the S3 in the pendant has no Classic
radio, so the two can't meet there. They can both meet on BLE, which the original ESP32
also has — FluidNC just doesn't expose it yet. So the link is BLE, with a new BLE
channel added to FluidNC and a BLE central client added to FluidDial.

Adding an external radio module to the pendant was considered, but most are bulky and
defeat the point of a tidy wireless pendant. Using the BLE radio already in both boards
is the right approach, at least for a first test.

## Transport

FluidNC is the GATT peripheral; FluidDial is the central that scans and connects. The
link carries the existing GRBL byte stream as-is — BLE is just a pipe, the same way the
UART is now, so neither side's protocol changes.

The service is the Nordic UART Service (NUS), the usual choice for serial-over-BLE:

- RX characteristic (`6E400002-…`): central → FluidNC, write.
- TX characteristic (`6E400003-…`): FluidNC → central, notify.

## Keeping motion performance intact

This is the whole point of the exercise, so it drives several decisions:

- Step generation runs on core 1 from an IRAM timer ISR, with pulse timing handed off
  to the RMT hardware. The BLE host stack runs on core 0, where all comms already live
  (`SUPPORT_TASK_CORE`). That separation already exists; BLE just rides on it.
- Use NimBLE rather than Bludroid. Its RAM footprint is much smaller, and in the BLE
  build we release the Classic-BT memory (`esp_bt_mem_release(ESP_BT_MODE_CLASSIC_BT)`).
  The result is more free RAM for the planner and segment buffers than the existing
  `bt` build, and roughly on par with `wifi`.

No radio is literally free — it costs some core-0 time and RAM — but step timing should
be untouched and buffer headroom preserved. The bench test below is what actually
confirms that, rather than taking it on faith.

## How the switch works in FluidNC

FluidNC picks its radio at build time: `wifi`, `bt`, and `noradio` are separate,
mutually exclusive environments. There's no runtime radio selector, and adding one is a
much larger change that's out of scope here. So BLE follows the same two-layer pattern
Classic BT already uses:

- **Build:** a new `ble` (and `ble_s3`) environment that compiles the BLE module in,
  mirroring `bt`.
- **Runtime:** `$BLE/Enable=on|off` and `$BLE/Name=<name>`, stored in NVS, mirroring
  Classic BT's `ESP141`/`ESP140` settings (BLE gets new numbers, `ESP142`/`ESP143`).
  Once flashed with the `ble` build, it's toggleable without reflashing.

Choosing BLE vs WiFi vs none stays a build-time decision, as it is for every radio
today.

## FluidNC work

This mirrors the existing Classic-BT module almost beat for beat.

- A `BLEConfig` module plus a `BLEChannel : public Channel`, modeled on
  `FluidNC/src/BTConfig.{h,cpp}`.
  - Inbound NUS writes go into the channel RX buffer; respect `rx_buffer_available()`
    for flow control.
  - Outbound channel data is split into MTU-sized TX notifications.
  - Register into `allChannels` on connect, deregister on disconnect — the same
    lifecycle as `BTChannel`.
- NimBLE-Arduino dependency and the standard NUS UUIDs.
- Negotiate a larger ATT MTU (~247 bytes) with data-length extension.
- Settings `BLE/Enable` (`ESP142`, on/off) and `BLE/Name` (`ESP143`, validated like
  `BTNameSetting`), NVS-backed.
- `platformio.ini`: a `common_ble` section and `ble` / `ble_s3` environments;
  `ModuleFactory` registration for the module; `VARIANT="ble"` in the `[VER:]` report.
- Connection is open (no bonding) for now, filtered by NUS service UUID and device
  name. Bonding and passkey pairing can come later.

## FluidDial work (first pass: BLE only)

- A `BLEConnection.{cpp,h}` modeled on `src/WiFiConnection.cpp`: NimBLE central, scan
  filtered by NUS UUID and name, connect, subscribe to TX notifications, write to RX.
  Reuse the WiFi side's ring-buffer approach (~2 KB RX), drained per loop iteration.
- Hook into the existing `fnc_putchar`/`fnc_getchar` dispatch in
  `src/SystemArduino.cpp` as the transport for this build.
- Reconnect/escalation logic along the lines of the existing boot handshake in
  `src/FluidNCModel.cpp`.
- Minimal scan/connect/reconnect UI, reusing the patterns from `WiFiSetupScene`.

No transport-switcher UI in this pass — BLE is the transport for this build. Runtime
UART/WiFi/BLE switching on the pendant can come later.

## Traffic and timing

| Traffic | Rate / size | Over BLE |
|---------|-------------|----------|
| Status `?` | every 500 ms, ~200–400 B | ~2 notifications |
| Jog `$J=…` | every 30 ms, ~20–50 B | one packet |
| Jog cancel `0x85` | immediate | one packet |
| File / preferences list | 5–10 KB burst | many notifications; slower than UART but fine |

Aim for a ~15 ms connection interval so jogging stays responsive. Bulk transfers like
file listings are slower than the 1 Mbps UART, but well inside acceptable for a pendant.

## Out of scope for now

- Runtime WiFi/BLE switching in one binary (FluidNC has no runtime radio switch).
- A transport-switcher UI on the pendant.
- BLE bonding / passkey pairing.
- OTA over BLE, multiple pendants at once, WebUI over BLE.

## Testing

FluidNC:

- Build the `ble` environment, confirm it advertises, connect with a generic BLE tool
  (e.g. nRF Connect) to NUS, send `?`, and check a status report comes back.
- Toggle `$BLE/Enable` and `$BLE/Name` at runtime and confirm they persist across a
  reboot.
- The performance check that matters: run a long, dense G-code job while connected and
  compare planner/segment buffer headroom against the `noradio` build, watching for
  buffer-starvation warnings. Scope a step pin to confirm there's no added jitter.

FluidDial:

- End to end: connect to FluidNC, check status updates, jog feel, file listing, and
  reconnect after a controller power cycle.

## Delivery

Two PRs. The FluidNC channel is the larger, novel piece and goes first; the FluidDial
client largely mirrors the existing WiFi transport.
