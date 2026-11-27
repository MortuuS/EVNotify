# Opel Ampera-e 2018 / ELM327 Bluetooth – testplan

## Scope

This branch adds a first-pass shared OBD implementation for the 2018 Opel Ampera-e / Chevrolet Bolt EV. The selected manufacturer-specific requests are based on the 2018-compatible signal definitions and response examples in [OBDb/Chevrolet-Bolt-EV](https://github.com/OBDb/Chevrolet-Bolt-EV).

This is a test candidate, not a validated vehicle profile. The test data below validates decoding arithmetic only; it does not prove that every 2018 Ampera-e ECU responds to every request.

## 2018 request sequence

The app uses ISO 15765-4 CAN, 11-bit / 500 kbit/s (ELM protocol 6), with headers enabled.

| ELM request | ECU | Intended signal |
|---|---|---|
| `ATSH7E0` then `015B` | 7E0 / response 7E8 | Display SOC |
| `ATSH7E4` then `22432F` | 7E4 / response 7EC | Battery SOC |
| `22432D` | 7E4 / 7EC | Battery pack voltage |
| `224349` / `22434A` | 7E4 / 7EC | Maximum / minimum pack temperature |
| `2241A4` | 7E4 / 7EC | Battery coolant temperature |
| `224424` | 7E4 / 7EC | DC charge-port current |
| `224372` | 7E4 / 7EC | Charge-port door status |

The 2024+ charger requests `436C`, `4368` and `4369` are intentionally not used for the 2018 profile.

## Decoder reference vectors

These are published OBDb test responses for the 2017 command fixtures. They are useful parser vectors and are adjacent-year reference data, not a substitute for a 2018 Ampera-e capture.

| Response | Expected decoded value |
|---|---|
| `7E803415B7B` | SOC display = 48.23529% |
| `7EC0462432F8B` | BMS SOC = 54.5098% |
| `7EC0562432D0298` | Pack voltage = 345.28 V |
| `7EC0462434940` | Maximum pack temperature = 24 °C |
| `7EC0462434A3E` | Minimum pack temperature = 22 °C |
| `7EC046241A436` | Battery coolant temperature = 14 °C |
| `7EC056244248000` | DC charge-port current = 0 A |
| `7EC05624424A09B` | DC charge-port current = 65.21094 A |
| `7EC056243720001` | Charge-port door status = 1 |

## Vehicle test procedure

1. Park safely, select P, apply the parking brake and keep the vehicle stationary. Do not perform initial diagnostics while driving.
2. Use a stable 12 V supply; avoid repeated ignition cycling if the 12 V battery is weak.
3. Pair the ELM327 with Android and confirm EVNotify can connect to its Bluetooth serial service.
4. Connect with the car awake. Record the ELM327 make/model, firmware string (if available), and whether the dongle is a known genuine adapter or a low-cost clone.
5. Capture the raw ELM prompt responses for each request in the sequence above. Preserve ECU headers and error replies such as `NO DATA`, `CAN ERROR`, `STOPPED` and `?`.
6. Compare EVNotify values with the vehicle dashboard and, where safe, a known-good OBD application. Do not infer a charging-port connection from the port-door status: it reports the door, not cable presence.
7. Repeat once while AC charging and, only if available and safe, once during DC charging. Record whether SOC, voltage, temperature and current values update plausibly.
8. Stop testing if the dongle or vehicle reports repeated communication errors, if the adapter becomes hot, or if vehicle warnings appear.

## What to attach to a test report

- Model year and market (EU Ampera-e).
- ELM327 brand/model and firmware version.
- Android version and EVNotify build/branch.
- Raw responses for `015B`, `22432F`, `22432D`, `224349`, `22434A`, `2241A4`, `224424`, and `224372`.
- Whether the car was awake, READY, AC charging, DC charging, or not charging.
- Dashboard SOC and any discrepancy observed.

## Known limitations / next engineering work

- The profile has not yet been exercised on a physical 2018 Ampera-e.
- The polling loop currently polls one request per ELM prompt; adapter timeout behavior and ECU wake/sleep behavior still need vehicle testing.
- Charging state and calculated power are provisional and must be checked against real charge sessions and signal polarity.
- Port-door status is not cable-connected status.
- Battery capacity and charge-rate constants remain the existing app defaults and may not match every vehicle or battery condition.
- Before distributing a product using OBDb signal data, follow the upstream project's request to contact support@clutch.engineering and confirm applicable attribution/share-alike obligations.
