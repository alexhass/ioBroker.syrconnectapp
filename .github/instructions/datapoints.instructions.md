---
description: Objects, states, channels and writes of the devices
applyTo: "{main.js,lib/datapoints.js}"
---

# Objects and states

- A device is a `device` object whose id is its serial number (`deviceId()`: forbidden characters, dots and spaces become `_`), with `native.serialNumber`, `native.projectId`, `native.model` and the device kind (`dk`, `dkv`, `sbt`). Do not change the id format: scripts, visualizations and history settings of the users depend on it. A change needs a migration of the objects, see `migrations.instructions.md`.
- Every device has the channels of `CHANNELS` in `main.js`: `info` (`online`, `model`, `manufacturer`, `serialNumber`), `status` (sensors without category), `diagnostics` (sensors with the category diagnostic and the binary sensors), `settings` (selects and switches) and `controls` (buttons, the valve `getAB`, `updateAvailable`, `setUPG`). A new channel needs an entry in `CHANNELS`, otherwise `loadExistingDevices()` deletes its states at the next start.
- A state id is `<channel>.<key>` with the key in protocol spelling (`status.getFLO`, `settings.getPRF`, `controls.setALA`). Computed values get a suffix after the key (`getCND_class`).
- `buildDatapoints()` is the only place that decides which states a device gets. It honors the allowlists of the profile of the model (`profileOf()`); a loop that only checks `key in status` is a bug. Selects, switches, buttons and the valve exist only through a profile.
- A state that applies no longer (a key out of the allowlist, an inactive leak protection profile, another cartridge type) is not returned by `buildDatapoints()`; `updateDevice()` deletes it. A state that exists already (`ctx.existing`) is kept while its value is empty, so it does not flap.
- Every state has `type` (`number`, `string` or `boolean`, never `mixed`), `role`, `read`, `write` and a `name` in all languages (`translatedName()`); `unit` and `states` where they apply. `common.states` labels values in the system language (`stateLabels()`).
- Sensors are numbers when they have a unit, a state class, a precision or a numeric device class; text when they are `keepAsString`, have a text value function or are in `TEXT_SENSOR_KEYS`. A new sensor without unit whose values are text (a list, a name, an address, a date) goes into `TEXT_SENSOR_KEYS`.
- Roles: values by device class from `ROLES` (`value.flow`, `value.pressure`, ...), `info.status`, `info.firmware`, `info.serial`, `info.mac` and `info.ip` for the matching keys, `indicator` and `indicator.working` for binary sensors and `updateAvailable`, `level.mode` for selects with `common.states`, `switch.enable` for switches, `switch` for the valve, `button` for commands. Use the roles of the ioBroker state roles list; do not invent new ones.
- A writable state has `write: true` and a `write(value)` function that returns the commands (`[command, value]` pairs) or throws `WriteRefused`. `write: true` without a write function (and the other way round) is a bug; `test/unit/datapoints.test.js` checks it for every fixture.
- Write the value in the format the device reports: the commands of the library (`buildFlagCommand()`, `buildSetAbCommand()`, `buildRtmCommands()`, `buildResetCommand()`, ...) mirror the reported format. Never hard-code `true`/`1`/`"True"`.
- Values of a select are the raw values of the device (`common.states` maps them to labels). An option that is not in `common.states` is refused with `WriteRefused`.
- Values are never rounded for display; ioBroker shows what the state holds. The only exception is a water hardness kept in °dH that is converted into the unit of the device (`roundHardness()`).
- Removals of objects are limited to the namespace of the instance (`delObjectAsync` with a relative id). Devices are removed only after a valid device list without them (`removeDevicesNotIn()`), never after a failed one.
