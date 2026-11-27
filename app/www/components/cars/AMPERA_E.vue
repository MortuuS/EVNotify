<template></template>
<script>
    import eventBus from './../modules/event.vue';
    import storage from './../modules/storage.vue';

    // GM Bolt EV / Opel Ampera-e share this OBD-II implementation.
    // Signal definitions and 2017 response examples were cross-checked against
    // OBDb/Chevrolet-Bolt-EV (CC BY-SA 4.0):
    // https://github.com/OBDb/Chevrolet-Bolt-EV
    // OBDb requests product developers to contact support@clutch.engineering
    // before shipping a product that uses OBDb data.

    export default {
        data() {
            return {
                initCMD: [
                    'ATD', 'ATZ', 'ATE0', 'ATL0', 'ATS0', 'ATH1', 'AT0', 'ATSTFF', 'ATFE', 'ATSP6'
                ],
                // The first request uses the powertrain ECU (7E0). The remaining
                // requests use the battery/charger ECU (7E4).
                pollCMD: [
                    'ATSH7E0', '015B',
                    'ATSH7E4', '22432F', '22432D',
                    '224349', '22434A', '2241A4',
                    '22436C', '224368', '224369', '224372'
                ],
                pollIndex: 0,
                inStandbyMode: false,
                offset: 0
            };
        },
        methods: {
            init() {
                var self = this;

                self.offset = 0;
                self.pollIndex = 0;
                self.inStandbyMode = false;

                eventBus.$off('wakeup');
                eventBus.$on('wakeup', () => {
                    self.inStandbyMode = false;
                    self.offset = 0;
                    self.pollIndex = 0;
                });

                bluetoothSerial.unsubscribe();

                bluetoothSerial.subscribe('>', data => {
                    if (self.inStandbyMode) return;

                    data = data.trim().replace(/\s/g, '').toUpperCase();

                    if (DEBUG) Vue.http.post(RESTURL + 'debug', {
                        data,
                        akey: storage.getValue('akey')
                    });

                    if (data.indexOf('CANERROR') !== -1 ||
                        data.indexOf('STOPPED') !== -1 ||
                        data.indexOf('UNABLETOCONNECT') !== -1 ||
                        data.indexOf('BUFFERFULL') !== -1) {
                        self.offset = -1;
                        self.pollIndex = 0;
                        eventBus.$emit('obd2Error', data);
                    }

                    if (self.offset + 1 === self.initCMD.length) {
                        eventBus.$emit('obd2Data', self.parseData(data));

                        // Advance one request per ELM327 prompt. Keeping each
                        // request separate avoids losing ECU response boundaries.
                        setTimeout(() => {
                            bluetoothSerial.write(self.pollCMD[self.pollIndex] + '\r');
                            self.pollIndex = (self.pollIndex + 1) % self.pollCMD.length;
                        }, 750);
                    } else {
                        bluetoothSerial.write(self.initCMD[++self.offset] + '\r');
                    }
                }, err => console.error(err));

                bluetoothSerial.write(self.initCMD[self.offset] + '\r');
            },
            parseData(data) {
                var self = this,
                    parsedData = {},
                    baseData = self.getBaseData();

                data = (data || '').replace(/\s/g, '').toUpperCase();

                // UDS responses include the responding ECU, ISO-TP length,
                // positive response (62), DID and then the payload bytes.
                function didValue(ecu, did, bytes) {
                    var expression = new RegExp(ecu + '[0-9A-F]{2}62' + did + '([0-9A-F]{' + (bytes * 2) + '})'),
                        match = data.match(expression);

                    return match ? parseInt(match[1], 16) : null;
                }

                try {
                    // Standard OBD service 01, PID 5B: displayed battery SOC.
                    var socMatch = data.match(/7E8[0-9A-F]{2}415B([0-9A-F]{2})/);
                    if (socMatch) {
                        parsedData.SOC_DISPLAY = (parseInt(socMatch[1], 16) * 100 / 255).toFixed(2);
                    }

                    // Battery ECU (7E4): battery SOC, pack voltage and temperatures.
                    var bmsSoc = didValue('7EC', '432F', 1);
                    if (bmsSoc !== null) {
                        parsedData.SOC_BMS = (bmsSoc * 100 / 255).toFixed(2);
                        if (parsedData.SOC_DISPLAY === undefined) parsedData.SOC_DISPLAY = parsedData.SOC_BMS;
                    }

                    var packVoltage = didValue('7EC', '432D', 2);
                    if (packVoltage !== null) {
                        // Raw 16-bit value scaled by 13/25.
                        parsedData.DC_BATTERY_VOLTAGE = (packVoltage * 13 / 25).toFixed(2);
                    }

                    var maxTemperature = didValue('7EC', '4349', 1);
                    if (maxTemperature !== null) parsedData.BATTERY_TEMP_MAX = maxTemperature - 40;

                    var minTemperature = didValue('7EC', '434A', 1);
                    if (minTemperature !== null) parsedData.BATTERY_TEMP_MIN = minTemperature - 40;

                    var coolantTemperature = didValue('7EC', '41A4', 1);
                    if (coolantTemperature !== null) parsedData.BATTERY_COOLANT_TEMP = coolantTemperature - 40;

                    // Charger measurements. 436C is a signed 16-bit current
                    // with a scale of 1/20 A; AC current is scaled by 1/5 A.
                    var hvCurrentRaw = didValue('7EC', '436C', 2);
                    var acVoltageRaw = didValue('7EC', '4368', 1);
                    var acCurrentRaw = didValue('7EC', '4369', 1);

                    if (acVoltageRaw !== null) parsedData.AC_CHARGER_VOLTAGE = acVoltageRaw * 2;
                    if (acCurrentRaw !== null) parsedData.AC_CHARGER_CURRENT = acCurrentRaw / 5;

                    if (hvCurrentRaw !== null) {
                        var hvCurrent = (hvCurrentRaw & 0x8000) ? (hvCurrentRaw - 0x10000) / 20 : hvCurrentRaw / 20;
                        parsedData.DC_CHARGER_CURRENT = parseFloat(hvCurrent.toFixed(2));

                        if (parsedData.DC_BATTERY_VOLTAGE !== undefined) {
                            parsedData.DC_BATTERY_POWER = parseFloat(
                                (parseFloat(parsedData.DC_BATTERY_VOLTAGE) * hvCurrent / 1000).toFixed(2)
                            );
                        }
                        parsedData.CHARGING = Math.abs(hvCurrent) > 1 ? 1 : 0;
                    } else if (acCurrentRaw !== null) {
                        var acCurrent = acCurrentRaw / 5;
                        if (acVoltageRaw !== null) {
                            parsedData.DC_BATTERY_POWER = parseFloat(
                                (acVoltageRaw * 2 * acCurrent / 1000).toFixed(2)
                            );
                        }
                        parsedData.CHARGING = acCurrent > 0.5 ? 1 : 0;
                    }

                    // Port-door status is the low byte of DID 4372. This is
                    // a port-door indication, not proof that a cable is connected.
                    var portStatus = didValue('7EC', '4372', 2);
                    if (portStatus !== null) parsedData.CHARGE_PORT_OPEN = portStatus & 0xFF;
                } catch (err) {
                    console.error(err);
                }

                Object.keys(baseData).forEach(key => {
                    if (parsedData[key] === undefined) parsedData[key] = baseData[key];
                });

                console.log({parsedData});
                return parsedData;
            },
            getBaseData() {
                return {
                    CAPACITY: 60,
                    SLOW_SPEED: 2.3,
                    NORMAL_SPEED: 4.6,
                    FAST_SPEED: 40
                };
            },
            standbyMode() {
                var self = this;
                self.inStandbyMode = true;
                bluetoothSerial.unsubscribe();
                bluetoothSerial.write('ATLP\r', () => {
                    eventBus.$emit('standby');
                }, err => eventBus.$emit('standby', err));
            }
        }
    }
</script>
