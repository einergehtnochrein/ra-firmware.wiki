# Firmware Releases

| Version | Download | Changelog |
|---|---|---|
|28.1|[Ra1](files/firmware/ra1_firmware_28.1.hex "Ra1 firmware V28.1") [Ra2](files/firmware/ra2_firmware_28.1.hex "Ra2 firmware V28.1")|RS41/RS92: Detect ozone sonde.<br>Misc: Fix sonde names missing for several sonde types.|
|27|[Ra1](files/firmware/ra1_firmware_27.0.hex "Ra1 firmware V27") [Ra2](files/firmware/ra2_firmware_27.0.hex "Ra2 firmware V27")|DFM: Show temperature.<br>RS41: Show temperature.<br>RS92: Improve error correction by guessing fields of the codeword.<br>C50: Send more sensor values.<br>Misc: Improved handling when sonde name is still unknown.<br>**Must update app to V16**|
|26.1|[Ra1](files/firmware/ra1_firmware_26.1.hex "Ra1 firmware V26.1") [Ra2](files/firmware/ra2_firmware_26.1.hex "Ra2 firmware V26.1")|DFM/RS41/M10: Send speed+direction if available<br>Primitive band scan<br>Misc: Enable UART hardware handshake for BLE port|
|25|[Ra1](files/firmware/ra1_firmware_25.0.hex "Ra1 firmware V25") [Ra2](files/firmware/ra2_firmware_25.0.hex "Ra2 firmware V25")|C50: Show temperature and TX power.<br>C34/C50: No detection delay for new sonde.<br>C34/C50: Send raw data for log.<br>Fix: Deleting sonde from list failed for current sonde.|
|24|[Ra1](files/firmware/ra1_firmware_24.0.hex "Ra1 firmware V24") [Ra2](files/firmware/ra2_firmware_24.0.hex "Ra2 firmware V24")|DFM: Altitude correction for geoid (was ellipsoid altitude before)<br>DFM-09: Report battery voltage<br>DFM: Unified report structure (requires app >= V13)<br>RS41/RS92: Report frame number and kill timer<br>SRSC: Disable hardware AFC (doesn't work for AFSK signals)<br>SRSC: Determine and report frequency offset<br>SRSC: Report battery voltage<br>SRSC: Unified report structure (requires app >= V13)
|23|[Ra1](files/firmware/ra1_firmware_23.0.hex "Ra1 firmware V23") [Ra2](files/firmware/ra2_firmware_23.0.hex "Ra2 firmware V23")|**First release on GitHub**<br>RS41: Show #satellites.<br>RS41: Show pressure (min app V12).<br>RS92: Show pressure and temperature (min app V12).<br>Misc: Bugfix for removing sondes from RX list.|
|22|[Ra1](files/firmware/ra1_firmware_22.0.hex "Ra1 firmware V22") [Ra2](files/firmware/ra2_firmware_22.0.hex "Ra2 firmware V22")|ADF7021: IF filter calibration.|
|21|[Ra1](files/firmware/ra1_firmware_21.0.hex "Ra1 firmware V21") [Ra2](files/firmware/ra2_firmware_21.0.hex "Ra2 firmware V21")||
